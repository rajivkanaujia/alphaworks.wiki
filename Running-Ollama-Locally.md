> **Last content update:** 2026-09-02 (adapted from the August 2026 setup notes; see [page history](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally/_history)).
>
> **Mac platform:** This guide documents an Apple Silicon (`arm64`) Mac. Screenshots and version output reflect the original setup.

# Running Ollama Locally

Follow these four sections in order to install Ollama and Open WebUI, add Internet search, organize Docker, and compare local models.

1. [Install Ollama and Open WebUI](#1-install-ollama-and-open-webui)
2. [Enable Internet Search](#2-enable-internet-search)
3. [Organize Docker](#3-organize-docker)
4. [Use Multiple Models](#4-use-multiple-models)

## 1. Install Ollama and Open WebUI

### 1.1 What this guide builds

Ollama runs models directly on the Mac. Open WebUI provides a browser interface in Docker. Section 2 adds SearXNG for Internet search, section 3 moves the Docker configuration into a Git-managed folder, and section 4 enables model comparisons.

| Component | Purpose | Local address |
| --- | --- | --- |
| Ollama | Run downloaded models on the Mac | `http://localhost:11434` |
| Open WebUI | Chat with the models in a browser | `http://localhost:3000` |
| SearXNG, added in section 2 | Retrieve Internet search results | `http://localhost:8080` |

### 1.2 Prerequisites

Use Terminal or iTerm on an Apple Silicon Mac with [Homebrew installed](https://github.com/rajivkanaujia/alphaworks/wiki/Installing-Homebrew). Allow disk space for model downloads. Larger models require more memory; download sizes below are examples from the original notes, not memory requirements.

### 1.3 Install and start Ollama

```bash
brew install ollama
```

To start ollama now and restart at login, use following command. Do note that I don't run it as a service.

```bash
brew services start ollama
```

Check the version

```bash
ollama --version
```

Alternatively, run `ollama serve` in a dedicated terminal if you prefer a foreground server. Choose one method; do not start a second server while the service is running. Ollama may create a key pair under `~/.ollama/` on its first start.

Check the server:

```bash
curl -fsS http://localhost:11434
```

Expected response: `Ollama is running`.

### 1.4 Download and try a model

In another terminal:

```bash
ollama run llama3.2
```

The first run downloads the model. Enter a question at the prompt and use `/bye` to leave the chat. Add Mistral and check the installed models:

```bash
ollama pull mistral
ollama list
curl -fsS http://localhost:11434/api/tags
```

The original downloads were approximately 2.0 GB for `llama3.2` and 4.4 GB for `mistral`.

### 1.5 Install and initialize Docker Desktop

```bash
brew install --cask docker-desktop
open -a Docker
```

Because macOS requires explicit permission to run containerization frameworks, you must initialize the application manually:
* Open Spotlight (Cmd + Space), type Docker, and press Enter.
* Click Open on the macOS security warning.
* Accept the service agreement terms.
Select Use recommended settings and enter your macOS user password when prompted to grant privileged access

Complete Docker Desktop's first-run setup. The original installation used the recommended settings. Wait until the Docker engine is running.

<a href="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p1_01.png"><img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p1_01.png" alt="Docker Desktop initial setup" width="700"></a>

Verify Docker:

```bash
docker --version
docker compose version
docker run --rm hello-world
```

Look for `Hello from Docker!` in the output.

### 1.6 Start Open WebUI

This setup keeps Ollama on the Mac and runs only the interface in Docker:

```bash
docker run -d \
  -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -e OLLAMA_BASE_URL=http://host.docker.internal:11434 \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:main
```

The `open-webui` named volume stores chats and settings. The `main` image tag follows the project's published image and can change over time. The port mapping makes the interface available on the Mac's network interfaces; use `127.0.0.1:3000:8080` instead if only local browser access is intended.

```bash
docker ps --filter name=open-webui
docker logs --tail 50 open-webui
```

<a href="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p1_02.png"><img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p1_02.png" alt="Docker Desktop showing Open WebUI" width="900"></a>

Open [Open WebUI](http://localhost:3000), complete the initial account setup, and choose an installed model such as `llama3.2` or `mistral`.

<a href="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p1_03.png"><img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p1_03.png" alt="Open WebUI with a local model selected" width="600"></a>

If the model list is empty, confirm that Ollama is running and test the connection from the container:

```bash
docker exec open-webui curl -fsS http://host.docker.internal:11434/api/tags
```

In the Open WebUI administrator settings, check the Ollama connection URL: `http://host.docker.internal:11434`. Inside the container, `localhost` refers to the container itself. See the [Ollama networking FAQ](https://docs.ollama.com/faq) if the host service cannot be reached.

### 1.7 Select a default model

Open **Admin Panel → Settings → Models**. Find the model and open its management/action menu. In the interface shown below, **Set as Selected Model** selects it. Menu labels may differ between releases.

<a href="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p1_06.png"><img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p1_06.png" alt="Open WebUI menu with Admin Panel" width="250"></a>

<a href="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p1_07.png"><img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p1_07.png" alt="Open WebUI model management" width="900"></a>

### 1.8 Optional: use Ollama with Continue in VS Code

The source setup also used Continue for coding: a smaller autocomplete model and a larger chat/edit model.

```bash
ollama pull qwen2.5-coder:1.5b
ollama pull qwen3-coder:30b
ollama pull llama3.1:8b
ollama pull nomic-embed-text
```

The original Qwen downloads were approximately 986 MB and 18 GB respectively. Only download the models you intend to use; the larger model needs substantially more resources.

Install the Continue extension in VS Code and open its local YAML configuration. Merge the relevant entries into your configuration:

```yaml
name: Main Config
version: 1.0.0
schema: v1
models:
  - name: Qwen3 30B Chat
    provider: ollama
    model: qwen3-coder:30b
    roles:
      - chat
      - edit
      - apply
  - name: Qwen2.5-Coder 1.5B
    provider: ollama
    model: qwen2.5-coder:1.5b
    roles:
      - autocomplete
  - name: Llama 3.1 8B
    provider: ollama
    model: llama3.1:8b
    roles:
      - chat
  - name: Nomic Embed
    provider: ollama
    model: nomic-embed-text:latest
    roles:
      - embed
```

Save the configuration, then choose a chat model in Continue. Role configuration is documented in the [Continue Ollama guide](https://docs.continue.dev/guides/ollama-guide).

<a href="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p1_04.png"><img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p1_04.png" alt="Continue configuration in VS Code" width="850"></a>

<a href="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p1_05.png"><img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p1_05.png" alt="Continue model selector" width="400"></a>

### 1.9 Checkpoint

Before section 2, confirm that `ollama list` shows your models, Docker Desktop is running, and a model responds in Open WebUI at `http://localhost:3000`.

### 1.10 Sample scripts: start, stop, and update Ollama models

Save the following examples as the indicated filenames in your own `scripts` directory. These samples use local addresses and contain no embedded credentials.

The start and stop scripts use **iTerm2** and macOS AppleScript. The start script creates server and model panes in the active iTerm2 window and records their session IDs in `~/.ollama_iterm_panes`. Allow iTerm2 automation if macOS prompts for it. Run the stop script with the same iTerm2 window active.

Use **Bash 4 or newer** for these examples: `ollama_update.sh` uses `mapfile`, which is unavailable in the Bash 3.2 shipped with macOS. Install Homebrew Bash if needed and check that it is first on your `PATH`:

```bash
brew install bash
export PATH="$(brew --prefix)/bin:$PATH"
bash --version
```

From the directory where you saved the scripts, run the appropriate command:

```bash
bash ollama_start.sh
bash ollama_start.sh llama3.1
bash ollama_update.sh
bash ollama_stop.sh
```

The two start commands above are alternatives: the first uses the default model, and the second selects a model explicitly. Start once, update when needed, and stop when finished. The start script records one pair of pane IDs; repeatedly starting it can leave earlier panes untracked.

If you previously enabled the Homebrew Ollama service, stop that service before using these scripts to manage the server lifecycle:

```bash
brew services stop ollama
```

`ollama_update.sh` pulls updates for installed **models**; it does not upgrade the Ollama application. The stop script closes the recorded panes and then uses `pkill` for all matching `ollama run` and `ollama serve` processes, including sessions started elsewhere.

#### 1.10.1 `ollama_start.sh`

Start the Ollama server and model session in iTerm2 panes, then check whether the server is reachable.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

# Model to load in the Ollama session pane. Override with:
#   ./ollama_start.sh llama3.1
#   OLLAMA_MODEL=llama3.1 ./ollama_start.sh
OLLAMA_MODEL="${1:-${OLLAMA_MODEL:-llama3.2}}"
OLLAMA_HOST_URL="http://localhost:11434"
PANE_NAME="Ollama: ${OLLAMA_MODEL}"
READY_TIMEOUT=30
STATE_FILE="${HOME}/.ollama_iterm_panes"

if ! command -v ollama >/dev/null 2>&1; then
    echo "ollama is not installed or not on PATH. Install it from https://ollama.com/download and try again."
    exit 1
fi

if ! osascript -e 'application "iTerm2" is running' >/dev/null 2>&1; then
    echo "iTerm2 does not appear to be available. Launch iTerm2 and try again."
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

# Target the active iTerm2 window and create two new sub-windows (panes).
# We still `set name` for readability in the UI, but iTerm2 will rename the
# title to match each pane's running job once it starts (e.g. "ollama",
# "llama-server") - so we also capture each pane's unique, stable session ID
# and hand it to ollama_stop.sh via a state file, since that's the only
# reliable way to find these panes again later.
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
            set name to "Ollama Server"
            write text "${SERVER_CMD}"
        end tell

        -- 4. Split the Server pane horizontally to create the model sub-window underneath it
        tell serverSession
            set modelSession to (split horizontally with default profile)
        end tell

        -- Wait a few seconds for the server to initialize
        delay 3

        -- 5. Configure the third sub-window for the model
        tell modelSession
            set name to "${PANE_NAME}"
            write text "ollama run ${OLLAMA_MODEL}"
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

#### 1.10.2 `ollama_stop.sh`

Close the recorded iTerm2 sessions, terminate matching Ollama processes, and remove the pane-state file.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

STATE_FILE="${HOME}/.ollama_iterm_panes"

echo "Gracefully exiting Ollama sessions and destroying sub-windows..."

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

#### 1.10.3 `ollama_update.sh`

Choose whether to pull all installed models, confirm updates individually, or cancel. Keep the Ollama server running while updating models.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

if ! command -v ollama >/dev/null 2>&1; then
    echo "ollama is not installed or not on PATH. Install it from https://ollama.com/download and try again."
    exit 1
fi

if ! pgrep -f "ollama serve" >/dev/null 2>&1; then
    echo "Ollama server does not appear to be running. Start it first, e.g. ./ollama_start.sh"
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

---

## 2. Enable Internet Search

### 2.1 Goal and prerequisites

Add SearXNG to the working Ollama and Open WebUI installation from section 1. The model remains local; search queries and page retrieval use the Internet. This SearXNG setup does not require an OpenAI or Google Search API key.

The source notes recorded `arm64`, macOS 26.5.2, Ollama 0.32.9, Docker 29.7.2, and Docker Compose v5.3.1. These are historical observations, not required versions.

```bash
uname -m
sw_vers
ollama --version
ollama list
docker --version
docker compose version
curl -fsS http://localhost:11434/api/tags
curl -fsS http://localhost:11434/api/tags | jq
```

If Ollama is stopped, start it using the method chosen in section 1. If you use `jq` to format JSON, install it with `brew install jq`.

### 2.2 Create the SearXNG folder

```bash
mkdir -p ~/AI/searxng
cd ~/AI/searxng
curl -fsSL -o docker-compose.yml \
  https://raw.githubusercontent.com/searxng/searxng/master/container/docker-compose.yml
curl -fsSL -o .env.example \
  https://raw.githubusercontent.com/searxng/searxng/master/container/.env.example
cp .env.example .env
nano .env
```

This uses the [SearXNG container configuration](https://github.com/searxng/searxng/blob/master/container/docker-compose.yml). Set this entry in `.env`:

```dotenv
SEARXNG_HOST=127.0.0.1
```

Use an IP address, not `localhost`: the original attempt with `SEARXNG_HOST=localhost` failed with `invalid IP address: localhost`. This Compose file uses `SEARXNG_HOST`, not the `SEARXNG_HOSTNAME` setting found in some other guides.

In nano, save with **Ctrl+O**, press **Enter**, then exit with **Ctrl+X**.

### 2.3 Start and test SearXNG

```bash
docker compose config
docker compose up -d
docker compose ps
```

Check that `searxng-core` and `searxng-valkey` are up. The original port mapping was `127.0.0.1:8080->8080/tcp`.

<a href="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p2_01.png"><img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p2_01.png" alt="SearXNG containers in Docker Desktop" width="900"></a>

Open [SearXNG](http://localhost:8080) and try a search.

<a href="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p2_02.png"><img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p2_02.png" alt="SearXNG search page" width="450"></a>

<a href="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p2_03.png"><img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p2_03.png" alt="Example SearXNG search results" width="650"></a>

### 2.4 Enable JSON search results

Open WebUI needs machine-readable results. Missing JSON support can produce a `403 Forbidden` response, as described in the [Open WebUI SearXNG guide](https://docs.openwebui.com/features/chat-conversations/web-search/providers/searxng/).

```bash
cd ~/AI/searxng
docker compose down
mkdir -p core-config
nano core-config/settings.yml
```

If `settings.yml` already contains custom settings, retain them and merge the following keys. For a new setup, use:

```yaml
use_default_settings: true
general:
  debug: false
  instance_name: "SearXNG"
search:
  safe_search: 0
  formats:
    - html
    - json
server:
  secret_key: "CHANGE_THIS_SECRET_KEY"
  bind_address: "0.0.0.0"
  image_proxy: true
```

Generate a value locally and replace `CHANGE_THIS_SECRET_KEY` before starting the service:

```bash
openssl rand -hex 32
```

Keep the resulting secret in your local settings file. Section 3 explains how to exclude it from Git. Here `bind_address` applies inside the container; the Compose host port remains bound to `127.0.0.1`.

The folder should now contain:

```text
~/AI/searxng/
├── docker-compose.yml
├── .env
├── .env.example
└── core-config/
    └── settings.yml
```

<a href="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p2_04.png"><img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p2_04.png" alt="SearXNG configuration folder" width="300"></a>

Restart and check:

```bash
docker compose up -d
docker compose ps
docker compose logs --tail 50 core
curl -fsS "http://localhost:8080/search?q=Apple&format=json"
```

The response should be JSON with a `query` field and a `results` array. Resolve configuration errors here before connecting Open WebUI.

### 2.5 Test from the Open WebUI container

If needed, start the existing container, then test the exact route Open WebUI will use:

```bash
docker start open-webui
docker exec open-webui curl -fsS \
  "http://host.docker.internal:8080/search?q=Apple&format=json"
```

The source setup returned JSON successfully through this address. If the host test succeeds but the container test fails, check Docker Desktop's host networking and service reachability before changing the WebUI settings.

### 2.6 Configure Web Search in Open WebUI

Open **Admin Panel → Settings → Web Search**, enable search, and choose **SearXNG**. Use the following query URL; keep `<query>` literally as the placeholder:

```text
http://host.docker.internal:8080/search?q=<query>
```

The settings used in the source notes were:

| Setting | Value |
| --- | --- |
| Web Search | On |
| Web Search Confirmation | Off |
| Web Search Engine | SearXNG |
| SearXNG search language | `all` |
| Search Result Count | `5` |
| Concurrent Requests | `2` |
| Fetch URL Content Length Limit | No limit |
| Domain Filter List | Empty |
| Bypass Embedding and Retrieval | Off |
| Bypass Web Loader | Off |
| Trust Proxy Environment | On |
| Web Loader Engine | Default |
| Timeout | Default / blank |
| Verify SSL Certificate | On |
| Loader Concurrent Requests | `10` |
| YouTube Language | `en` |
| YouTube Proxy URL | Empty |

Save the settings. The screenshots capture the original interface; use the values above where an earlier screenshot differs.

<a href="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p2_05.png"><img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p2_05.png" alt="Open WebUI web search settings" width="850"></a>

<a href="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p2_06.png"><img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p2_06.png" alt="Open WebUI web loader settings" width="850"></a>

### 2.7 Enable search for the model and chat

In **Admin Panel → Settings → Models**, edit `llama3.2`:

- Enable **Web Search** under capabilities or default features, or enable it in the chat.
- In the source setup, **Function Calling** was set to **Native**.
- The source used a context length (`num_ctx`) of `8192` as a starting point. Increasing it uses more memory; `16384` was an optional next step.

Save and start a new chat. A small context window or weak tool calling can lead to raw tool-call JSON or failure to search. Check the model settings and available memory if that occurs; model behavior varies.

### 2.8 Verify the complete workflow

Ask, for example:

> Search the web for recent Ollama release news. Use web search first, summarize the results, and include the source URLs.

Confirm that the interface shows a search/tool action and clickable sources. Open the cited pages to check that they support the answer. The screenshot below is a historical example of the interface, not a verification of the generated claims.

<a href="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p2_07.png"><img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p2_07.png" alt="Example answer showing web search sources" width="750"></a>

```text
Question → Open WebUI → SearXNG → Internet search
                 ↓        ↓
          Retrieved page content
                 ↓
          Ollama → Answer in Open WebUI
```

### 2.9 Troubleshooting

| Symptom | Check |
| --- | --- |
| `invalid IP address: localhost` | Set `SEARXNG_HOST=127.0.0.1` in `.env`. |
| JSON search returns `403 Forbidden` | Enable `json` under `search.formats`, then restart SearXNG. |
| Browser search works, container search fails | Test `host.docker.internal:8080` from `open-webui`. |
| Search returns results but page fetching fails | Check web loader settings, timeouts, and access to the target pages. |
| Model answers without searching | Enable Web Search in the model/chat and check tool-calling settings. |
| Model outputs raw tool JSON | Check context length and model tool support; try a suitable alternative model. |

---

## 3. Organize Docker

### 3.1 Goal

Move the working SearXNG setup from `~/AI/searxng` into a Git-managed Docker folder, and replace the standalone Open WebUI container command with Docker Compose. Ollama continues to run directly on the Mac.

The original notes used the private repository `~/Development/git/alphaworkspvt`. Substitute your own repository path throughout if it differs. The local migration instructions below do not require publishing that private repository.

```text
~/Development/git/alphaworkspvt/docker/
├── searxng/
│   ├── docker-compose.yml
│   ├── .env                 # local, ignored
│   ├── .env.example
│   └── core-config/
│       ├── settings.yml     # local, ignored
│       └── settings.yml.example
└── open-webui/
    ├── compose.yaml
    ├── .env                 # local, ignored
    └── .env.example
```

Copy first and retain the original folder until the new setup works. During this migration, do not use `docker compose down -v` or volume-pruning commands: the existing named volumes contain data that should be preserved.

### 3.2 Copy the SearXNG configuration

Preview the copy:

```bash
mkdir -p ~/Development/git/alphaworkspvt/docker/open-webui
mkdir -p ~/Development/git/alphaworkspvt/docker/searxng
rsync -av --dry-run ~/AI/searxng/ ~/Development/git/alphaworkspvt/docker/searxng/
```

Review the preview, then copy:

```bash
rsync -av ~/AI/searxng/ ~/Development/git/alphaworkspvt/docker/searxng/
```

The trailing slash on the source copies its contents into the destination.

### 3.3 Keep secrets and runtime data out of Git

Add these patterns to the repository's `.gitignore`:

```gitignore
# Local secrets and runtime configuration
docker/**/.env
docker/**/core-config/settings.yml

# Local data and backups
docker/**/data/
docker/**/backups/
.DS_Store
```

Keep `.env.example` files in Git. Create `docker/searxng/core-config/settings.yml.example` from the working configuration, replacing the real `server.secret_key` with `CHANGE_THIS_SECRET_KEY`. Review other values for credentials before staging it. Ignore rules do not remove files that were already tracked.

### 3.4 Configure Open WebUI for Compose

Create `docker/open-webui/.env.example`:

```dotenv
OLLAMA_BASE_URL=http://host.docker.internal:11434
USER_PERMISSIONS_CHAT_MULTIPLE_MODELS=true
```

Create the local copy:

```bash
cd ~/Development/git/alphaworkspvt/docker/open-webui
cp .env.example .env
```

Create `compose.yaml` in the same directory:

```yaml
services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    restart: unless-stopped
    ports:
      - "3000:8080"
    extra_hosts:
      - "host.docker.internal:host-gateway"
    environment:
      OLLAMA_BASE_URL: ${OLLAMA_BASE_URL}
      USER_PERMISSIONS_CHAT_MULTIPLE_MODELS: ${USER_PERMISSIONS_CHAT_MULTIPLE_MODELS}
    volumes:
      - open-webui:/app/backend/data
volumes:
  open-webui:
    external: true
```

Use the same host-port choice as section 1; for local-only browser access, change the mapping to `127.0.0.1:3000:8080`.

`external: true` reuses the existing `open-webui` volume instead of creating a new project-prefixed volume. Verify it exists and is the volume mounted by your current container before removing that container:

```bash
docker volume inspect open-webui
docker inspect open-webui --format '{{json .Mounts}}'
docker compose config
```

If your container uses a different volume or a bind mount, adapt the Compose configuration to that existing storage before continuing. This step is what preserves the chat history and settings.

### 3.5 Switch SearXNG to the new directory

Validate the copied configuration:

```bash
cd ~/Development/git/alphaworkspvt/docker/searxng
docker compose config
```

Check that the configuration bind mount points into the new directory. Keep the existing project name `searxng` and the existing volume names `searxng_core-data` and `searxng_valkey-data`. The upstream file used in section 2 declares `name: searxng`.

Stop from the old folder and start from the new one:

```bash
cd ~/AI/searxng
docker compose down
cd ~/Development/git/alphaworkspvt/docker/searxng
docker compose up -d
docker compose ps
```

### 3.6 Migrate Open WebUI to Compose

After validating the storage and Compose configuration in [section 3.4](#34-configure-open-webui-for-compose):

```bash
docker stop open-webui
docker rm open-webui
cd ~/Development/git/alphaworkspvt/docker/open-webui
docker compose up -d
```

The container is replaced; its named data volume is retained. Wait for startup to finish:

```bash
docker compose ps
docker compose logs --tail 50 open-webui
```

### 3.7 Verify the migrated stack

```bash
docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Ports}}"
curl -fsS http://localhost:11434/api/tags
curl -fsS "http://localhost:8080/search?q=Apple&format=json"
docker exec open-webui curl -fsS \
  "http://host.docker.internal:8080/search?q=Apple&format=json"
```

Open [Open WebUI](http://localhost:3000). Confirm that your existing chats and settings remain, a local model answers, and Internet search still works.

Check which directories Compose is using:

```bash
docker inspect searxng-core --format '{{ index .Config.Labels "com.docker.compose.project.working_dir" }}'
docker inspect open-webui --format '{{ index .Config.Labels "com.docker.compose.project.working_dir" }}'
```

Expected paths for the original setup:

```text
/Users/rajiv/Development/git/alphaworkspvt/docker/searxng
/Users/rajiv/Development/git/alphaworkspvt/docker/open-webui
```

### 3.8 Review the files for version control

```bash
cd ~/Development/git/alphaworkspvt
git status --short
git check-ignore docker/searxng/.env docker/searxng/core-config/settings.yml docker/open-webui/.env
```

Stage only the intended configuration and examples after checking for secrets:

```bash
git add .gitignore \
  docker/searxng/docker-compose.yml \
  docker/searxng/.env.example \
  docker/searxng/core-config/settings.yml.example \
  docker/open-webui/compose.yaml \
  docker/open-webui/.env.example
git diff --cached
```

Commit when the staged changes contain only the intended files. Configuration examples belong in Git; model files, real secrets, and Docker volumes remain local.

### 3.9 Archive the old configuration

Only after verification, move the old SearXNG folder aside. Confirm the destination does not already exist:

```bash
mv ~/AI/searxng ~/AI/searxng-pre-git-migration
```

This archives just the migrated service rather than moving other contents of `~/AI`. Keep it until you are satisfied the migration is complete.

If the new SearXNG setup fails, stop it from the new directory, restore the old folder name if it was archived, and run `docker compose up -d` from `~/AI/searxng`.

### 3.10 Everyday commands

Run these from the relevant service directory:

```bash
docker compose up -d
docker compose ps
docker compose logs --tail 50
docker compose stop
```

These manage Docker services. Use the Ollama startup method from section 1 separately.

### 3.11 Sample scripts: start, stop, and update SearXNG

The Docker scripts below and in section 3.12 assume you have completed this section's migration. Place the scripts next to the `docker` folder in your own repository:

```text
your-repo/
├── scripts/
│   ├── searxng_start.sh
│   ├── searxng_stop.sh
│   ├── searxng_update.sh
│   ├── webui_start.sh
│   ├── webui_stop.sh
│   └── webui_update.sh
└── docker/
    ├── searxng/
    │   ├── docker-compose.yml
    │   ├── .env
    │   └── core-config/settings.yml
    └── open-webui/
        ├── compose.yaml
        └── .env
```

Each script resolves its Compose directory relative to its own location, so no personal repository path needs to be embedded in the code. Keep the real `.env` and SearXNG secret in the ignored local configuration files described in section 3.3.

Start Docker Desktop first. From your `scripts` directory, use the appropriate command when needed:

```bash
bash searxng_start.sh
bash searxng_stop.sh
bash searxng_update.sh
```

The stop script stops both SearXNG and Valkey without removing their volumes. The update script validates the configuration, pulls the configured image tags, and brings the services up again. It can start a previously stopped service. It does not remove volumes, although upgraded services can write to their stored data.

#### 3.11.1 `searxng_start.sh`

Start SearXNG and Valkey using the repository Compose configuration.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
COMPOSE_DIR="$(cd "$SCRIPT_DIR/../docker/searxng" && pwd)"
COMPOSE_FILE="$COMPOSE_DIR/docker-compose.yml"

echo "SCRIPT_DIR: $SCRIPT_DIR"
echo "COMPOSE_DIR: $COMPOSE_DIR"
echo "Continuing in 5 seconds..."
sleep 5

if ! docker info >/dev/null 2>&1; then
    echo "Docker is not running. Launch Docker Desktop, then run this script again."
    exit 1
fi

docker compose --project-directory "$COMPOSE_DIR" -f "$COMPOSE_FILE" up -d
echo "SearXNG is available at http://localhost:8080"
```

#### 3.11.2 `searxng_stop.sh`

Stop the SearXNG Compose services while retaining their containers and stored data.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
COMPOSE_DIR="$(cd "$SCRIPT_DIR/../docker/searxng" && pwd)"
COMPOSE_FILE="$COMPOSE_DIR/docker-compose.yml"

echo "SCRIPT_DIR: $SCRIPT_DIR"
echo "COMPOSE_DIR: $COMPOSE_DIR"
echo "Continuing in 5 seconds..."
sleep 5

if ! docker info >/dev/null 2>&1; then
    echo "Docker is not running. Launch Docker Desktop, then run this script again."
    exit 1
fi

docker compose --project-directory "$COMPOSE_DIR" -f "$COMPOSE_FILE" stop
echo "SearXNG and Valkey have been stopped."
```

#### 3.11.3 `searxng_update.sh`

Pull the configured SearXNG and Valkey images, apply them, and display the service status.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
COMPOSE_DIR="$(cd "$SCRIPT_DIR/../docker/searxng" && pwd)"
COMPOSE_FILE="$COMPOSE_DIR/docker-compose.yml"

echo "SCRIPT_DIR: $SCRIPT_DIR"
echo "COMPOSE_DIR: $COMPOSE_DIR"
echo "Continuing in 5 seconds..."
sleep 5

if ! docker info >/dev/null 2>&1; then
    echo "Docker is not running. Launch Docker Desktop, then run this script again."
    exit 1
fi

echo "Checking the SearXNG Compose configuration..."
docker compose --project-directory "$COMPOSE_DIR" -f "$COMPOSE_FILE" config -q

echo "Downloading the configured SearXNG and Valkey images..."
docker compose --project-directory "$COMPOSE_DIR" -f "$COMPOSE_FILE" pull

echo "Applying the update..."
docker compose --project-directory "$COMPOSE_DIR" -f "$COMPOSE_FILE" up -d

echo
echo "SearXNG status:"
docker compose --project-directory "$COMPOSE_DIR" -f "$COMPOSE_FILE" ps
echo
echo "Update complete. Persistent SearXNG and Valkey volumes were not changed."
```

### 3.12 Sample scripts: start, stop, and update Open WebUI

Use the same `scripts`/`docker` layout shown in section 3.11. These examples read `docker/open-webui/compose.yaml` and its local configuration. Keep the external `open-webui` data volume configured as described in section 3.4.

With Docker Desktop running, use the appropriate command from your `scripts` directory:

```bash
bash webui_start.sh
bash webui_stop.sh
bash webui_update.sh
```

These scripts manage Open WebUI only. Start Ollama separately for local model responses, and start SearXNG when Internet search is needed. Updating pulls the configured image tag and recreates the service as needed; it can start a stopped service. The volume is retained, though the application may migrate its contents during an upgrade.

#### 3.12.1 `webui_start.sh`

Start Open WebUI with the Compose configuration created during migration.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
COMPOSE_DIR="$(cd "$SCRIPT_DIR/../docker/open-webui" && pwd)"

echo "SCRIPT_DIR: $SCRIPT_DIR"
echo "COMPOSE_DIR: $COMPOSE_DIR"
echo "Continuing in 5 seconds..."
sleep 5

if ! docker info >/dev/null 2>&1; then
    echo "Docker is not running. Launch Docker Desktop, then run this script again."
    exit 1
fi

docker compose --project-directory "$COMPOSE_DIR" -f "$COMPOSE_DIR/compose.yaml" up -d
echo "Open WebUI is available at http://localhost:3000"
```

#### 3.12.2 `webui_stop.sh`

Stop Open WebUI without deleting its data volume.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
COMPOSE_DIR="$(cd "$SCRIPT_DIR/../docker/open-webui" && pwd)"

echo "SCRIPT_DIR: $SCRIPT_DIR"
echo "COMPOSE_DIR: $COMPOSE_DIR"
echo "Continuing in 5 seconds..."
sleep 5

docker compose --project-directory "$COMPOSE_DIR" -f "$COMPOSE_DIR/compose.yaml" stop
echo "Open WebUI has been stopped."
```

#### 3.12.3 `webui_update.sh`

Validate the Compose configuration, pull the configured image, apply the update, and show status.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
COMPOSE_DIR="$(cd "$SCRIPT_DIR/../docker/open-webui" && pwd)"

echo "SCRIPT_DIR: $SCRIPT_DIR"
echo "COMPOSE_DIR: $COMPOSE_DIR"
echo "Continuing in 5 seconds..."
sleep 5

if ! docker info >/dev/null 2>&1; then
    echo "Docker is not running. Launch Docker Desktop, then run this script again."
    exit 1
fi

echo "Checking the Open WebUI Compose configuration..."
docker compose --project-directory "$COMPOSE_DIR" -f "$COMPOSE_DIR/compose.yaml" config -q

echo "Downloading the configured Open WebUI image..."
docker compose --project-directory "$COMPOSE_DIR" -f "$COMPOSE_DIR/compose.yaml" pull

echo "Applying the update..."
docker compose --project-directory "$COMPOSE_DIR" -f "$COMPOSE_DIR/compose.yaml" up -d

echo
echo "Open WebUI status:"
docker compose --project-directory "$COMPOSE_DIR" -f "$COMPOSE_DIR/compose.yaml" ps
echo
echo "Update complete. Your Open WebUI data volume was not changed."
```

---

## 4. Use Multiple Models

### 4.1 Goal and prerequisites

Use the same question with multiple local models in Open WebUI and compare their responses. Complete sections 1–3 first so the Compose configuration, Ollama connection, and Internet search are already working.

Selecting models for comparison sends the prompt to the selected models. It does not combine their weights or guarantee that every installed model will fit in memory at once.

### 4.2 Add another model

Ensure Ollama is running. If you chose the Homebrew service in section 1:

```bash
brew services start ollama
```

Download and try the model used in the source notes:

```bash
ollama run deepseek-r1:14b
```

The original download was approximately 9.0 GB. Use `/bye` to leave the terminal chat, then confirm the model appears:

```bash
ollama list
```

For the iTerm2-based startup alternative, use the `ollama_start.sh` sample in [section 1.10](#110-sample-scripts-start-stop-and-update-ollama-models). Choose either the service or the script-based approach described there.

### 4.3 Enable permission to use multiple models

Section 3 already added this setting to `docker/open-webui/.env`:

```dotenv
USER_PERMISSIONS_CHAT_MULTIPLE_MODELS=true
```

Ensure `compose.yaml` passes it to the container under the existing `environment` mapping:

```yaml
environment:
  OLLAMA_BASE_URL: ${OLLAMA_BASE_URL}
  USER_PERMISSIONS_CHAT_MULTIPLE_MODELS: ${USER_PERMISSIONS_CHAT_MULTIPLE_MODELS}
```

Do not create a second `environment` section. Apply any changes from the Open WebUI directory:

```bash
cd ~/Development/git/alphaworkspvt/docker/open-webui
docker compose config
docker compose up -d
```

Verify the specific setting:

```bash
docker exec open-webui printenv USER_PERMISSIONS_CHAT_MULTIPLE_MODELS
```

Expected output: `true`.

Also check the administrator user/group permissions for **Chat → Multiple Models**. Saved permissions may need to be adjusted in the interface; an environment setting alone may not change an existing user's effective permission. See [Open WebUI's multi-model documentation](https://docs.openwebui.com/features/chat-conversations/chat-features/multi-model-chats/).

### 4.4 Select models for comparison

Open [Open WebUI](http://localhost:3000) and start a new chat:

1. Open the model selector at the top of the chat.
2. Enable the comparison/multiple-model toggle shown in the screenshot.
3. Choose another model, for example `llama3.2:latest` alongside `deepseek-r1:14b`.
4. Confirm checkmarks appear beside the selected models.
5. Send one prompt and compare the responses.

<a href="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p4_01.png"><img src="https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p4_01.png" alt="Open WebUI model comparison toggle and selected models" width="354"></a>

In the original interface, the toggle did not provide an obvious visual change until another model was selected. If checkmarks do not appear, reopen the selector, confirm the toggle and permissions, then try selecting the second model again. The exact control may differ by Open WebUI release.

### 4.5 Compare answers, including Internet search

Start with a simple prompt that does not require search, such as:

> Explain when to use a Python list versus a set, with one short example of each.

Then enable the Web Search feature configured in section 2 and try:

> Search for recent Ollama release notes. Summarize the main changes and provide the source URLs.

Check each model's response and tool activity separately. Internet search depends on the selected model's capabilities and chat settings; a comparison checkbox alone does not enable search.

### 4.6 Troubleshooting

| Symptom | Check |
| --- | --- |
| New model is missing | Confirm it appears in `ollama list`, then refresh the WebUI model selector and check the Ollama connection. |
| Only one model can be selected | Check the comparison toggle and administrator/user/group permissions. |
| Environment change has no effect | Confirm Compose passed the value, then check the saved permissions in the interface. |
| Responses are slow or a model fails to load | Select fewer or smaller models and inspect `ollama ps` for loaded models. |
| One model searches but another does not | Check Web Search and tool support for each model separately. |

### 4.7 Setup complete

The setup now has local models served by Ollama, a browser interface, SearXNG Internet search, Git-managed Docker configuration, and multi-model comparisons.

---

**Note:** If you find these instructions useful, please reference this wiki in your posts or documentation. Contact me if corrections are needed.
