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
./ai_start.sh
```
</details>

<details>
<summary><code>ai_stop.sh</code> — stop all services</summary>

Stops ComfyUI, Open WebUI, SearXNG, and Ollama in reverse order.

```bash
./ai_stop.sh
```
</details>

<details>
<summary><code>ai_update.sh</code> — update all services</summary>

Stops the services, starts Ollama when needed for model updates, updates all services, then stops everything again.

```bash
./ai_update.sh
```
</details>

## Ollama ##

<details>
<summary><code>ollama_start.sh</code> — start Ollama</summary>

Starts the Ollama server and opens the default model in iTerm2. Supply a model name to override the default.

```bash
./ollama_start.sh
./ollama_start.sh llama3.2
```
</details>

<details>
<summary><code>ollama_stop.sh</code> — stop Ollama</summary>

Closes the Ollama iTerm2 panes and stops remaining Ollama processes.

```bash
./ollama_stop.sh
```
</details>

<details>
<summary><code>ollama_update.sh</code> — update installed models</summary>

Checks and pulls updates for installed Ollama models. Ollama must be running.

```bash
./ollama_update.sh
```
</details>

## SearXNG ##

<details>
<summary><code>searxng_start.sh</code> — start SearXNG</summary>

Starts Docker Desktop when needed, then starts SearXNG at `http://localhost:8080`.

```bash
./searxng_start.sh
```
</details>

<details>
<summary><code>searxng_stop.sh</code> — stop SearXNG</summary>

Stops the SearXNG Docker containers.

```bash
./searxng_stop.sh
```
</details>

<details>
<summary><code>searxng_update.sh</code> — update SearXNG</summary>

Pulls the configured Docker images and recreates the SearXNG containers.

```bash
./searxng_update.sh
```
</details>

## Open WebUI ##

<details>
<summary><code>webui_start.sh</code> — start Open WebUI</summary>

Starts Docker Desktop when needed, then starts Open WebUI at `http://localhost:3000`.

```bash
./webui_start.sh
```
</details>

<details>
<summary><code>webui_stop.sh</code> — stop Open WebUI</summary>

Stops the Open WebUI Docker container.

```bash
./webui_stop.sh
```
</details>

<details>
<summary><code>webui_update.sh</code> — update Open WebUI</summary>

Pulls the configured Docker image and recreates the Open WebUI container without removing its data volume.

```bash
./webui_update.sh
```
</details>

## ComfyUI ##

<details>
<summary><code>comfyui_start.sh</code> — start ComfyUI</summary>

Creates or verifies the external ComfyUI-Manager link, ensures `~/Downloads/ComfyUI-Renders` exists, and starts ComfyUI at `http://localhost:8188`.

```bash
./comfyui_start.sh
```
</details>

<details>
<summary><code>comfyui_stop.sh</code> — stop ComfyUI</summary>

Stops ComfyUI and offers to remove the ComfyUI-Manager symlink.

```bash
./comfyui_stop.sh
```
</details>

<details>
<summary><code>comfyui_update.sh</code> — update ComfyUI</summary>

Updates the ComfyUI and ComfyUI-Manager repositories, then refreshes their Python requirements in `py_env_312`.

```bash
./comfyui_update.sh
```
</details>

## General maintenance ##

<details>
<summary><code>brew_update.sh</code> — update Homebrew</summary>

Runs `brew doctor`, updates formula metadata, upgrades installed packages, and removes old downloads and caches.

```bash
./brew_update.sh
```
</details>

<details>
<summary><code>git_repo_status.sh</code> — audit local Git repositories</summary>

Checks each Git repository directly inside `~/Development/git`. It reports uncommitted changes, branch divergence, and differing file names. By default, clean branches that are only behind `origin` are fast-forwarded.

```bash
./git_repo_status.sh
./git_repo_status.sh --no-pull
```
</details>

## Shared support ##

<details>
<summary><code>script_logging.sh</code> — shared terminal logging</summary>

This support file is sourced by the maintenance and service scripts. It provides colored `[INFO]`, `[WARNING]`, and `[ERROR]` messages in an interactive terminal, while keeping redirected output plain.

It is not run directly.
</details>
