# Scripts #

All scripts are in `~/Development/git/alphaworkspvt/scripts`. Run them from that directory, for example:

```bash
cd ~/Development/git/alphaworkspvt/scripts
./ai_start.sh
```

## Why these scripts are separate ##

Each service has its own start, stop, and update script. This keeps service-specific setup small and easy to troubleshoot. The `ai_start.sh`, `ai_stop.sh`, and `ai_update.sh` scripts only coordinate those smaller scripts; they do not duplicate their logic.

The start order is:

```
Ollama → SearXNG → Open WebUI → ComfyUI
```

Ollama starts first because Open WebUI and ComfyUI can use it. SearXNG and Open WebUI use Docker, so their scripts first ensure Docker Desktop is running. ComfyUI starts last after the Ollama Server pane is available.

## iTerm2 panel layout ##

`ollama_start.sh` organizes the active iTerm2 window as follows:

```
Main pane | Ollama Server
          | ├─ Ollama Model
          | └─ ComfyUI
```

When Ollama is running, `comfyui_start.sh` creates a ComfyUI pane below the Ollama Server pane. The exact pane proportions depend on the iTerm2 profile, but the server, model session, and ComfyUI process remain together. The scripts store the Ollama pane identifiers only so ComfyUI can be placed below the correct server pane and Ollama can close its own panes safely.

ComfyUI writes generated images to `~/Downloads/ComfyUI-Renders` and keeps ComfyUI-Manager outside the upstream ComfyUI checkout through a symlink. This avoids generated images and external plugins making the ComfyUI Git clone dirty.

## Index ##

