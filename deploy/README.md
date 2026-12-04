# Deploying Fabrium

Everything an instance runs comes from this repo as one Docker Compose project
(`deploy/docker-compose.yml`):

| Service | Image | Role |
|---|---|---|
| `tuwunel` | `ghcr.io/matrix-construct/tuwunel` pinned by digest | Matrix homeserver (chats, accounts, rooms). |
| `zooid` | `fabrium-zooid:<git sha>`, built from `deploy/Dockerfile` | The daemon (`zooid start`). Starts one container per agent through the engine socket (podman's Docker-compatible socket on a box, Docker's on a laptop). |
| `web` | `fabrium-web:<git sha>`, built from `deploy/Dockerfile` | Caddy serving `packages/web/dist`, `/config.json`, and proxying `/_matrix/*` to Tuwunel and `/_fabrium/*` to the daemon ([VM management](#vm-management-from-the-web-ui)), and the preview domain to the daemon when it is set ([Live app previews](#live-app-previews)). HTTPS is automatic for a public domain. |

Per-instance state lives outside the repo, under `ZOOID_HOME` (default `~/zooid`):

```
.env                          secrets and instance settings (mode 600)   ← you edit
workforce/zooid.yaml          daemon config                               ← you edit
workforce/agents/<name>/      agent workdirs: AGENTS.md, opencode.json, clones…
workforce/data/               tasks.json, vapid.json, agents/*/sessions.json, run/*.sock
home/                         the daemon's HOME: agent auth (.config/opencode, .local/share/opencode, .claude)
data/matrix/db, media         Tuwunel database and media                  ← the valuable part
data/matrix/config/           tuwunel.toml + registrations/zooid.yaml     (rendered by deploy.sh)
web/config.json               UI runtime config                           (rendered by deploy.sh)
app/context-mcp/              context-mcp bundle copied out of the image  (by deploy.sh)
workstations/<ws>/            agent VM bundle: .env with the VM tokens; add-workstation.sh adds workforce/zooid.yaml, the VM API adds .runtime-registration
control-plane-api-key         tenant API key of the control plane, mode 600 (VM management)  ← you create
backups/                      backup.sh output
deploy.log                    one line per successful deploy
```

`ZOOID_HOME` must be the same absolute path on the host and inside the daemon container, and
`ZOOID_HOME/workforce/data/run` must be at most 81 characters (Unix socket path limit). `deploy.sh` checks both.

## Scripts

| Script | What it does |
|---|---|
| `deploy/provision.sh` | Fresh Ubuntu 24.04 box: installs rootless podman and the docker CLI + compose plugin (no Docker daemon), enables the user podman socket and the restart at boot, clones the repo, creates the `ZOOID_HOME` layout, generates `.env` (with fresh tokens) and `zooid.yaml` from the examples when missing. Idempotent. |
| `deploy/deploy.sh` | `git fetch` + fast-forward pull of the branch the checkout is on, render the config files, `docker compose build`, `up -d`, wait for health, print a summary. Run it for every code or config change. A new commit rebuilds both images (full `pnpm install` + `pnpm build`, a few minutes on the box) and recreates every container; a run without new commits hits the build cache and recreates nothing. |
| `deploy/backup.sh` | Stops `zooid` and `tuwunel`, tars the essential state (owner-only file), restarts them. |
| `deploy/restore.sh` | Extracts a backup into an empty `ZOOID_HOME`. |
| `deploy/compose.sh` | `docker compose` bound to this instance, for `logs`, `ps`, `stop`, `start`, `down`. |
| `deploy/add-workstation.sh` | Admits an agent VM: writes its tokens and tuwunel registration, adds its users to the workforce space and its rooms, publishes its roster entry. Refuses a workstation that the VM API admitted. See [Agent VM](#agent-vm-workstation). |
| `deploy/agent-vm/prepare-image.sh` | Prepares a VM to become the agent VM image: installs Node 22, pnpm, opencode, gh, Docker CE and the render tools (Playwright with headless Chromium, ffmpeg, python-pptx), builds the zooid CLI at a commit, and runs `image/install.sh`. No bundle, no agent service. See [Build a VM image](#build-a-vm-image). |
| `deploy/agent-vm/image/` | Host parts of the agent VM image: host hardening and the auto-stop watcher, with `install.sh`. See [Host hardening and auto-stop](#host-hardening-and-auto-stop). |
| `deploy/agent-vm/provision.sh` | Runs on an agent VM made from the image: checks the bundle and the VM token, builds the zooid CLI only when `--ref` is not the image's commit, runs it as a systemd user service. Installs no package. On a VM of the web UI, it installs `fabrium-agent-sync` and runs the first sync. Idempotent; also the update path. |
| `deploy/agent-vm/configure-agent.sh` | Runs on an agent VM after `provision.sh`, for `preset: opencode`: stores the Haven and GitHub variables in `secrets.env`, writes `opencode.json` (on a VM of the web UI, `fabrium-agent-sync` writes it), checks one opencode turn on Haven, configures git, restarts the agent. See [Configure an opencode agent](#configure-an-opencode-agent). |
| `deploy/agent-vm/fabrium-agent-sync` | Runs as root every minute on a VM of the web UI: reads the agents of the VM from the control plane, and writes `zooid.yaml` and the files of each agent. See [The agent sync](#the-agent-sync). |

All scripts take `-h`. They never print secret values.

## First deploy on a new box

1. Create the Lightsail/EC2 instance (Ubuntu 24.04), open TCP 22, 80 and 443 in its firewall, attach a static IP
   and point the DNS record (`fabrium.net`) at it. Caddy obtains the certificate on first start and needs both ports reachable.
2. On the box:
   ```bash
   curl -fsSL https://raw.githubusercontent.com/jan3dev/fabrium-web-ui/feat/deploy/deploy/provision.sh -o provision.sh
   bash provision.sh            # or: bash provision.sh --branch main
   ```
   Open a new shell (or `source ~/.bashrc`) so `DOCKER_HOST` points the docker CLI at podman.
3. Edit `~/zooid/.env`: `SERVER_NAME`, `SITE_ADDRESS`, `HOMESERVER_URL`, agent secrets (`GH_TOKEN`, `HAVEN_API_KEY`, …).
   See `deploy/.env.example` for every key. Format: `KEY=value`, one per line; no inline comments after a
   value, no `$` in values, no quotes needed. `deploy.sh` refuses `<placeholders>`.
4. Edit `~/zooid/workforce/zooid.yaml` (agents, rooms). Rules: `runtime: docker`, `homeserver: http://tuwunel:8448`,
   `port` equal to `APPSERVICE_PORT`, `user_namespace` host equal to `SERVER_NAME`.
5. Put agent credentials under `~/zooid/home/` (for opencode: `.config/opencode/` and `.local/share/opencode/`).
   The daemon mounts those directories into every agent container.
6. `~/fabrium-web-ui/deploy/deploy.sh`

## Engine: rootless podman

A box runs rootless podman, driven by the docker CLI through podman's Docker-compatible socket
(`DOCKER_HOST=unix:///run/user/<uid>/podman/podman.sock`, set in `~/.bashrc` by `provision.sh`).
`deploy.sh` detects podman and then:

- mounts that socket into the daemon container (`DOCKER_SOCK`);
- runs the daemon as uid 0 in the container, which is the deploy user on the host, so every file
  under `ZOOID_HOME`, including what agents write, belongs to that user;
- builds with the classic builder (`DOCKER_BUILDKIT=0`, `COMPOSE_BAKE=false`), because podman has no BuildKit API.

After a reboot, `podman-restart.service` (user unit, enabled by `provision.sh`, needs linger) starts every
container with `restart: always`. The daemon restarts its agents itself.

## Routine deploy

```bash
~/fabrium-web-ui/deploy/deploy.sh                  # pull the current branch, rebuild what changed, restart
~/fabrium-web-ui/deploy/deploy.sh --ref main       # switch the instance to another branch
~/fabrium-web-ui/deploy/deploy.sh --no-pull        # redeploy the current checkout (config change only)
~/fabrium-web-ui/deploy/deploy.sh --refresh-agent-images   # also pull newer ghcr.io/zooid-ai/agent-* images
```

`deploy.sh` refuses to pull over uncommitted changes in the checkout. After a change to `zooid.yaml` or `.env`,
run `deploy.sh --no-pull`: it re-renders the config files and recreates only the containers whose
configuration changed (a hash of `zooid.yaml`, `tuwunel.toml` and the registration is a label on the
`zooid` and `tuwunel` containers). A first start on a new box takes a few minutes: the daemon pulls the agent
images before it listens.

Push notifications: Tuwunel's default `ip_range_denylist` blocks private networks, so the push gateway is
published through Caddy at `HOMESERVER_URL/_matrix/push/*` instead of the compose network. On a public domain
this works as is; on a laptop (`HOMESERVER_URL=http://localhost:…`) Tuwunel resolves `localhost` to itself and
push delivery does not work. Chat, agents and everything else do.

Logs and status (`deploy/compose.sh` is `docker compose` with this instance's project, env file and
variables; use it for `logs`, `ps`, `stop`, `start`, `down`, but start or update the stack with `deploy.sh`,
because a manual `up` lacks the values `deploy.sh` computes):

```bash
~/fabrium-web-ui/deploy/compose.sh logs -f zooid        # daemon
~/fabrium-web-ui/deploy/compose.sh logs -f tuwunel      # homeserver
~/fabrium-web-ui/deploy/compose.sh ps
docker ps --filter ancestor=ghcr.io/zooid-ai/agent-opencode:latest   # running agents
```

## Migrations

- **zooid** has no database and no migrations. Its state files are versioned JSON (`tasks.json`, `sessions.json`);
  an unknown version is treated as empty, never converted. Upgrading the daemon is just a deploy.
- **Tuwunel** migrates its RocksDB on start when the image is newer, with no way back. That is why
  `TUWUNEL_IMAGE` is pinned by digest. To upgrade: run `backup.sh`, set `TUWUNEL_IMAGE` in `.env` to the new
  digest, run `deploy.sh --no-pull`.

## Backup and restore

```bash
deploy/backup.sh                       # ~/zooid/backups/zooid-<UTC>.tar.gz + .sha256 (stack stopped for a few seconds)
deploy/restore.sh zooid-<UTC>.tar.gz   # into an empty ZOOID_HOME, then run deploy.sh
```

The backup contains `.env`, the Matrix DB/media/config, `zooid.yaml`, `workforce/data` (minus sockets),
`home/`, the agent VM bundles (`workstations/`), the control plane key file (when `FABRIUM_CONTROL_PLANE_KEY_FILE`
in `.env` points under `ZOOID_HOME`; see [VM management](#vm-management-from-the-web-ui)), and the agent
workdirs minus `node_modules`, `.pnpm-store`, `.cache`, attachments and any git clone (a first-level directory
with `.git`). Agents lose nothing that matters: the chat history is in Matrix, and an agent starts a fresh session
on its next message.

## Moving the current prod instance to this layout

The prod box (Lightsail `zooid`) runs the daemon from npm with systemd user units and Caddy on the host.
Its state maps 1:1 onto `ZOOID_HOME`:

| On the old box | In `ZOOID_HOME` | Note |
|---|---|---|
| `~/zooid/.env` | `.env` | Add `SITE_ADDRESS`, `HOMESERVER_URL`, keep the two Matrix tokens and the agent secrets. `SERVER_NAME` stays `fabrium.net`. |
| `~/zooid/workforce/zooid.yaml` | `workforce/zooid.yaml` | Change `runtime: podman` → `docker`, `homeserver: http://localhost:8448` → `http://tuwunel:8448`. |
| `~/zooid/workforce/agents/s-meow/{AGENTS.md,opencode.json,.claude}` | `workforce/agents/s-meow/` | Skip the git clones and `.pnpm-store`. |
| `~/zooid/workforce/data/` | `workforce/data/` | Keep `vapid.json`; drop `run/`. |
| `~/zooid/data/matrix/db`, `media` | `data/matrix/db`, `media` | Copy with the old `zooid-tuwunel.service` stopped. |
| `~/zooid/data/matrix/config/*` | — | Re-rendered by `deploy.sh` (the registration URL changes from `host.docker.internal:9000` to `zooid:9000`). |
| `~/.config/opencode`, `~/.local/share/opencode` | `home/.config/opencode`, `home/.local/share/opencode` | Agent auth. |
| `/var/www/zoon/config.json`, `/etc/caddy/Caddyfile` | — | Replaced by the rendered `web/config.json` and the image's Caddyfile. |

Steps: stop the old units (`systemctl --user stop zooid zooid-tuwunel`) and Caddy on the old box, tar the
paths above:

```bash
tar -C ~ -czf zooid-prod.tar.gz \
  --exclude='zooid/workforce/agents/*/.pnpm-store' --exclude='zooid/workforce/agents/*/node_modules' \
  --exclude='zooid/workforce/agents/*/bitgifted*' --exclude='zooid/workforce/data/run' \
  zooid/.env zooid/workforce zooid/data/matrix/db zooid/data/matrix/media .config/opencode .local/share/opencode
```

(adjust the clone names to what `ls ~/zooid/workforce/agents/*/` shows), copy the tarball to the new box,
unpack it into the layout above, edit `.env` and `zooid.yaml` as in the table, run `deploy.sh`, test through
the IP, then move DNS. The Matrix server name (`fabrium.net`) must not change: it is embedded in every user
and room ID.

## Local test (macOS or Linux, Docker Desktop or Docker CE)

The whole stack runs on a laptop with a short `ZOOID_HOME` and plain HTTP. Pick host ports that nothing
else uses (`lsof -nP -iTCP:8089 -sTCP:LISTEN` must print nothing; a process bound to `127.0.0.1:<port>`
makes the health check fail while the IPv6 `localhost` still answers):

```bash
export ZOOID_HOME=$HOME/zooid-local SERVER_NAME=localhost SITE_ADDRESS=:80 \
       HOMESERVER_URL=http://localhost:8089 HTTP_PORT=8089 HTTPS_PORT=8449 \
       MATRIX_AS_TOKEN=$(openssl rand -hex 32) MATRIX_HS_TOKEN=$(openssl rand -hex 32)
mkdir -p $ZOOID_HOME/workforce && cp deploy/templates/zooid.yaml.example $ZOOID_HOME/workforce/zooid.yaml
# edit user_namespace to '@.*:localhost' and set the agent env you need
deploy/deploy.sh --no-pull
```

`deploy.sh` accepts the settings from the environment when `ZOOID_HOME/.env` does not exist. Then:

```bash
curl -s localhost:8089/config.json
curl -s localhost:8089/_matrix/client/versions
curl -s 127.0.0.1:9000/healthz
```

Create a user through the appservice (registration is closed). With a `password` the user can log in from
the UI at `http://localhost:8089`; without one the call only returns an access token. The same call, against
`HOMESERVER_URL`, creates accounts on a real instance:

```bash
curl -s -X POST "localhost:8089/_matrix/client/v3/register?kind=user" \
  -H "Authorization: Bearer $MATRIX_AS_TOKEN" -H 'content-type: application/json' \
  -d '{"type":"m.login.application_service","username":"andy","password":"<choose one>"}'
```

To see an agent start, invite that user to `#zooid`, send a message that mentions the agent, and watch
`docker ps`: a `ghcr.io/zooid-ai/agent-*` container appears with `/zooid/context-mcp` and `/zooid/context.sock`
mounted from `ZOOID_HOME`.

Tear down: `docker compose -p fabrium down -v && rm -rf ~/zooid-local`.

## Agent VM (workstation)

An agent can run on its own VM instead of in a container on this box. The VM runs a second zooid
daemon: a *workstation* with one agent, in client mode. A VM of the web UI can run many agents: see
[Agents of a VM](#agents-of-a-vm). It reads with `/sync` over HTTPS and opens no
port, so the VM can be on AWS or on an external server, also behind NAT. The agent is a plain process
of the VM, with the access of the VM user: Docker and, on AWS, sudo. Container agents on this box do
not change.

```
this box                                            agent VM (one agent)
Caddy :443 ─ /_matrix/* ─► tuwunel  ◄──── HTTPS ──── zooid, systemd user service fabrium-agent
  registrations/zooid.yaml + vm1.yaml                 workstation: vm1, mode: client
zooid: container agents, cron triggers                runtime: local ─► the agent process
```

| Item | Where |
|---|---|
| VM tokens and tuwunel registration (users `@vm1\..*`) | this box, `deploy/add-workstation.sh` |
| Agent ID | `@<workstation>.<agent>:SERVER_NAME`, for example `@vm1.coder:fabrium.net` |
| Roster entry (persona, project, rooms) | published by this box; the VM cannot change it |
| Cron | `triggers:` in this box's `zooid.yaml` |
| Agent credentials, instructions and secrets (`~/zooid/secrets.env`) | on the VM, put there by the operator (`configure-agent.sh` for an opencode agent) |

### Admit a VM (on this box)

The rooms must exist. Run the script before the VM's first start:

```bash
deploy/add-workstation.sh vm1 --agent coder --room '#zooid' --persona Coder --project Fabrium
```

It writes the bundle for the VM in `ZOOID_HOME/workstations/vm1/` (`.env` with new tokens and
`workforce/zooid.yaml`), writes `registrations/vm1.yaml` and restarts tuwunel. Then it checks with
`whoami` that tuwunel accepts the VM token as `@vm1` and the central token as `@zooid`. If a step fails,
it puts the previous registration back, restarts tuwunel again and names the step that failed. Then it
adds `@vm1` to the workforce space, and `@vm1.coder` to the space and the rooms, at power level 0. It
warns when one of them has a higher level. Last, it publishes the roster entry `vm1`. A new or changed
registration restarts tuwunel: the chat is down for a few seconds for every user of the instance.

Run it again to change the persona, the project or the rooms. Give all of them on each run: it publishes
the roster entry from its arguments, so a run without `--persona` removes the persona. It keeps the tokens
and the bundle's `zooid.yaml`: keep the rooms in the VM's `zooid.yaml` equal to `--room`. If an earlier run
stopped before tuwunel loaded the registration, the next run restarts tuwunel once. The script stops before
it touches the registration in these cases:

- `--agent` is not the agent of the bundle. One VM runs one agent: to change it, remove the VM first.
- `registrations/vm1.yaml` exists, but `workstations/vm1/.env` does not. Restore `workstations/vm1/`
  from a backup, or copy `~/zooid/.env` and `~/zooid/workforce/zooid.yaml` back from the VM. Or remove
  the registration to make new tokens: this cuts off the running VM.
- Another registration contains a token of the bundle.

When it must invite a VM user again (for example after the user left a room), stop the agent on the VM
first (`systemctl --user stop fabrium-agent`).

### Prepare the VM

1. Create a VM from the agent VM image (see [Build a VM image](#build-a-vm-image)). Inbound: SSH for the
   operator only. Outbound: HTTPS to `SITE_ADDRESS`. Without an image, start from Ubuntu 24.04 and do steps 1
   and 2 of [Build a VM image](#build-a-vm-image) on the VM first.
2. Copy the bundle. It holds the VM tokens:
   ```bash
   tar -C ~/zooid/workstations/vm1 -cf - .env workforce | ssh <vm> 'mkdir -p ~/zooid && tar -C ~/zooid -xf -'
   ```
   A new copy replaces `~/zooid/.env` and `~/zooid/workforce/zooid.yaml` on the VM. It does not touch
   `~/zooid/secrets.env`.
3. On the VM, as the user that runs the agent, with the commit this box runs (pushed to GitHub):
   ```bash
   bash ~/fabrium-web-ui/deploy/agent-vm/provision.sh --ref <sha>
   ```
   `provision.sh` installs nothing: the image has the tools and the CLI. With the commit of the image, it skips
   the build; with another commit, it runs `pnpm install` and the build. It checks the VM token with `whoami`
   before it stops or starts the agent: the zooid log cannot prove the token (the sync loop starts before the
   first `/sync`, and a rejected token only warns). On an update, it stops the agent before it changes the code.
   `--ref` takes a branch or a commit SHA; a commit that no branch head contains needs its full SHA. It stops
   when another Node comes first in PATH or in the PATH of the systemd user instance. The agent starts `node`
   and `opencode` from that PATH, where `/usr/local/bin` comes before `/usr/bin`, so it would run on that Node.
   If the SSH session can drop, run it detached, for example
   `nohup setsid bash ~/fabrium-web-ui/deploy/agent-vm/provision.sh --ref <sha> >provision.log 2>&1 </dev/null &`.
   It is idempotent: run it again after an interruption.
4. Configure the agent. For `preset: opencode`, run `configure-agent.sh` (see
   [Configure an opencode agent](#configure-an-opencode-agent)). For another preset, give the agent its
   credentials (for example `~/.claude`) and its secrets in `~/zooid/secrets.env` (`KEY=value` lines, mode 600;
   `provision.sh` creates the file empty), then run `systemctl --user restart fabrium-agent`. Put the agent's
   instructions in `~/zooid/workforce/agents/<agent>/`.

Logs: `journalctl --user -u fabrium-agent -f`. One warning at each start is expected:
`m.space.child(…) failed: … 403`. The VM has power level 0. A VM in client mode publishes no roster entry,
so a workstation made with `deploy/add-workstation.sh` no longer updates its own roster entry: a change of
the VM's `zooid.yaml` does not reach it. To change the entry, run `add-workstation.sh` again on this box.

Update the VM every time this box deploys a new commit: `bash ~/fabrium-web-ui/deploy/agent-vm/provision.sh
--ref <sha>`. All daemons of a workforce must run the same version (see the CLI changelog). When a commit
changes a pinned tool version (Node, pnpm, opencode), build a new image: `provision.sh` installs nothing.

To pin the harness version with an image, replace `runtime: local` with `runtime: docker` and add a
`container.image` in the VM's `zooid.yaml`. This is optional and not recommended: in a container the
agent cannot use the VM directly or start other containers.

### Configure an opencode agent

`deploy/agent-vm/configure-agent.sh` configures an agent with `preset: opencode`: inference on Haven, and
GitHub access for git and `gh`. Run it on the VM as the user that runs the agent, after `provision.sh`, and
again after a variable changes. It takes each variable from the environment, or from `~/zooid/secrets.env`
when the environment does not set it. Then it stores the variables in `secrets.env`: the service reads only
that file, and the agent gets the environment of the service.

On a VM of the web UI, the setup script runs it with the secrets of the payload, and
[the agent sync](#the-agent-sync) writes `opencode.json`. There it needs no `HAVEN_MODEL`, and it runs the
test turn as `FABRIUM_AGENT`, the agent that the VM was created for. When that agent is no longer on the VM, it
uses the first agent of `zooid.yaml` in sorted order.

| Variable | Required | Use |
|---|---|---|
| `HAVEN_API_KEY` | yes | Haven API key (`hvn1_…`). opencode reads it from the environment |
| `HAVEN_MODEL` | yes | A Haven model with tool calling, for example `glm-5-3`. When the model is wrong, the script lists the models on Haven |
| `GH_TOKEN` | no | GitHub token for git and `gh`. Without it, the agent cannot push or open pull requests. Needs `gh` on the VM |
| `GIT_USER_NAME`, `GIT_USER_EMAIL` | no | The git author. Default: the name and the noreply address of the `GH_TOKEN` account |

```bash
read -rsp 'Haven key: ' HAVEN_API_KEY; echo; export HAVEN_API_KEY
read -rsp 'GitHub token: ' GH_TOKEN; echo; export GH_TOKEN
HAVEN_MODEL=glm-5-3 bash ~/fabrium-web-ui/deploy/agent-vm/configure-agent.sh
```

`read -s` keeps the values off the screen and out of the shell history. When the checkout on the VM does not
have the script, download it from a commit that has it:
`curl -fsSL https://raw.githubusercontent.com/jan3dev/fabrium-web-ui/<sha>/deploy/agent-vm/configure-agent.sh -o configure-agent.sh`.
The script does not change the checkout or the build.

The script:

1. Stops when the bundle does not use `preset: opencode` and `runtime: local`. For another preset, it prints
   the commands for this box.
2. Stops when `~/.config/opencode/opencode.json` sets a `model` or a `haven` or `haven-local` provider:
   opencode merges that file with the agent's config.
3. Writes `opencode.json` in the agent's working directory. It sets `model` and `provider.haven`; the other
   keys stay.
4. Runs one opencode turn with the binary, the environment files and the working directory of the service
   (`systemd-run --user`). The model must read a file with a tool, so the turn checks the key, the model and
   tool calling. The first turn installs the provider package and can take a few minutes. The script stores
   the variables before this turn: after a failed turn, `secrets.env` holds the new values, and the agent
   keeps the old ones until it restarts.
5. With `GH_TOKEN`: checks the token, sets the git author and runs `gh auth setup-git`. git gets the token
   from the environment at each call, so the token is only in `secrets.env`.
6. Restarts `fabrium-agent` and waits for its sync loop.

Haven limits that shape `opencode.json`:

- Haven rejects request bodies above 256 KB. opencode sends the whole conversation and the tool output on
  each turn, so `limit.context` is 64000, far below the window of the model: opencode compacts the
  conversation first. A `413` from Haven means that a request was still too large.
- The Haven model list does not show which models can call tools. The test turn checks it.
- Keep the Haven balance above about $2. Below that, Haven refuses overlapping requests with HTTP `409`.

The agent can read `HAVEN_API_KEY` and `GH_TOKEN`. Use a fine-grained GitHub token limited to the repos that
the agent needs.

### Build a VM image

An image holds everything an agent VM needs except the bundle: Node 22, pnpm, opencode (the version that the
`agent-opencode` image pins), gh, Docker CE, the render tools the agent exports artifacts with (Playwright with
headless Chromium in `~/.cache/ms-playwright`, ffmpeg, python-pptx; pinned in the script, not tracked by
`agent-images:check`), linger, and the repo with the CLI built at one commit. The build reads
no bundle, so the image holds no token. `deploy/agent-vm/prepare-image.sh` prepares a VM for the image. It
stops when `~/zooid` or the `fabrium-agent` unit exists: every VM made from the image would act as that VM.

1. Start a fresh VM from Ubuntu 24.04 or from your base image. Remove every Node that is not Node 22
   (`which -a node`): the script stops when another Node comes first in PATH. Remove every opencode that npm
   did not install (`which -a opencode`; the opencode installer puts one in `~/.opencode/bin`): a shell on the
   VM would run it instead of the agent's opencode, so the script stops when it finds one.
2. On the VM, with the commit this box runs:
   ```bash
   curl -fsSL https://raw.githubusercontent.com/jan3dev/fabrium-web-ui/<sha>/deploy/agent-vm/prepare-image.sh -o prepare-image.sh
   nohup setsid bash prepare-image.sh --ref <sha> >prepare-image.log 2>&1 </dev/null &
   ```
3. Check that the disk holds no credential: for example `~/.aws`, `~/.claude`, `~/.config/gh`,
   `~/.local/share/opencode/auth.json` and tokens in `~/.npmrc`. Then clean the VM and stop it:
   ```bash
   unset HISTFILE
   rm -f ~/prepare-image.sh ~/prepare-image.log ~/.bash_history ~/.zsh_history
   sudo journalctl --rotate && sudo journalctl --vacuum-time=1s
   sudo cloud-init clean --logs --machine-id
   sudo rm -f /etc/ssh/ssh_host_*
   sudo poweroff
   ```
   cloud-init makes new SSH host keys and a new machine ID at the first start of each VM.
4. Create the image from the stopped VM, with the commit in its name. On AWS:
   `aws ec2 create-image --instance-id <id> --name fabrium-agent-<sha>`.

On a VM made from the image, start at step 2 of [Prepare the VM](#prepare-the-vm). An image holds one commit:
after this box deploys a new commit, `provision.sh` builds the new commit on each VM, or you build a new image.

#### Host hardening and auto-stop

`prepare-image.sh` runs `deploy/agent-vm/image/install.sh` as its last step. To add only these parts to an
existing image, run `sudo deploy/agent-vm/image/install.sh` from a checkout on a VM made from that image, then
follow steps 3 and 4. The script is idempotent. It installs:

| Part | Files on the VM | What it does |
|---|---|---|
| MPTCP off | `/etc/sysctl.d/99-mptcp-off.conf` | Sets `net.mptcp.enabled=0` |
| IP-options drop | `/etc/nftables.d-ipopts-drop.nft`, `ipopts-drop.service` | Loads the table `inet ipopts_drop`, which drops inbound IPv4 TCP packets with IP options at `prerouting`, priority `raw` (before Docker's DNAT) |
| Auto-stop | `/usr/local/sbin/fabrium-auto-stop`, `fabrium-auto-stop.service`, `fabrium-auto-stop.timer` | Every 5 minutes, reads its hours from the control plane (or a fallback, see below) and powers the VM off when its uptime reaches that many hours |

Host hardening notes:

- `net.mptcp.enabled` is per network namespace. Containers start with `1`. The nftables rule covers the
  ports that Docker publishes, because it runs before Docker's DNAT.
- Never enable, start, stop or restart `nftables.service`. Its config starts with `flush ruleset` and its stop
  flushes every table, so Docker loses its NAT and filter tables. The drop rule has its own table and unit, and
  the unit has no `ExecStop`, so a restart reloads only that table.
- Check it on a VM: `sysctl net.mptcp.enabled` prints `0`, `sudo nft list table inet ipopts_drop` shows two
  rules, and `sudo nft list counter inet ipopts_drop ipopts_dropped` counts the drops.

Auto-stop rules:

- The control plane keeps the hours of each VM (1 to 168, default 12). The VM page sets them at create, at
  start, and with **Set**. A stop and start resets the uptime.
- The watcher asks the control plane with the VM token that the bootstrap payload writes to
  `/etc/fabrium/vm-token` (root only; the URL is in `/etc/fabrium/control-plane-url`). It keeps the last answer
  in `/var/lib/fabrium/auto-stop-hours` and uses it while the control plane does not answer.
- With no token and no kept answer (a VM from before the registry, or the first minutes of a new VM), it reads
  the instance tag `fabrium:auto-stop-hours`, which the control plane sets at launch, through IMDSv2. Without the
  tag it uses 12 hours. When IMDS fails, the check skips that run: it never stops the VM on a read error.
- The value `0` turns auto-stop off. The VM page does not offer it.
- `provision.sh` installs the watcher of its commit, so a VM gets watcher changes without a new image.
- The power-off ends in the EC2 state `stopped`, not `terminated`: the control plane keeps the default
  shutdown behavior.
- Check it on a VM: `sudo fabrium-auto-stop --dry-run` prints the hours and the uptime.
  `journalctl -u fabrium-auto-stop` shows the stop. To test a real stop without waiting:
  `sudo FABRIUM_AUTO_STOP_LIMIT_SECONDS=60 fabrium-auto-stop`.

### Test without a model

`--preset echo` writes the repo's echo fixture as the agent: it replies `echo: <text>` and asks for one
approval per turn. It needs no credentials. Use it on staging to check admission, `/sync`, mentions and
approvals:

```bash
deploy/add-workstation.sh vm1 --agent echo --room '#general' --preset echo
```

To change the preset later, delete the bundle's `workforce/zooid.yaml`, run the script again with the new
`--preset` and the same `--room`, `--persona` and `--project`, and copy the bundle again. The agent name stays.
The registration does not change, so tuwunel does not restart.

### Cron for a VM agent

Triggers stay on this box. Mention the agent by its full ID, and give the room as a full alias:

```yaml
triggers:
  daily-report:
    schedule: '0 9 * * *'
    as: cron
    room: '#zooid:fabrium.net'
    mention: '@vm1.coder:fabrium.net'
    text: 'Daily report, please.'
```

Do not add `triggers:` to the VM's `zooid.yaml`. At power level 0 the VM cannot invite its trigger bot
(`@vm1.cron`) to the space, the bot cannot join the rooms, and the daemon stops at start with
`joinRoom(…) failed: 403`.

### Security

- The agent inherits the daemon environment, so it can read the VM token. With it, it can act as `@vm1`
  and `@vm1.*`: read and send in their rooms, and join any `restricted` room of the space. Keep
  sensitive rooms invite-only. It cannot act as other users (`M_EXCLUSIVE`).
- The daemons treat `@vm1` and every `@vm1.*` user as non-human while `vm1` has a roster entry. They
  ignore the approval and elicitation responses of these users, and their messages never count as a
  human's.
- At power level 0 the VM cannot change the roster or the space.
- The registration has no alias namespace: with one, the agent (which can read the VM token) could create any
  free `#alias`. The rooms must exist before admission.
- A VM made with `add-workstation.sh` runs one agent. A VM of the web UI can run many: they share the VM
  user, its Haven key, and its GitHub token. A user who can put an agent on a VM gets the access of that VM,
  so only the VM owner, an admin, or a user who has an agent on the VM can do it.
- When the web UI admits a VM, its registration goes through the tuwunel admin room. The room keeps that message, with the VM tokens. Only server admins are in that room. The daemon logs neither admin commands nor the messages of the server user, whose answers can carry secrets (a new password, appservice tokens).

### Remove a VM

1. Stop the agent on the VM (`systemctl --user disable --now fabrium-agent`) or destroy the VM.
2. On this box, remove the registration, then the bundle. After the restart, the VM token stops working:
   `rm ~/zooid/data/matrix/config/registrations/vm1.yaml && deploy/compose.sh restart tuwunel`, then
   `rm -r ~/zooid/workstations/vm1`.
3. With `MATRIX_AS_TOKEN` in the shell, remove the users from the agent's rooms and from the space, then
   empty the roster entry. Do this after step 2: without the roster entry, the daemons no longer treat
   `@vm1` and `@vm1.*` as non-human. `ROOMS` holds the room IDs and the space ID last:
   ```bash
   h="Authorization: Bearer $MATRIX_AS_TOKEN" j="content-type: application/json"
   for r in $ROOMS; do
     for u in @vm1:fabrium.net @vm1.coder:fabrium.net; do
       curl -s -X POST -H "$h" -H "$j" "http://127.0.0.1:8448/_matrix/client/v3/rooms/$r/kick" -d "{\"user_id\":\"$u\"}"
     done
   done
   curl -s -X PUT -H "$h" -H "$j" "http://127.0.0.1:8448/_matrix/client/v3/rooms/$SPACE_ID/state/dev.zooid.workforce/vm1" -d '{}'
   ```
   Without the roster entry, the UI no longer marks `@vm1.coder` as an agent: its old messages show
   without the `agent` badge. To keep the badge on that history, skip the last command.

**A VM that the web UI admitted** (its bundle has `.runtime-registration`) has no registration file and needs no
tuwunel restart. Do not follow the steps above: delete its last agent in the web UI, with the VM. That delete
does them: the agent leaves its rooms and the space, the VM goes, the daemon sends
`!admin appservices unregister vm1` and waits until the VM token stops working, removes the bundle, and empties
the roster entry. See [Delete an agent](#delete-an-agent).

Only a registration made with `!admin appservices register` can be removed with `unregister`. tuwunel refuses to
unregister one from a file.

### Local simulation

`deploy/agent-vm/sim/` runs the VM as a container next to the [local test](#local-test-macos-or-linux-docker-desktop-or-docker-ce)
stack, with an echo agent that replies once and asks for one approval per turn. In the shell of the local
test (`SERVER_NAME=localhost`):

```bash
deploy/add-workstation.sh vm1 --agent echo --room '#zooid'
STACK_PROJECT=fabrium docker compose -p fabrium-vm-sim -f deploy/agent-vm/sim/compose.yml up -d --build
docker logs -f fabrium-vm-sim-agent-vm-1      # expect: pull mode: 1 sync loop(s) running
```

`STACK_PROJECT` is the compose project of the local stack. Mention `@vm1.echo` in `#zooid` from the UI,
approve, and the reply appears. To start the bundle's own config instead of the echo agent, set
`SIM_ZOOID_YAML=$ZOOID_HOME/workstations/vm1/workforce/zooid.yaml`. The simulation creates the working
directory of the bundle's agent. The bundle's `preset: claude` still needs harness credentials in
`$ZOOID_HOME/vm-sim/home`, the `HOME` of the container. Tear down:
`docker compose -p fabrium-vm-sim -f deploy/agent-vm/sim/compose.yml down && rm -rf $ZOOID_HOME/vm-sim`.

## VM management from the web UI

Members of the workspace create, list, edit, and delete agents in the web UI. An agent starts as a profile
without a VM. **Create VM** on it starts a VM for it, and one VM can run many agents. Members with a VM role
also start, stop, reboot, replace, and delete VMs. The steps behind these actions are in
[Agents of a VM](#agents-of-a-vm).

The role is the power level in the workforce space:

| Role | Level | Agents | VMs |
|---|---|---|---|
| Owner, admin | 100 (or a room creator from room version 12), 90 to 99 | Every agent. | Every VM of the instance. |
| VM creator | 70 to 89 | Their agents, every project agent, the agents on the VMs that they manage, and every agent without a live VM. | The VMs that they created, and every project VM. Any other VM answers `404`. |
| Agents manager | 40 to 69 | Their agents, and every project agent. | No VM page; the VM routes answer `403`. |
| Below 40 | | The API answers `403`. | |

Give a role by setting its power level (for example 40 or 70) in the workforce space from a Matrix client: the
web UI does not edit the levels of that space, and its room member lists show such a level as `Custom (70)`. The
control plane keeps the creator of each VM; a personal VM from before that has no creator, so only admins and
owners manage it. The daemon decides who may do what, and gives each agent and each VM the actions that the
caller may do: the web holds no rule. [Projects](#projects) say what changes for a project agent or VM.

The VM page shows the owner of each VM next to its agents, and an **Auto-stop [N] hs Set** control before the
actions: it changes the hours of a running or stopped VM, and the VM reads them on its next check (within 5
minutes). A VM from before the registry shows its hours without the control; recreate it to change them.
The browser calls the zooid daemon at `/_fabrium/v1` on its own origin: Caddy sends `/_fabrium/*` to `zooid`.
The daemon checks the user, gives the agent its Matrix identity, and builds the bootstrap payload (the bundle
`.env`, the secrets, and a setup script). The Fabrium control plane, a separate service, starts the VM on AWS and
hands the payload to it once. The VM checks out the commit of this box, runs `provision.sh` (with the first
[agent sync](#the-agent-sync)) and `configure-agent.sh`, as in [Agent VM](#agent-vm-workstation).

When the agent works, `deploy/agent-vm/greet-creator.sh` sends a first message, as the agent that the VM was
created for, to the user who created the VM,
in a new direct room. The agent's model writes the message; a fixed text replaces it when the model fails. The
agent answers only in its configured rooms (when it is mentioned there), so the message tells the user to mention
it in a room of the workspace. A failed greeting does not fail the setup.

The API is off unless the control plane is configured. Then every path under `/_fabrium/` answers `404`.

| Variable | Set in | Use |
|---|---|---|
| `FABRIUM_CONTROL_PLANE_URL` | `.env` | Base URL of the control plane, for example `https://control.example.org`. It must be `https`; plain `http` works only for `localhost`, because the create request carries the Haven and GitHub secrets. |
| `FABRIUM_CONTROL_PLANE_KEY_FILE` | `.env` | Absolute path of a file that holds the tenant API key and nothing else (mode 600), for example `/home/ubuntu/zooid/control-plane-api-key`. Write the whole path: neither `deploy.sh` nor compose expands `~` or `$HOME` in `.env`. `ZOOID_HOME` is mounted at the same path in the daemon, so the file needs no mount of its own, and `backup.sh` includes it when it is under `ZOOID_HOME`. The key is in a file, not in `.env`, because agents inherit the environment of the daemon. The daemon reads the file once at start. It stops when the file holds more than the key: the key is printable ASCII, with no space and no line break. |
| `FABRIUM_HAVEN_MODEL` | `.env` | Optional. The model that the agent dialog selects first, for example `glm-5-3`, when it is on the Haven model list. It must not have a line break, a backslash, or a leading quote: the daemon stops at start. |
| `FABRIUM_VM_ROOMS` | `.env` | Rooms of an agent when it gets a VM, comma separated. Default `#general`. The rooms must exist. Put the value in single quotes: `FABRIUM_VM_ROOMS='#general,#dev'`. |
| `HOMESERVER_URL` | `.env` | Exists already. The bundle of each VM gets it as the public URL of the homeserver. |
| `ZOOID_HOME` | compose | Exists already. The daemon finds `workstations/` and the registration files under it. |
| `ZOOID_COMMIT` | image | The full commit of the image, set by `deploy.sh` at build time. A new VM checks out this commit from GitHub, so deploy a commit that is pushed. Without it, create and replace answer `503`. |

On podman, buildah can reuse a cached image layer that was built with another `ZOOID_COMMIT`. After the build,
`deploy.sh` reads `ZOOID_COMMIT` from the `fabrium-zooid` image. When it is not the commit of the checkout,
`deploy.sh` warns and rebuilds only the zooid image without cache, and it stops if the value is still wrong. The
first deploy that brings this check runs the old `deploy.sh` (bash keeps reading the script that it started
with), so it can leave an image without the commit. Run `deploy/deploy.sh --no-pull` once more: the check
repairs the image.

A setting that is wrong (a key file that cannot be read, is empty, or holds more than the key; a bad URL; a bad
room; a Haven model with a line break, a backslash, or a leading quote) stops the daemon at start with a message that names the variable.
The message never holds the key.

### Projects

A project holds agents and VMs of the team, not of one member. A project agent or VM has no personal owner: the
role decides who manages it. Every role changes a project agent, and every VM creator manages a project VM. In
chat, a personal agent answers only its owner, and a project agent answers every member of its rooms (see
[the agent sync](#the-agent-sync)). The control plane keeps the projects.

Only an admin or an owner creates, renames, and deletes a project, takes an agent or a VM out of a project, or
moves it to another project. The owner of a personal agent or VM can put it into a project. An agent or a VM
that leaves a project gets an owner again, who must be a person.

A project agent runs only on a project VM. The daemon answers `409` to each request that would break the rule:

| Request | Refused when |
|---|---|
| Assign an agent to a VM | The agent is a project agent and the VM is personal. |
| Create an agent on a VM, in a project | The VM is personal. |
| Put an agent into a project | The agent has a live VM and that VM is personal. |
| Create a personal VM | An agent of that VM name is a project agent. |
| Take a VM out of a project | An agent of that VM name is a project agent. |

So for a personal agent on a personal VM, put the VM into the project first, then the agent.

The control plane lists a new VM some seconds late. So the daemon keeps each create and replace that it asked
for in memory for 10 minutes, with the project of the request: for the rule above the launching VM counts as the
VM of its name, and its project counts as in use. A refusal of the control plane drops the launch, and a restart
of the daemon forgets them all.

Every member with a role can put an agent on a project VM and write its instructions, and the agent runs with the
credentials of the VM. Make the Haven API key and the GitHub token of a project VM for the project, not for one
person.

A project can be deleted when no agent and no VM has it. The control plane also counts the registry row of a VM
that was terminated outside it, which the VM list does not show. So a delete can answer `409` while the web shows
the project as not in use.

### Make `@zooid` a tuwunel admin (once)

The daemon registers the appservice of each new VM name at run time, so tuwunel does not restart. It sends
`!admin appservices register` to the tuwunel admin room, `#admins:SERVER_NAME`, as `@zooid`. The registration
YAML follows in a code block. When the last agent of a VM name goes, it sends `!admin appservices unregister <vm>`
there. tuwunel runs an admin command only for a server admin, and a server admin is a user
that is joined to the admin room. Make `@zooid` one:

1. An existing server admin sends this message in `#admins:SERVER_NAME`:
   ```
   !admin users make-user-admin zooid
   ```
   tuwunel answers `@zooid:SERVER_NAME has been granted admin privileges.`
2. If no user is a server admin, start tuwunel once with the argument `--execute "users make_user_admin zooid"`.
   The tuwunel documentation describes it under "Lost access to admin room".

Without this step, create answers `502` with `"step": "register_appservice"` and a message that names this setup.
The registration survives a tuwunel restart: tuwunel keeps it in its database.

The daemon relies on these tuwunel v1.9.3 behaviors (source: `https://github.com/matrix-construct/tuwunel/blob/v1.9.3/`):

- The command is `!admin appservices register` with the YAML in a code block (`src/admin/appservice/register.rs`).
- The reply is an `m.notice` of the server user: `Appservice registered with ID: <id>`, or `Command failed with error:` (`src/service/admin/respond.rs`).
- A loaded ID fails with `Duplicate id` (`src/service/appservice/mod.rs`).
- Admin commands start with `!admin`, `\!admin`, or `@conduit:` (`is_admin_command`). The daemon log hides them.
- The OpenID check endpoint works with federation off (`register_server_misc_routes`).

### Agents of a VM

| Item | Where |
|---|---|
| The record of an agent: name, owner, description, model, tag, project ID, VM name, rooms | the control plane |
| The projects: ID and name, and the project ID of each VM | the control plane |
| The Matrix credential of a VM name, for every agent of the VM | this box, `workstations/<vm>/`: `.env` with the VM tokens, and the marker `.runtime-registration`. It names no agent |
| The registration of a VM name | the tuwunel database, not `data/matrix/config/registrations/` |
| The roster entry of a VM name | built by this box from the records, after each write to an agent with a VM, after the rename of a project of one of its agents, and for every VM name at start. The `project` of an agent is the name of its project, absent for a personal agent. The VM publishes none |
| `zooid.yaml`, `AGENTS.md`, and `opencode.json` on the VM | written by [the agent sync](#the-agent-sync) from the records |

The agent of a VM is `@<vm>.<name>:SERVER_NAME`. An agent name must be free on its VM only: two VMs can each
have an agent `reviewer`, and an agent of a VM can have the name of an agent of `zooid.yaml`. An agent gets a
VM once and keeps it, because its Matrix ID holds the VM name. A delete on the VM page ends the VM only: the
agents keep their records and the bundle stays, and **Create VM** on one of them brings the VM back with the same
name.

`add-workstation.sh` refuses a workstation that has `.runtime-registration`: a registration file with the same ID
makes tuwunel abort the loading of the registrations at the next start (it logs `Duplicate id`).

#### Give an agent a VM

**Create VM** on an agent, and **Edit agent** with a VM for a profile, run these steps. A failed step answers
`502` with `"step"`, and the agent stays a profile. The same request again continues: the steps that are done
are skipped, the tokens stay, and the registration goes out only when tuwunel does not know the VM token yet
(tuwunel 1.9.3 refuses a second `register` of a loaded ID).

| Step | Does |
|---|---|
| `bundle` | For the first agent of a VM name: checks that the name is free in Matrix, and writes the bundle |
| `register_appservice`, `whoami` | Registers the appservice of the VM name, and waits until tuwunel accepts its token |
| `register_user` | Registers `@<vm>.<name>` |
| `join` | Joins the agent and `@<vm>` to the workforce space, and the agent to the rooms of `FABRIUM_VM_ROOMS` |
| `record` | Writes the VM name and the rooms into the record |
| `roster` | Rebuilds the roster entry of the VM name. A failure here only warns |

Then **Create VM** asks the control plane for the VM. When that fails, the agent keeps its VM name and has no
live VM: **Create VM** is still there for it, with the name fixed.

The VM name of **Create VM**:

- A new VM name must have no live VM, no agent record, and no bundle without the marker (a bundle of
  `add-workstation.sh`).
- A new VM name is refused when `@<name>` is already a Matrix user.
- A bundle with the marker and no record is an admission that did not finish, for example after a failed
  `join`. The next **Create VM** with that name completes it, for any agent.
- A VM name with records and no live VM can be created only for one of those agents, with that name.

#### Delete an agent

A profile has no Matrix user: its delete removes the record only. For an agent with a VM name, the steps are:

| Step | Does |
|---|---|
| `leave` | The agent leaves its rooms and the space |
| `vm` | For the last agent of a live VM: deletes the VM. Without `?vm=1` the API answers `409`, so the web asks first |
| `unregister` | For the last record of the VM name: `@<vm>` leaves the space, the daemon sends `!admin appservices unregister <vm>` and waits until the VM token stops working, then removes the bundle |
| `record` | Deletes the record |
| `roster` | Rebuilds the roster entry of the VM name. A failure here only warns |

Each step is safe to repeat. A failure before `record` keeps the record: delete the agent again. Messages stay
in the rooms.

#### Replace a VM

**Update credentials** on the VM page sends a new Haven key and GitHub token. The control plane deletes the VM
and creates it again with the same name, instance type, auto-stop hours, creator, and project. The bundle stays, so the
agents keep their Matrix IDs. The files on the VM are lost, every agent of the VM stops until the new VM is
ready, and the new VM sends no first message.

#### The agent sync

`deploy/agent-vm/fabrium-agent-sync` keeps the files of the agents on a VM of the web UI equal to the records.
`provision.sh` installs it in `/usr/local/sbin`, and `fabrium-agent-sync.service` and
`fabrium-agent-sync.timer` in `/etc/systemd/system`. The timer runs it as root every minute. It reads the
agents of the VM from the control plane with the VM token (`/etc/fabrium/vm-token`), and writes these files as
`ubuntu` under `/home/ubuntu/zooid/workforce/`:

| File | Content |
|---|---|
| `zooid.yaml` | JSON, which is valid YAML: the values of `~/zooid/.env` (with `previews: true` when it has `FABRIUM_PREVIEWS=true`), and one block per agent with preset `opencode`, its rooms, the mention trigger, and `matrix.senders` when the control plane gives one |
| `agents/<name>/AGENTS.md` | The description of the agent: its instructions |
| `agents/<name>/opencode.json` | The model of the agent, as `configure-agent.sh` writes it. Other keys stay |

Nothing else writes these files, so an edit of them on the VM is lost at the next change. The sync removes the
directory of an agent that is no longer in the list. When a file changed, it restarts `fabrium-agent` (a stopped
service stays stopped): every agent of the VM stops for a few seconds, and a turn in progress is lost. When the
restart fails, the next run tries it again, also when that run writes nothing; until then the agents run with the
earlier files.

An agent that the control plane gives a `senders` list gets `matrix.senders` in `zooid.yaml`: it answers only
those users, and a cron or webhook trigger no longer reaches it. The control plane gives a personal agent the
list of its owner, and a project agent none. So a change of the owner or the project of an agent changes
`zooid.yaml` and restarts `fabrium-agent`, on a VM that was created after the chat filter: an older VM does not
read `senders`. A change of the tag changes no file and restarts nothing.

When the request fails, the answer is not a list of agents, or the list is empty, it keeps every file. It skips an
agent whose name breaks `^[a-z][a-z0-9-]{0,31}$`, whose room is not a `#alias` or a `!id` without spaces,
quotes, commas, or backslashes, or whose `senders` value is not a list of 1 to 20 Matrix user IDs of printable
ASCII, each at most 255 bytes. When it skips every
agent, it keeps every file. When it skips every agent and one of them has a `senders` value, it also stops
`fabrium-agent`, because the earlier files can have no filter or the filter of an earlier owner. The next run with a
list to apply starts it again.

| Option or variable | Use |
|---|---|
| `--dry-run` | Prints what it would write, remove, and restart. Changes nothing |
| `--require` | Exits `1` when it has no agent list to apply. `provision.sh` runs the first sync with it |
| `FABRIUM_AGENT_SYNC_DIR=DIR` | A prefix of `/etc/fabrium` and `/home/ubuntu`, for tests: no user switch, and `systemctl` only when a unit file of `fabrium-agent` is under `DIR` |

The output has one line for each change: `write: <path>`, `remove: <path>`, or `skip: <name>: <reason>`, then
`restart: fabrium-agent`, `stop: fabrium-agent`, or `no change`. On a VM: `sudo fabrium-agent-sync --dry-run`, and
`journalctl -u fabrium-agent-sync`.

### Secrets and names

The Haven key and the GitHub token must not have a line break, a backslash, or a leading quote.
`configure-agent.sh` stores each secret as `KEY=value` in `secrets.env` and refuses such a value, so the API
answers `400` before it creates anything.

The appservice of a VM acts as every user whose name starts with `<ws>.`. Before it admits a new VM, the daemon
refuses the name (`409`) when a member of the workforce space has such a name, or when `@<ws>.<agent>` exists
already. It cannot see a user who is not in the workforce space. A user outside the space with a name such as
`lima.bob` still falls under a VM named `lima`: do not name a VM like the start of such a name.

## Live app previews

An agent starts an app (a dev server such as Vite or Next.js, or an Expo app), and the people in its room open it
in the web UI beside the thread ([`PREVIEWS_SPEC.md`](../PREVIEWS_SPEC.md)). The app runs on the agent's machine.
The daemon there tunnels it to the zooid daemon on this box over an outbound connection to
`HOMESERVER_URL/_fabrium/v1/tunnel`, so agent VMs need no inbound port. Each viewer gets a session at
`https://<random token>.<PREVIEW_DOMAIN>`: Caddy sends those hosts to the zooid daemon, which proxies them
through the tunnel.

Previews are off by default. Then the web UI shows none, the agents get no preview tools, and Caddy has no
preview site.

### Domain and DNS

`PREVIEW_DOMAIN` must be a separate registrable domain, for example `fabrium-preview.net`, never a subdomain of
`SITE_ADDRESS`. A preview runs code that the agent wrote, and the browser keeps it apart from Fabrium only when
the sites differ. `deploy.sh` refuses a preview domain on Fabrium's site.

| Record | Value |
|---|---|
| `*.<PREVIEW_DOMAIN>` `A` (and `AAAA` when the box has IPv6) | The public IP of this box |

Optional: list `PREVIEW_DOMAIN` in the private section of the [Public Suffix List](https://github.com/publicsuffix/list).
Without that, one preview's page script can set a cookie that other previews under the domain receive. The gateway
already strips `Domain=` from cookies that apps set in responses.

### Certificate

The session hosts are random, so Caddy needs a wildcard certificate, which only the DNS-01 challenge gives.
`deploy.sh` builds Caddy with the [caddy-dns](https://github.com/caddy-dns) module that `PREVIEW_DNS_PROVIDER`
names, for example `cloudflare` (pin a version with `cloudflare@v0.2.1`). Caddy passes one token to the module:
`dns <provider> {env.PREVIEW_DNS_TOKEN}`. That fits Cloudflare, Hetzner and DigitalOcean. For a provider that
needs other settings, edit `deploy/Caddyfile.previews`.

**Route 53** (`PREVIEW_DNS_PROVIDER=route53@v1.6.3`) takes no token. The module uses the AWS SDK credentials:
`AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` in `caddy.env`, or, without them, the EC2 instance role. The
container reaches the role only when the instance's IMDS hop limit is 2. `AWS_REGION` is optional (default
`us-east-1`). Give the key or role only these actions: `route53:ChangeResourceRecordSets` and
`route53:ListResourceRecordSets` on `arn:aws:route53:::hostedzone/<zone id>`, `route53:GetChange` on
`arn:aws:route53:::change/*`, and `route53:ListHostedZones` and `route53:ListHostedZonesByName` on `*`.

The token goes in its own file, `${ZOOID_HOME}/caddy.env` (mode 600), which only the `web` container reads.
Never put it in `.env`: the daemon gets every key of `.env`, and agents inherit the daemon's environment.
`backup.sh` includes `caddy.env`. Give the token only the right to edit DNS records of the preview domain.

### Turn previews on

1. Create the DNS record above.
2. In `${ZOOID_HOME}/.env`:
   ```sh
   PREVIEW_DOMAIN=fabrium-preview.net
   PREVIEW_DNS_PROVIDER=cloudflare
   ```
3. Create `${ZOOID_HOME}/caddy.env` with `PREVIEW_DNS_TOKEN=<token>`, and run `chmod 600` on it. For Route 53,
   put the AWS keys there instead, or skip this step when the instance role has the rights.
4. Add this line to `${ZOOID_HOME}/workforce/zooid.yaml` (it reads the domain from `.env`):
   ```yaml
   previews: { origin: 'https://*.${PREVIEW_DOMAIN}' }
   ```
5. Run `deploy/deploy.sh`. It refuses to run while `.env` and `zooid.yaml` disagree.

The domain is built into the images: the web UI may frame only `https://*.<PREVIEW_DOMAIN>` (its CSP), and the
Caddy site exists only in an image built with the domain. A change of `PREVIEW_DOMAIN` therefore needs a deploy
with a build, not `--no-build`.

On this box, previews are only for `runtime: local` agents. The agents here run in containers, so the agents
that run previews are on agent VMs.

### Agent VMs

A VM gets `previews: true` in its `zooid.yaml` when this box has `PREVIEW_DOMAIN` at the time the VM is admitted.
`add-workstation.sh` writes the line into the bundle's `zooid.yaml`. The VM API writes `FABRIUM_PREVIEWS=true` into
the bundle's `.env`, and [the agent sync](#the-agent-sync) writes `previews: true` from it. The VM needs no other
setting: it dials `HOMESERVER_URL`. For a VM that was admitted before: on a VM made by hand, add `previews: true` to
`~/zooid/workforce/zooid.yaml` and restart its service; on a VM of the web UI, add `FABRIUM_PREVIEWS=true` to
`~/zooid/.env`, because the agent sync writes `zooid.yaml`.
The VM's security group stays SSH-only: the tunnel is outbound.

`previews: true` lets the agent run shell commands on the VM through the daemon, outside its harness and its
permission prompts. To allow only some agents, use `previews: { agents: [<name>] }`.

### Turn previews off

1. Remove the `previews:` line from `zooid.yaml` on this box, and `PREVIEW_DOMAIN` and `PREVIEW_DNS_PROVIDER`
   from `.env`.
2. Run `deploy/deploy.sh`. The web UI hides previews, and the preview site and its CSP entry are gone.
3. Optional: set `previews: false` on the VMs. Until then their apps keep running, and their tunnels retry
   against a box that refuses them.
