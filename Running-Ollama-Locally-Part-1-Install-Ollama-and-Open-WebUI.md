> **Last content update:** 2026-09-02 (adapted from the August 2026 setup notes; see [page history](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-1-Install-Ollama-and-Open-WebUI/_history)).
>
> **Mac platform:** This series documents an Apple Silicon (`arm64`) Mac. Screenshots and version output reflect the original setup.

# Running Ollama Locally - Part 1: Install Ollama and Open WebUI

[1. Install Ollama and Open WebUI](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-1-Install-Ollama-and-Open-WebUI) | [2. Enable Internet Search](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-2-Enable-Internet-Search) | [3. Organize Docker](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-3-Organize-Docker) | [4. Use Multiple Models](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-4-Use-Multiple-Models)

## What this series builds

Ollama runs models directly on the Mac. Open WebUI provides a browser interface in Docker. Part 2 adds SearXNG for Internet search, Part 3 moves the Docker configuration into a Git-managed folder, and Part 4 enables model comparisons.

| Component | Purpose | Local address |
| --- | --- | --- |
| Ollama | Run downloaded models on the Mac | `http://localhost:11434` |
| Open WebUI | Chat with the models in a browser | `http://localhost:3000` |
| SearXNG, added in Part 2 | Retrieve Internet search results | `http://localhost:8080` |

## Prerequisites

Use Terminal or iTerm on an Apple Silicon Mac with [Homebrew installed](https://github.com/rajivkanaujia/alphaworks/wiki/Installing-Homebrew). Allow disk space for model downloads. Larger models require more memory; download sizes below are examples from the original notes, not memory requirements.

## 1. Install and start Ollama

```bash
brew install ollama
brew services start ollama
ollama --version
```

Alternatively, run `ollama serve` in a dedicated terminal if you prefer a foreground server. Choose one method; do not start a second server while the service is running. Ollama may create a key pair under `~/.ollama/` on its first start.

Check the server:

```bash
curl -fsS http://localhost:11434
```

Expected response: `Ollama is running`.

## 2. Download and try a model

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

## 3. Install and initialize Docker Desktop

```bash
brew install --cask docker-desktop
open -a Docker
```

Complete Docker Desktop's first-run setup. The original installation used the recommended settings. Wait until the Docker engine is running.

![Docker Desktop initial setup](https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p1_01.png)

Verify Docker:

```bash
docker --version
docker compose version
docker run --rm hello-world
```

Look for `Hello from Docker!` in the output.

## 4. Start Open WebUI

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

![Docker Desktop showing Open WebUI](https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p1_02.png)

Open [Open WebUI](http://localhost:3000), complete the initial account setup, and choose an installed model such as `llama3.2` or `mistral`.

![Open WebUI with a local model selected](https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p1_03.png)

If the model list is empty, confirm that Ollama is running and test the connection from the container:

```bash
docker exec open-webui curl -fsS http://host.docker.internal:11434/api/tags
```

In the Open WebUI administrator settings, check the Ollama connection URL: `http://host.docker.internal:11434`. Inside the container, `localhost` refers to the container itself. See the [Ollama networking FAQ](https://docs.ollama.com/faq) if the host service cannot be reached.

## 5. Select a default model

Open **Admin Panel → Settings → Models**. Find the model and open its management/action menu. In the interface shown below, **Set as Selected Model** selects it. Menu labels may differ between releases.

![Open WebUI menu with Admin Panel](https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p1_06.png)

![Open WebUI model management](https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p1_07.png)

## Optional: use Ollama with Continue in VS Code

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

![Continue configuration in VS Code](https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p1_04.png)

![Continue model selector](https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p1_05.png)

## Checkpoint

Before Part 2, confirm that `ollama list` shows your models, Docker Desktop is running, and a model responds in Open WebUI at `http://localhost:3000`.

---

**Next:** [Part 2: Enable Internet Search](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-2-Enable-Internet-Search)

**Note:** If you find these instructions useful, please reference this wiki in your posts or documentation. Contact me if corrections are needed.
