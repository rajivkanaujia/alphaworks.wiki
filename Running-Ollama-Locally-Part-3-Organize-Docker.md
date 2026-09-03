> **Last content update:** 2026-09-02 (adapted from the August 2026 setup notes; see [page history](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-3-Organize-Docker/_history)).
>
> **Mac platform:** This series documents an Apple Silicon (`arm64`) Mac. Screenshots and version output reflect the original setup.

# Running Ollama Locally - Part 3: Organize Docker

[1. Install Ollama and Open WebUI](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-1-Install-Ollama-and-Open-WebUI) | [2. Enable Internet Search](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-2-Enable-Internet-Search) | [3. Organize Docker](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-3-Organize-Docker) | [4. Use Multiple Models](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-4-Use-Multiple-Models)

## Goal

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

## 1. Copy the SearXNG configuration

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

## 2. Keep secrets and runtime data out of Git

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

## 3. Configure Open WebUI for Compose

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

Use the same host-port choice as Part 1; for local-only browser access, change the mapping to `127.0.0.1:3000:8080`.

`external: true` reuses the existing `open-webui` volume instead of creating a new project-prefixed volume. Verify it exists and is the volume mounted by your current container before removing that container:

```bash
docker volume inspect open-webui
docker inspect open-webui --format '{{json .Mounts}}'
docker compose config
```

If your container uses a different volume or a bind mount, adapt the Compose configuration to that existing storage before continuing. This step is what preserves the chat history and settings.

## 4. Switch SearXNG to the new directory

Validate the copied configuration:

```bash
cd ~/Development/git/alphaworkspvt/docker/searxng
docker compose config
```

Check that the configuration bind mount points into the new directory. Keep the existing project name `searxng` and the existing volume names `searxng_core-data` and `searxng_valkey-data`. The upstream file used in Part 2 declares `name: searxng`.

Stop from the old folder and start from the new one:

```bash
cd ~/AI/searxng
docker compose down
cd ~/Development/git/alphaworkspvt/docker/searxng
docker compose up -d
docker compose ps
```

## 5. Migrate Open WebUI to Compose

After validating the storage and Compose configuration in step 3:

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

## 6. Verify the migrated stack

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

## 7. Review the files for version control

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

## 8. Archive the old configuration

Only after verification, move the old SearXNG folder aside. Confirm the destination does not already exist:

```bash
mv ~/AI/searxng ~/AI/searxng-pre-git-migration
```

This archives just the migrated service rather than moving other contents of `~/AI`. Keep it until you are satisfied the migration is complete.

If the new SearXNG setup fails, stop it from the new directory, restore the old folder name if it was archived, and run `docker compose up -d` from `~/AI/searxng`.

## Everyday commands

Run these from the relevant service directory:

```bash
docker compose up -d
docker compose ps
docker compose logs --tail 50
docker compose stop
```

These manage Docker services. Use the Ollama startup method from Part 1 separately.

---

**Previous:** [Part 2: Enable Internet Search](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-2-Enable-Internet-Search)

**Next:** [Part 4: Use Multiple Models](https://github.com/rajivkanaujia/alphaworks/wiki/Running-Ollama-Locally-Part-4-Use-Multiple-Models)

**Note:** If you find these instructions useful, please reference this wiki in your posts or documentation. Contact me if corrections are needed.