1. [AI Work](#ai-work)
2. [Ollama](#ollama)
3. [SearXNG](#searxng)
4. [Open WebUI](#open-webui)
5. [ComfyUI](#comfyui)
6. [General maintenance](#general-maintenance)
7. [Shared support](#shared-support)

## AI Work ##

AI services are started in this order:

```
Ollama → SearXNG → Open WebUI → ComfyUI
```

Use the `ai_*` scripts when you want to manage the complete local AI setup. Use the individual service sections below when troubleshooting or managing one service.
<img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/scripts_001.png" width=70% height=70%>
<details>
<summary><code>ai_start.sh</code> — start all services</summary>

Starts Ollama, SearXNG, Open WebUI, and ComfyUI in dependency order. Reports the local address of each service.

```bash
#!/usr/bin/env bash
# Starts the local AI services through their individual maintenance scripts,
# then confirms that each local HTTP endpoint is reachable.
set -Eeuo pipefail

SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
# shellcheck source=script_logging.sh
source "$SCRIPT_DIR/script_logging.sh"

sleep 3

start_service() {
    local name="$1"
    local script="$2"

    log_info "Starting $name."
    "$SCRIPT_DIR/$script"
}

confirm_service() {
    local name="$1"
    local url="$2"
    local elapsed=0

    while ! curl -fsS "$url" >/dev/null 2>&1; do
        if (( elapsed >= 30 )); then
            log_error "$name did not respond at $url within 30 seconds."
            return 1
        fi
        sleep 1
        elapsed=$((elapsed + 1))
    done

    log_info "$name is running at $url."
}

start_service "Ollama" "ollama_start.sh"
start_service "SearXNG" "searxng_start.sh"
start_service "Open WebUI" "webui_start.sh"
start_service "ComfyUI" "comfyui_start.sh"

confirm_service "Ollama" "http://127.0.0.1:11434"
confirm_service "SearXNG" "http://127.0.0.1:8080"
confirm_service "Open WebUI" "http://127.0.0.1:11435"
confirm_service "ComfyUI" "http://127.0.0.1:8188"

log_info "All AI services are running."
```
</details>

<details>
<summary><code>ai_stop.sh</code> — stop all services</summary>

Stops ComfyUI, Open WebUI, SearXNG, and Ollama in reverse order.

```bash
#!/usr/bin/env bash
# Stops the local AI services through their individual maintenance scripts,
# then confirms that their local HTTP endpoints are no longer reachable.
set -Eeuo pipefail

SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
# shellcheck source=script_logging.sh
source "$SCRIPT_DIR/script_logging.sh"

sleep 3

stop_service() {
    local name="$1"
    local script="$2"

    log_info "Stopping $name."
    "$SCRIPT_DIR/$script"
}

confirm_stopped() {
    local name="$1"
    local url="$2"

    if curl -fsS "$url" >/dev/null 2>&1; then
        log_warning "$name is still responding at $url."
        return 1
    fi

    log_info "$name at $url is shut down."
}

stop_service "ComfyUI" "comfyui_stop.sh"
stop_service "Open WebUI" "webui_stop.sh"
stop_service "SearXNG" "searxng_stop.sh"
stop_service "Ollama" "ollama_stop.sh"

confirm_stopped "ComfyUI" "http://127.0.0.1:8188"
confirm_stopped "Open WebUI" "http://127.0.0.1:11435"
confirm_stopped "SearXNG" "http://127.0.0.1:8080"
confirm_stopped "Ollama" "http://127.0.0.1:11434"

log_info "All AI services are shut down."
```
</details>

<details>
<summary><code>ai_update.sh</code> — update all services</summary>

Stops the services, starts Ollama when needed for model updates, updates all services, then stops everything again.

```bash
#!/usr/bin/env bash
# Updates each local AI service through its dedicated updater. Ollama is
# started temporarily because its model updater requires a running server.
set -Eeuo pipefail

SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
# shellcheck source=script_logging.sh
source "$SCRIPT_DIR/script_logging.sh"

sleep 3

log_info "Stopping AI services before updates."
"$SCRIPT_DIR/ai_stop.sh"

log_info "Starting Ollama for model updates."
"$SCRIPT_DIR/ollama_start.sh"

log_info "Updating Ollama models."
"$SCRIPT_DIR/ollama_update.sh"
log_info "Updating SearXNG."
"$SCRIPT_DIR/searxng_update.sh"
log_info "Updating Open WebUI."
"$SCRIPT_DIR/webui_update.sh"
log_info "Updating ComfyUI."
"$SCRIPT_DIR/comfyui_update.sh"

log_info "Stopping AI services after updates."
"$SCRIPT_DIR/ai_stop.sh"
log_info "All AI services are updated and shut down."
```
</details>

## Ollama ##

<details>
<summary><code>ollama_start.sh</code> — start Ollama</summary>

Starts the Ollama server and opens the default model in iTerm2. Supply a model name to override the default.

Usage
```bash
./ollama_start.sh
./ollama_start.sh llama3.2
```
Script: 

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
source "$SCRIPT_DIR/script_logging.sh"
sleep 3
log_info "Preparing Ollama startup."

# Model to load in the Ollama session pane. Override with:
#   ./ollama_start.sh llama3.1
#   OLLAMA_MODEL=llama3.1 ./ollama_start.sh
OLLAMA_MODEL="${1:-${OLLAMA_MODEL:-llama3.2}}"
OLLAMA_HOST_URL="http://localhost:11434"
PANE_NAME="Ollama: ${OLLAMA_MODEL}"
READY_TIMEOUT=30
STATE_FILE="${HOME}/.ollama_iterm_panes"

if ! command -v ollama >/dev/null 2>&1; then
    log_error "Ollama is not installed or not on PATH. Install it from https://ollama.com/download and try again."
    exit 1
fi

if ! osascript -e 'application "iTerm2" is running' >/dev/null 2>&1; then
    log_error "iTerm2 does not appear to be available. Launch iTerm2 and try again."
    exit 1
fi

# If a server is already running, don't launch a second one in the new pane -
# just swap the command that gets written into that pane.
if pgrep -f "ollama serve" >/dev/null 2>&1; then
    echo "An 'ollama serve' process is already running. The new pane won't start a duplicate."
    SERVER_CMD="echo 'ollama serve is already running elsewhere'"
else
    SERVER_CMD="ollama serve"
fi

# Target the active iTerm2 window and create two new panes. Use the same
# literal printf "\e]1;title\a" command that works interactively for ComfyUI.
# Avoid static iTerm session names because they override terminal title escapes.
#
# Session IDs are retained for ollama_stop.sh and for placing ComfyUI beneath
# the Ollama Server pane.
RESULT=$(osascript <<EOF
tell application "iTerm2"
    if (count of windows) is 0 then
        set currentWin to (create window with default profile)
    else
        set currentWin to current window
    end if
    
    tell currentWin
        -- 1. Target your original active pane and name it "Main"
        tell current session
            set name to "Main"
            
            -- 2. Split vertically to create the Ollama Server sub-window
            set serverSession to (split vertically with default profile)
        end tell
        
        -- 3. Configure the new Server sub-window
        tell serverSession
            write text "printf " & (character id 34) & (character id 92) & "e]1;Ollama Server" & (character id 92) & "a" & (character id 34) & " && ${SERVER_CMD}"
        end tell
        
        -- 4. Split the Server pane horizontally to create the model sub-window underneath it
        tell serverSession
            set modelSession to (split horizontally with default profile)
        end tell
        
        -- Wait a few seconds for the server to initialize
        delay 3
        
        -- 5. Configure the third sub-window for the model
        tell modelSession
            write text "printf " & (character id 34) & (character id 92) & "e]1;Ollama Model: ${OLLAMA_MODEL}" & (character id 92) & "a" & (character id 34) & " && ollama run ${OLLAMA_MODEL}"
        end tell

        return (id of serverSession) & "|" & (id of modelSession)
    end tell
end tell
EOF
)

SERVER_PANE_ID="${RESULT%%|*}"
MODEL_PANE_ID="${RESULT##*|}"

{
    echo "SERVER_PANE_ID=${SERVER_PANE_ID}"
    echo "MODEL_PANE_ID=${MODEL_PANE_ID}"
} > "$STATE_FILE"

echo "Recorded pane IDs in ${STATE_FILE}: server=${SERVER_PANE_ID} model=${MODEL_PANE_ID}"

# Post-hoc confirmation that the server actually came up. This runs after the
# panes are already created, so it's a validation check, not a gate on the
# model start (that's still handled by the AppleScript's own `delay 3`).
echo "Confirming Ollama server is reachable at ${OLLAMA_HOST_URL} (timeout: ${READY_TIMEOUT}s)..."
elapsed=0
until curl -fsS "${OLLAMA_HOST_URL}" >/dev/null 2>&1; do
    if (( elapsed >= READY_TIMEOUT )); then
        echo "Warning: Ollama server did not respond within ${READY_TIMEOUT}s. Check the 'Ollama Server' pane for errors."
        exit 1
    fi
    sleep 1
    elapsed=$((elapsed + 1))
done
echo "Ollama server is up. '${OLLAMA_MODEL}' should be running in the '${PANE_NAME}' pane."
```

</details>

<details>
<summary><code>ollama_stop.sh</code> — stop Ollama</summary>

Closes the Ollama iTerm2 panes and stops remaining Ollama processes.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
source "$SCRIPT_DIR/script_logging.sh"
sleep 3
log_info "Preparing Ollama shutdown."

STATE_FILE="${HOME}/.ollama_iterm_panes"

log_info "Gracefully exiting Ollama sessions and destroying sub-windows."

SERVER_PANE_ID=""
MODEL_PANE_ID=""
if [[ -f "$STATE_FILE" ]]; then
    # shellcheck disable=SC1090
    source "$STATE_FILE"
fi

if osascript -e 'application "iTerm2" is running' >/dev/null 2>&1; then
    if [[ -n "$SERVER_PANE_ID" || -n "$MODEL_PANE_ID" ]]; then
        echo "Closing panes by recorded session ID (server=${SERVER_PANE_ID:-none}, model=${MODEL_PANE_ID:-none})..."
        # NOTE: `close (every session whose id is "...")` reliably fails in
        # iTerm2's AppleScript dictionary (-1728) even with a correct,
        # matching ID - `whose` filtering on the `id` property doesn't work
        # for sessions the way it does for `name`. Looping and comparing
        # IDs directly avoids that entirely.
        osascript <<EOF || echo "Warning: closing by ID failed (see error above). Panes may need to be closed manually."
tell application "iTerm2"
    tell current window
        -- Close one session at a time, in two separate scans. AppleScript's
        -- "repeat with s in sessions of t" binds by index, not by true
        -- object reference - collecting multiple sessions into a list and
        -- closing them afterward invalidates the later indices as soon as
        -- the first close happens ("Invalid index", -1719). Doing one
        -- find-and-close pass per ID sidesteps that: each pass starts with
        -- a fresh, valid index state.
        repeat with t in tabs
            repeat with s in sessions of t
                if (id of s) is "${SERVER_PANE_ID}" then
                    close s
                    exit repeat
                end if
            end repeat
        end repeat
        repeat with t in tabs
            repeat with s in sessions of t
                if (id of s) is "${MODEL_PANE_ID}" then
                    close s
                    exit repeat
                end if
            end repeat
        end repeat
    end tell
end tell
EOF
    else
        echo "No recorded pane IDs found in ${STATE_FILE}. Falling back to a best-effort name match."
        osascript <<'EOF'
tell application "iTerm2"
    tell current window
        try
            close (every session whose name contains "Ollama")
        end try
        try
            close (every session whose name contains "llama")
        end try
    end tell
end tell
EOF
    fi
else
    echo "iTerm2 is not running; skipping pane cleanup."
fi

# Kill any leftover Ollama processes as a safety net, in case a pane was
# already closed manually or wasn't matched above.
# `|| true` keeps `set -e` from aborting when a process isn't running.
pkill -f "ollama run" 2>/dev/null || true
pkill -f "ollama serve" 2>/dev/null || true

rm -f "$STATE_FILE"

echo "Ollama panes closed and processes terminated."
```
</details>

<details>
<summary><code>ollama_update.sh</code> — update installed models</summary>

Checks and pulls updates for installed Ollama models. Ollama must be running.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
source "$SCRIPT_DIR/script_logging.sh"
sleep 3
log_info "Preparing Ollama model updates."

if ! command -v ollama >/dev/null 2>&1; then
    log_error "Ollama is not installed or not on PATH. Install it from https://ollama.com/download and try again."
    exit 1
fi

if ! pgrep -f "ollama serve" >/dev/null 2>&1; then
    log_error "Ollama server does not appear to be running. Start it first, e.g. ./ollama_start.sh"
    exit 1
fi

get_model_id() {
    ollama list | awk -v n="$1" '$1==n {print $2; exit}'
}

# Ollama's CLI has no separate "check for update" step - the only reliable
# way to know if a newer version exists is to attempt `ollama pull`, which
# only re-downloads layers that actually changed (cheap if already current).
# We compare each model's local ID before/after to tell "updated" apart from
# "already current".
update_model() {
    local model="$1"
    local before after
    before="$(get_model_id "$model")"

    if ! ollama pull "$model"; then
        echo "Failed to check/update '$model'."
        return 1
    fi

    after="$(get_model_id "$model")"
    if [[ "$before" != "$after" ]]; then
        echo "'$model' updated (${before} -> ${after})."
    else
        echo "'$model' is already up to date."
    fi
    return 0
}

echo "Fetching installed models..."
mapfile -t MODELS < <(ollama list | tail -n +2 | awk '{print $1}')

if [[ ${#MODELS[@]} -eq 0 ]]; then
    echo "No installed Ollama models found. Nothing to update."
    exit 0
fi

echo
echo "Installed models:"
ollama list
echo
echo "Note: checking for an update means attempting a pull for each model -"
echo "Ollama doesn't expose a way to check without doing this."
echo

echo "How would you like to update?"
echo "  [a] Check/update all models automatically"
echo "  [o] Go one by one and confirm each"
echo "  [n] Cancel"
read -r -p "Choice (a/o/n): " MODE

FAILED=()

case "$MODE" in
    a|A)
        for m in "${MODELS[@]}"; do
            echo
            echo "Checking '$m'..."
            update_model "$m" || FAILED+=("$m")
        done
        ;;
    o|O)
        for m in "${MODELS[@]}"; do
            echo
            read -r -p "Check/update '$m'? (y/n/q to quit) " ans
            case "$ans" in
                y|Y)
                    update_model "$m" || FAILED+=("$m")
                    ;;
                q|Q)
                    echo "Stopping."
                    break
                    ;;
                *)
                    echo "Skipped '$m'."
                    ;;
            esac
        done
        ;;
    *)
        echo "Cancelled. No models were changed."
        exit 0
        ;;
esac

echo
echo "Installed models after update:"
ollama list

if [[ ${#FAILED[@]} -gt 0 ]]; then
    echo
    echo "Finished with errors for: ${FAILED[*]}"
    exit 1
fi

echo
echo "Done."
```
</details>

## SearXNG ##

<details>
<summary><code>searxng_start.sh</code> — start SearXNG</summary>

Starts Docker Desktop when needed, then starts SearXNG at `http://localhost:8080`.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

LOG_SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
source "$LOG_SCRIPT_DIR/script_logging.sh"

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
COMPOSE_DIR="$(cd "$SCRIPT_DIR/../docker/searxng" && pwd)"
COMPOSE_FILE="$COMPOSE_DIR/compose.yaml"

sleep 3

ensure_docker() {
    if docker info >/dev/null 2>&1; then
        log_info "Docker is running."
        return
    fi

    log_warning "Docker is not running. Starting Docker Desktop."
    open -a Docker
    log_info "Waiting for Docker to become ready."
    for _ in {1..60}; do
        sleep 1
        if docker info >/dev/null 2>&1; then
            log_info "Docker is ready."
            return
        fi
    done

    log_error "Docker did not become ready within 60 seconds."
    exit 1
}

ensure_docker

log_info "Starting SearXNG."
docker compose --project-directory "$COMPOSE_DIR" -f "$COMPOSE_FILE" up -d
log_info "SearXNG is available at http://localhost:8080"
```
</details>

<details>
<summary><code>searxng_stop.sh</code> — stop SearXNG</summary>

Stops the SearXNG Docker containers.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

LOG_SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
source "$LOG_SCRIPT_DIR/script_logging.sh"

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
COMPOSE_DIR="$(cd "$SCRIPT_DIR/../docker/searxng" && pwd)"
COMPOSE_FILE="$COMPOSE_DIR/compose.yaml"

sleep 3

ensure_docker() {
    if docker info >/dev/null 2>&1; then
        log_info "Docker is running."
        return
    fi

    log_warning "Docker is not running. Starting Docker Desktop."
    open -a Docker
    log_info "Waiting for Docker to become ready."
    for _ in {1..60}; do
        sleep 1
        if docker info >/dev/null 2>&1; then
            log_info "Docker is ready."
            return
        fi
    done

    log_error "Docker did not become ready within 60 seconds."
    exit 1
}

ensure_docker

log_info "Stopping SearXNG."
docker compose --project-directory "$COMPOSE_DIR" -f "$COMPOSE_FILE" stop
log_info "SearXNG and Valkey have been stopped."
```
</details>

<details>
<summary><code>searxng_update.sh</code> — update SearXNG</summary>

Pulls the configured Docker images and recreates the SearXNG containers.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

LOG_SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
source "$LOG_SCRIPT_DIR/script_logging.sh"

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
COMPOSE_DIR="$(cd "$SCRIPT_DIR/../docker/searxng" && pwd)"
COMPOSE_FILE="$COMPOSE_DIR/compose.yaml"

sleep 3

ensure_docker() {
    if docker info >/dev/null 2>&1; then
        log_info "Docker is running."
        return
    fi

    log_warning "Docker is not running. Starting Docker Desktop."
    open -a Docker
    log_info "Waiting for Docker to become ready."
    for _ in {1..60}; do
        sleep 1
        if docker info >/dev/null 2>&1; then
            log_info "Docker is ready."
            return
        fi
    done

    log_error "Docker did not become ready within 60 seconds."
    exit 1
}

ensure_docker

log_info "Checking the SearXNG Compose configuration."
docker compose --project-directory "$COMPOSE_DIR" -f "$COMPOSE_FILE" config -q

log_info "Downloading the configured SearXNG and Valkey images."
docker compose --project-directory "$COMPOSE_DIR" -f "$COMPOSE_FILE" pull

log_info "Applying the update."
docker compose --project-directory "$COMPOSE_DIR" -f "$COMPOSE_FILE" up -d

log_info "SearXNG status:"
docker compose --project-directory "$COMPOSE_DIR" -f "$COMPOSE_FILE" ps
log_info "Update complete. Persistent SearXNG and Valkey volumes were not changed."
```
</details>

## Open WebUI ##

<details>
<summary><code>webui_start.sh</code> — start Open WebUI</summary>

Starts Docker Desktop when needed, then starts Open WebUI at `http://localhost:11435`.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

LOG_SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
source "$LOG_SCRIPT_DIR/script_logging.sh"

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
COMPOSE_DIR="$(cd "$SCRIPT_DIR/../docker/open-webui" && pwd)"

sleep 3

ensure_docker() {
    if docker info >/dev/null 2>&1; then
        log_info "Docker is running."
        return
    fi

    log_warning "Docker is not running. Starting Docker Desktop."
    open -a Docker
    log_info "Waiting for Docker to become ready."
    for _ in {1..60}; do
        sleep 1
        if docker info >/dev/null 2>&1; then
            log_info "Docker is ready."
            return
        fi
    done

    log_error "Docker did not become ready within 60 seconds."
    exit 1
}

ensure_docker

log_info "Starting Open WebUI."
docker compose --project-directory "$COMPOSE_DIR" -f "$COMPOSE_DIR/compose.yaml" up -d
log_info "Open WebUI is available at http://localhost:11435"
```
</details>

<details>
<summary><code>webui_stop.sh</code> — stop Open WebUI</summary>

Stops the Open WebUI Docker container.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

LOG_SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
source "$LOG_SCRIPT_DIR/script_logging.sh"

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
COMPOSE_DIR="$(cd "$SCRIPT_DIR/../docker/open-webui" && pwd)"

sleep 3

ensure_docker() {
    if docker info >/dev/null 2>&1; then
        log_info "Docker is running."
        return
    fi

    log_warning "Docker is not running. Starting Docker Desktop."
    open -a Docker
    log_info "Waiting for Docker to become ready."
    for _ in {1..60}; do
        sleep 1
        if docker info >/dev/null 2>&1; then
            log_info "Docker is ready."
            return
        fi
    done

    log_error "Docker did not become ready within 60 seconds."
    exit 1
}

ensure_docker

log_info "Stopping Open WebUI."
docker compose --project-directory "$COMPOSE_DIR" -f "$COMPOSE_DIR/compose.yaml" stop
log_info "Open WebUI has been stopped."
```
</details>

<details>
<summary><code>webui_update.sh</code> — update Open WebUI</summary>

Pulls the configured Docker image and recreates the Open WebUI container without removing its data volume.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

LOG_SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
source "$LOG_SCRIPT_DIR/script_logging.sh"

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
COMPOSE_DIR="$(cd "$SCRIPT_DIR/../docker/open-webui" && pwd)"

sleep 3

ensure_docker() {
    if docker info >/dev/null 2>&1; then
        log_info "Docker is running."
        return
    fi

    log_warning "Docker is not running. Starting Docker Desktop."
    open -a Docker
    log_info "Waiting for Docker to become ready."
    for _ in {1..60}; do
        sleep 1
        if docker info >/dev/null 2>&1; then
            log_info "Docker is ready."
            return
        fi
    done

    log_error "Docker did not become ready within 60 seconds."
    exit 1
}

ensure_docker

log_info "Checking the Open WebUI Compose configuration."
docker compose --project-directory "$COMPOSE_DIR" -f "$COMPOSE_DIR/compose.yaml" config -q

log_info "Downloading the configured Open WebUI image."
docker compose --project-directory "$COMPOSE_DIR" -f "$COMPOSE_DIR/compose.yaml" pull

log_info "Applying the update."
docker compose --project-directory "$COMPOSE_DIR" -f "$COMPOSE_DIR/compose.yaml" up -d

log_info "Open WebUI status:"
docker compose --project-directory "$COMPOSE_DIR" -f "$COMPOSE_DIR/compose.yaml" ps
log_info "Update complete. Your Open WebUI data volume was not changed."
```
</details>

## ComfyUI ##

<details>
<summary><code>comfyui_start.sh</code> — start ComfyUI</summary>

Creates or verifies the external ComfyUI-Manager link, ensures `~/Downloads/ComfyUI-Renders` exists, and starts ComfyUI at `http://localhost:8188`.

```bash
#!/usr/bin/env bash
# README
#
# Starts ComfyUI in a new iTerm split using the py_env_312 Conda environment.
# Before launching, it maintains the external ComfyUI-Manager package link and
# ensures rendered images are saved outside the ComfyUI Git checkout.
set -Eeuo pipefail

SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
# shellcheck source=script_logging.sh
source "$SCRIPT_DIR/script_logging.sh"

COMFYUI_DIR="/Users/rajiv/Development/git/ComfyUI"
MANAGER_DIR="/Users/rajiv/Development/git/ComfyUI-Manager"
MANAGER_LINK="$COMFYUI_DIR/custom_nodes/ComfyUI-Manager"
RENDERS_DIR="$HOME/Downloads/ComfyUI-Renders"
OLLAMA_STATE_FILE="$HOME/.ollama_iterm_panes"
SERVER_PANE_ID=""

# Allow a just-closed ComfyUI process and iTerm session to settle before setup.
sleep 3

# ComfyUI scans every immediate child of a custom_nodes directory as a node.
# Linking the external Manager package here keeps it outside ComfyUI while
# preventing its js, docs, tests, and misc folders from being loaded as nodes.
log_info "Preparing ComfyUI startup."
log_info "Checking the external ComfyUI-Manager package."
if [[ -L "$MANAGER_LINK" ]]; then
    log_info "ComfyUI-Manager link already exists: $MANAGER_LINK"
elif [[ -e "$MANAGER_LINK" ]]; then
    log_error "ComfyUI-Manager entry exists but is not a symlink: $MANAGER_LINK"
    log_error "Leaving it unchanged to avoid overwriting files."
    exit 1
elif [[ ! -d "$MANAGER_DIR" ]]; then
    log_error "ComfyUI-Manager directory not found: $MANAGER_DIR"
    exit 1
else
    log_info "Creating ComfyUI-Manager link."
    ln -s "$MANAGER_DIR" "$MANAGER_LINK"
    log_info "Created ComfyUI-Manager link: $MANAGER_LINK"
fi

# Rendered images are personal output, not source code. Keeping them in Downloads
# prevents generated files from cluttering the ComfyUI Git checkout.
log_info "Checking the render output directory."
if [[ -e "$RENDERS_DIR" && ! -d "$RENDERS_DIR" ]]; then
    log_error "Render output path exists but is not a directory: $RENDERS_DIR"
    exit 1
elif [[ -d "$RENDERS_DIR" ]]; then
    log_info "Render output directory already exists: $RENDERS_DIR"
else
    log_info "Creating render output directory: $RENDERS_DIR"
    mkdir -p "$RENDERS_DIR"
fi

if [[ -f "$OLLAMA_STATE_FILE" ]]; then
    # shellcheck disable=SC1090
    source "$OLLAMA_STATE_FILE"
fi

log_info "Opening ComfyUI in a new iTerm split."
if [[ -n "$SERVER_PANE_ID" ]]; then
    log_info "Placing ComfyUI below the Ollama Server pane."
    osascript - "$SERVER_PANE_ID" <<'APPLESCRIPT'
on run argv
    set serverID to item 1 of argv
    tell application "iTerm2"
        set serverSession to missing value
        repeat with aWindow in windows
            repeat with aTab in tabs of aWindow
                repeat with aSession in sessions of aTab
                    if (id of aSession) is serverID then
                        set serverSession to aSession
                        exit repeat
                    end if
                end repeat
                if serverSession is not missing value then exit repeat
            end repeat
            if serverSession is not missing value then exit repeat
        end repeat

        if serverSession is missing value then error "Ollama Server pane was not found."
        tell serverSession
            set newSession to (split horizontally with default profile)
        end tell
        tell newSession
            -- Write the exact printf "\e]1;ComfyUI\a" command that works
            -- interactively. Do not set a static iTerm name: it overrides
            -- iTerm's usual "ComfyUI (python)" presentation.
            write text "cd /Users/rajiv/Development/git/ComfyUI && conda activate py_env_312 && printf " & (character id 34) & (character id 92) & "e]1;ComfyUI" & (character id 92) & "a" & (character id 34) & " && exec python main.py --output-directory /Users/rajiv/Downloads/ComfyUI-Renders"
        end tell
    end tell
end run
APPLESCRIPT
else
    log_warning "No Ollama Server pane was recorded; using the current iTerm pane."
    osascript <<'APPLESCRIPT'
tell application "iTerm2"
    tell current session of current window
        set newSession to (split vertically with default profile)
    end tell
    tell newSession
        -- Write the exact printf "\e]1;ComfyUI\a" command that works
        -- interactively. Do not set a static iTerm name: it overrides
        -- iTerm's usual "ComfyUI (python)" presentation.
        write text "cd /Users/rajiv/Development/git/ComfyUI && conda activate py_env_312 && printf " & (character id 34) & (character id 92) & "e]1;ComfyUI" & (character id 92) & "a" & (character id 34) & " && exec python main.py --output-directory /Users/rajiv/Downloads/ComfyUI-Renders"
    end tell
end tell
APPLESCRIPT
fi

log_info "ComfyUI is launching. Rendered images will be saved to: $RENDERS_DIR"
log_info "ComfyUI is available at http://localhost:8188"
```
</details>

<details>
<summary><code>comfyui_stop.sh</code> — stop ComfyUI</summary>

Stops ComfyUI and offers to remove the ComfyUI-Manager symlink.

```bash
#!/usr/bin/env bash
# README
#
# Stops ComfyUI and its iTerm session. It then offers to remove each symlink
# created by the ComfyUI launcher, without deleting a regular file or folder.
set -Eeuo pipefail

SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
# shellcheck source=script_logging.sh
source "$SCRIPT_DIR/script_logging.sh"

COMFYUI_DIR="/Users/rajiv/Development/git/ComfyUI"
MANAGER_LINK="$COMFYUI_DIR/custom_nodes/ComfyUI-Manager"

# Allow the current terminal command to settle before stopping ComfyUI.
sleep 3

log_info "Starting ComfyUI shutdown."

# Stop only the ComfyUI Python process. A missing process is informational.
if pkill -f "python main.py"; then
    log_info "ComfyUI process stopped."
else
    log_warning "No running ComfyUI process was found."
fi

# The launcher uses exec for python main.py. Once that process is stopped,
# the shell exits and iTerm closes the dedicated ComfyUI split automatically.
log_info "ComfyUI pane will close when its process exits."

# The launcher creates this Manager link. It is removed only after confirmation.
if [[ -L "$MANAGER_LINK" ]]; then
    printf '%s[INFO]%s Remove symlink %s? [y/N] ' "$LOG_INFO_COLOR" "$LOG_RESET" "$MANAGER_LINK"
    read -r reply
    case "$reply" in
        y|Y|yes|YES)
            rm "$MANAGER_LINK"
            log_info "Removed symlink: $MANAGER_LINK"
            ;;
        *)
            log_info "Keeping symlink: $MANAGER_LINK"
            ;;
    esac
elif [[ -e "$MANAGER_LINK" ]]; then
    log_warning "Not removing non-symlink path: $MANAGER_LINK"
else
    log_info "No managed symlink found: $MANAGER_LINK"
fi

log_info "ComfyUI shutdown complete."
```
</details>

<details>
<summary><code>comfyui_update.sh</code> — update ComfyUI</summary>

Updates the ComfyUI and ComfyUI-Manager repositories, then refreshes their Python requirements in `py_env_312`.

```bash
#!/usr/bin/env bash
# README
#
# Updates the external ComfyUI and ComfyUI-Manager checkouts, then refreshes
# each package's Python requirements in the py_env_312 Conda environment.
set -Eeuo pipefail

SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
# shellcheck source=script_logging.sh
source "$SCRIPT_DIR/script_logging.sh"

COMFYUI_DIR="$HOME/Development/git/ComfyUI"
MANAGER_DIR="$HOME/Development/git/ComfyUI-Manager"
CONDA_ENV="py_env_312"

# Allow a just-stopped ComfyUI process to settle before updating its files.
sleep 3

log_info "Preparing ComfyUI updates."
if [[ ! -d "$COMFYUI_DIR/.git" ]]; then
    log_error "ComfyUI checkout not found: $COMFYUI_DIR"
    exit 1
fi

if [[ ! -d "$MANAGER_DIR/.git" ]]; then
    log_error "ComfyUI-Manager checkout not found: $MANAGER_DIR"
    exit 1
fi

if ! command -v conda >/dev/null 2>&1; then
    log_error "Conda is not available in PATH."
    exit 1
fi

CONDA_SH="$(conda info --base)/etc/profile.d/conda.sh"
if [[ ! -f "$CONDA_SH" ]]; then
    log_error "Conda activation script not found: $CONDA_SH"
    exit 1
fi

log_info "Pulling ComfyUI updates."
git -C "$COMFYUI_DIR" pull --ff-only

log_info "Pulling ComfyUI-Manager updates."
git -C "$MANAGER_DIR" pull --ff-only

log_info "Activating Conda environment: $CONDA_ENV"
source "$CONDA_SH"
conda activate "$CONDA_ENV"

log_info "Updating ComfyUI requirements."
python -m pip install --upgrade -r "$COMFYUI_DIR/requirements.txt"

log_info "Updating ComfyUI-Manager requirements."
python -m pip install --upgrade -r "$MANAGER_DIR/requirements.txt"

log_info "Deactivating Conda environment."
conda deactivate

log_info "ComfyUI and ComfyUI-Manager are up to date."
```
</details>

## General maintenance ##

<details>
<summary><code>brew_update.sh</code> — update Homebrew</summary>

Runs `brew doctor`, updates formula metadata, upgrades installed packages, and removes old downloads and caches.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
# shellcheck source=script_logging.sh
source "$SCRIPT_DIR/script_logging.sh"

# Allow any just-finished package-manager command to settle before updating.
sleep 3

if ! command -v brew >/dev/null 2>&1; then
    log_error "Homebrew is not installed or is not available in PATH."
    exit 1
fi

log_info "Checking Homebrew health."
brew doctor

log_info "Updating Homebrew formula metadata."
brew update

log_info "Upgrading installed Homebrew packages."
brew upgrade --greedy

log_info "Removing outdated Homebrew downloads and caches."
brew cleanup

log_info "Homebrew update complete."
```
</details>

<details>
<summary><code>git_repo_status.sh</code> — audit local Git repositories</summary>

Checks each Git repository directly inside `~/Development/git`. It reports uncommitted changes, branch divergence, and differing file names. By default, clean branches that are only behind `origin` are fast-forwarded.

Usage:
```bash
./git_repo_status.sh
./git_repo_status.sh --no-pull
```
Script:
```bash
#!/usr/bin/env bash
# README
#
# Audits every Git repository directly inside ~/Development/git. For each
# checkout, it fetches origin, reports uncommitted changes, commit divergence,
# differing files, and the next action to take.
#
# Usage:
#   git_repo_status.sh            Fetch and fast-forward clean branches.
#   git_repo_status.sh --no-pull  Fetch and report only; do not update branches.
#
# A pull is attempted only when the working tree is clean and the local branch
# is behind origin without local commits. Diverged, locally modified, and
# unpublished branches are never changed; the script prints instructions.
set -u -o pipefail

SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
# shellcheck source=script_logging.sh
source "$SCRIPT_DIR/script_logging.sh"

GIT_ROOT="${GIT_ROOT:-$HOME/Development/git}"
PULL_UPDATES=true

log_info "Use --no-pull to inspect repositories without updating local branches."
sleep 5

usage() {
    echo "Usage: $(basename "$0") [--no-pull]"
    echo ""
    echo "Checks each direct Git checkout in $GIT_ROOT. By default, clean branches"
    echo "that are only behind origin are updated with a fast-forward-only pull."
}

if [[ "${1:-}" == "--no-pull" ]]; then
    PULL_UPDATES=false
elif [[ $# -ne 0 ]]; then
    usage >&2
    exit 2
fi

if [[ ! -d "$GIT_ROOT" ]]; then
    echo "Git root not found: $GIT_ROOT" >&2
    exit 1
fi

found_repo=false

for repo in "$GIT_ROOT"/*; do
    [[ -d "$repo" ]] || continue
    git -C "$repo" rev-parse --is-inside-work-tree >/dev/null 2>&1 || continue
    found_repo=true

    name=$(basename "$repo")
    echo
    echo "=== $name ==="

    branch=$(git -C "$repo" branch --show-current)
    if [[ -z "$branch" ]]; then
        echo "Action: checkout a branch before updating; repository is in detached HEAD state."
        continue
    fi

    if ! git -C "$repo" remote get-url origin >/dev/null 2>&1; then
        echo "Action: add an origin remote before comparing or pulling."
        continue
    fi

    if ! git -C "$repo" fetch --prune origin; then
        echo "Action: resolve the fetch failure, then run this script again."
        continue
    fi

    origin_branch="origin/$branch"
    if ! git -C "$repo" rev-parse --verify --quiet "refs/remotes/$origin_branch" >/dev/null; then
        echo "Branch: $branch"
        echo "Action: publish this private branch with: git push -u origin $branch"
        continue
    fi

    read -r ahead behind < <(git -C "$repo" rev-list --left-right --count "HEAD...$origin_branch")
    echo "Branch: $branch ($ahead local commit(s) ahead, $behind remote commit(s) behind)"

    changes=$(git -C "$repo" status --short)
    if [[ -n "$changes" ]]; then
        echo "Working tree changes:"
        printf '%s\n' "$changes"
    else
        echo "Working tree changes: none"
    fi

    if [[ "$ahead" -gt 0 || "$behind" -gt 0 ]]; then
        echo "Files differing from $origin_branch:"
        git -C "$repo" diff --name-status "$origin_branch" HEAD || true
    fi

    if [[ -n "$changes" ]]; then
        echo "Action: commit, stash, or discard the working-tree changes before pulling."
    elif [[ "$ahead" -gt 0 && "$behind" -gt 0 ]]; then
        echo "Action: reconcile the diverged branch with $origin_branch, then push the result."
    elif [[ "$ahead" -gt 0 ]]; then
        echo "Action: push local commits with: git -C \"$repo\" push origin $branch"
    elif [[ "$behind" -gt 0 && "$PULL_UPDATES" == true ]]; then
        if git -C "$repo" pull --ff-only origin "$branch"; then
            echo "Action: updated successfully."
        else
            echo "Action: fast-forward pull failed; inspect the repository before retrying."
        fi
    elif [[ "$behind" -gt 0 ]]; then
        echo "Action: pull updates with: git -C \"$repo\" pull --ff-only origin $branch"
    else
        echo "Action: no work needed."
    fi
done

if [[ "$found_repo" == false ]]; then
    echo "No Git repositories found directly inside: $GIT_ROOT" >&2
    exit 1
fi
```

</details>

## Shared support ##

<details>
<summary><code>script_logging.sh</code> — shared terminal logging</summary>

This support file is sourced by the maintenance and service scripts. It provides colored `[INFO]`, `[WARNING]`, and `[ERROR]` messages in an interactive terminal, while keeping redirected output plain.

It is not run directly.

```brew
#!/usr/bin/env bash
# Shared terminal-aware logging for maintenance scripts.
#
# Colors are used only in an interactive terminal. Redirected output remains
# plain text so it is suitable for files, launch agents, and other scripts.

if [[ -t 1 ]]; then
    LOG_INFO_COLOR=$'\033[1;34m'
    LOG_WARNING_COLOR=$'\033[1;33m'
    LOG_ERROR_COLOR=$'\033[1;31m'
    LOG_RESET=$'\033[0m'
else
    LOG_INFO_COLOR=''
    LOG_WARNING_COLOR=''
    LOG_ERROR_COLOR=''
    LOG_RESET=''
fi

log_info() {
    printf '%s[INFO]%s %s\n' "$LOG_INFO_COLOR" "$LOG_RESET" "$*"
}

log_warning() {
    printf '%s[WARNING]%s %s\n' "$LOG_WARNING_COLOR" "$LOG_RESET" "$*" >&2
}

log_error() {
    printf '%s[ERROR]%s %s\n' "$LOG_ERROR_COLOR" "$LOG_RESET" "$*" >&2
}
```
</details>
