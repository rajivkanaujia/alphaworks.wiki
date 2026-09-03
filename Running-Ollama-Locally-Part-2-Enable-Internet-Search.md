> **Last content update:** 2026-09-02 (adapted from the August 2026 setup notes; see [page history](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-2-Enable-Internet-Search/_history)).
>
> **Mac platform:** This series documents an Apple Silicon (`arm64`) Mac. Screenshots and version output reflect the original setup.

# Running Ollama Locally - Part 2: Enable Internet Search

[1. Install Ollama and Open WebUI](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-1-Install-Ollama-and-Open-WebUI) | [2. Enable Internet Search](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-2-Enable-Internet-Search) | [3. Organize Docker](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-3-Organize-Docker) | [4. Use Multiple Models](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-4-Use-Multiple-Models)

## Goal and prerequisites

Add SearXNG to the working Ollama and Open WebUI installation from Part 1. The model remains local; search queries and page retrieval use the Internet. This SearXNG setup does not require an OpenAI or Google Search API key.

The source notes recorded `arm64`, macOS 26.5.2, Ollama 0.32.9, Docker 29.7.2, and Docker Compose v5.3.1. These are historical observations, not required versions.

```bash
uname -m
sw_vers
ollama --version
ollama list
docker --version
docker compose version
curl -fsS http://localhost:11434/api/tags
```

If Ollama is stopped, start it using the method chosen in Part 1. If you use `jq` to format JSON, install it with `brew install jq`.

## 1. Create the SearXNG folder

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

## 2. Start and test SearXNG

```bash
docker compose config
docker compose up -d
docker compose ps
```

Check that `searxng-core` and `searxng-valkey` are up. The original port mapping was `127.0.0.1:8080->8080/tcp`.

![SearXNG containers in Docker Desktop](https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p2_01.png)

Open [SearXNG](http://localhost:8080) and try a search.

![SearXNG search page](https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p2_02.png)

![Example SearXNG search results](https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p2_03.png)

## 3. Enable JSON search results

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

Keep the resulting secret in your local settings file. Part 3 explains how to exclude it from Git. Here `bind_address` applies inside the container; the Compose host port remains bound to `127.0.0.1`.

The folder should now contain:

```text
~/AI/searxng/
├── docker-compose.yml
├── .env
├── .env.example
└── core-config/
    └── settings.yml
```

![SearXNG configuration folder](https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p2_04.png)

Restart and check:

```bash
docker compose up -d
docker compose ps
docker compose logs --tail 50 core
curl -fsS "http://localhost:8080/search?q=Apple&format=json"
```

The response should be JSON with a `query` field and a `results` array. Resolve configuration errors here before connecting Open WebUI.

## 4. Test from the Open WebUI container

If needed, start the existing container, then test the exact route Open WebUI will use:

```bash
docker start open-webui
docker exec open-webui curl -fsS \
  "http://host.docker.internal:8080/search?q=Apple&format=json"
```

The source setup returned JSON successfully through this address. If the host test succeeds but the container test fails, check Docker Desktop's host networking and service reachability before changing the WebUI settings.

## 5. Configure Web Search in Open WebUI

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

![Open WebUI web search settings](https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p2_05.png)

![Open WebUI web loader settings](https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p2_06.png)

## 6. Enable search for the model and chat

In **Admin Panel → Settings → Models**, edit `llama3.2`:

- Enable **Web Search** under capabilities or default features, or enable it in the chat.
- In the source setup, **Function Calling** was set to **Native**.
- The source used a context length (`num_ctx`) of `8192` as a starting point. Increasing it uses more memory; `16384` was an optional next step.

Save and start a new chat. A small context window or weak tool calling can lead to raw tool-call JSON or failure to search. Check the model settings and available memory if that occurs; model behavior varies.

## 7. Verify the complete workflow

Ask, for example:

> Search the web for recent Ollama release news. Use web search first, summarize the results, and include the source URLs.

Confirm that the interface shows a search/tool action and clickable sources. Open the cited pages to check that they support the answer. The screenshot below is a historical example of the interface, not a verification of the generated claims.

![Example answer showing web search sources](https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p2_07.png)

```text
Question → Open WebUI → SearXNG → Internet search
                 ↓        ↓
          Retrieved page content
                 ↓
          Ollama → Answer in Open WebUI
```

## Troubleshooting

| Symptom | Check |
| --- | --- |
| `invalid IP address: localhost` | Set `SEARXNG_HOST=127.0.0.1` in `.env`. |
| JSON search returns `403 Forbidden` | Enable `json` under `search.formats`, then restart SearXNG. |
| Browser search works, container search fails | Test `host.docker.internal:8080` from `open-webui`. |
| Search returns results but page fetching fails | Check web loader settings, timeouts, and access to the target pages. |
| Model answers without searching | Enable Web Search in the model/chat and check tool-calling settings. |
| Model outputs raw tool JSON | Check context length and model tool support; try a suitable alternative model. |

---

**Previous:** [Part 1: Install Ollama and Open WebUI](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-1-Install-Ollama-and-Open-WebUI)

**Next:** [Part 3: Organize Docker](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-3-Organize-Docker)

**Note:** If you find these instructions useful, please reference this wiki in your posts or documentation. Contact me if corrections are needed.
