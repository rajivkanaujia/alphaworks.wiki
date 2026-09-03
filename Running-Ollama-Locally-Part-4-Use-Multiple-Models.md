> **Last content update:** 2026-09-02 (adapted from the August 2026 setup notes; see [page history](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-4-Use-Multiple-Models/_history)).
>
> **Mac platform:** This series documents an Apple Silicon (`arm64`) Mac. Screenshots and version output reflect the original setup.

# Running Ollama Locally - Part 4: Use Multiple Models

[1. Install Ollama and Open WebUI](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-1-Install-Ollama-and-Open-WebUI) | [2. Enable Internet Search](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-2-Enable-Internet-Search) | [3. Organize Docker](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-3-Organize-Docker) | [4. Use Multiple Models](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-4-Use-Multiple-Models)

## Goal and prerequisites

Use the same question with multiple local models in Open WebUI and compare their responses. Complete Parts 1–3 first so the Compose configuration, Ollama connection, and Internet search are already working.

Selecting models for comparison sends the prompt to the selected models. It does not combine their weights or guarantee that every installed model will fit in memory at once.

## 1. Add another model

Ensure Ollama is running. If you chose the Homebrew service in Part 1:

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

The source used a private `ollama_start.sh` helper. The standard service command above removes that dependency for readers of this wiki.

## 2. Enable permission to use multiple models

Part 3 already added this setting to `docker/open-webui/.env`:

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

## 3. Select models for comparison

Open [Open WebUI](http://localhost:3000) and start a new chat:

1. Open the model selector at the top of the chat.
2. Enable the comparison/multiple-model toggle shown in the screenshot.
3. Choose another model, for example `llama3.2:latest` alongside `deepseek-r1:14b`.
4. Confirm checkmarks appear beside the selected models.
5. Send one prompt and compare the responses.

![Open WebUI model comparison toggle and selected models](https://raw.githubusercontent.com/rajivkanaujia/alphaworks/master/images/ollama_p4_01.png)

In the original interface, the toggle did not provide an obvious visual change until another model was selected. If checkmarks do not appear, reopen the selector, confirm the toggle and permissions, then try selecting the second model again. The exact control may differ by Open WebUI release.

## 4. Compare answers, including Internet search

Start with a simple prompt that does not require search, such as:

> Explain when to use a Python list versus a set, with one short example of each.

Then enable the Web Search feature configured in Part 2 and try:

> Search for recent Ollama release notes. Summarize the main changes and provide the source URLs.

Check each model's response and tool activity separately. Internet search depends on the selected model's capabilities and chat settings; a comparison checkbox alone does not enable search.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| New model is missing | Confirm it appears in `ollama list`, then refresh the WebUI model selector and check the Ollama connection. |
| Only one model can be selected | Check the comparison toggle and administrator/user/group permissions. |
| Environment change has no effect | Confirm Compose passed the value, then check the saved permissions in the interface. |
| Responses are slow or a model fails to load | Select fewer or smaller models and inspect `ollama ps` for loaded models. |
| One model searches but another does not | Check Web Search and tool support for each model separately. |

## Series complete

The setup now has local models served by Ollama, a browser interface, SearXNG Internet search, Git-managed Docker configuration, and multi-model comparisons.

---

**Previous:** [Part 3: Organize Docker](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-3-Organize-Docker)

**Note:** If you find these instructions useful, please reference this wiki in your posts or documentation. Contact me if corrections are needed.
