# Hello World on an Apple Silicon Mac with Lovable, GitHub and Supabase

Build a shared message board, save a message, then reload the page to prove the database kept it. The browser calls Supabase directly. You can inspect the complete app in one file.

- **Local exercise** — run the app on your Mac without a cloud account. Tested on an Apple M5 Pro with macOS 27.3, Docker Engine 29.10.2, Supabase CLI 3.6.0 and Chrome 159. The test loaded the seed, inserted a message and read it back after reloading.
- **Team exercise** — use a Lovable project, a private GitHub repository and separate Supabase databases for preview, staging and a practice release. The hosted steps require your own accounts and have not been tested end to end here.

> **Use disposable data only.** Anyone with the project URL and publishable key can read and add messages. This includes the practice release. Keep the demo off public sites. A real application needs sign-in, access policies that check ownership, and abuse controls.

## 1. Check your Mac

Install [Docker Desktop for Apple Silicon](https://docs.docker.com/desktop/setup/install/mac-install/) and open it. Wait for the engine to start. Use a trusted network while running the local Docker services. With [Homebrew](https://brew.sh/) installed, run the install lines only for tools you lack.

```bash
brew install supabase/tap/supabase
brew install python
```

```bash
uname -m
git --version
python3 --version
supabase --version
docker info --format '{{.Architecture}}'
```

Expect `arm64` for macOS and `aarch64` or `arm64` for Docker. If Git prompts for Apple Command Line Tools, complete the installation before continuing. These commands use the [Supabase CLI](https://supabase.com/docs/guides/cli/getting-started) directly. No Node packages or Rosetta are needed for this standalone page.

## 2. Choose one starting point

**Local only.** In Terminal, create a fresh project. Stop if the folder already exists. To join a team later, copy the files listed in section 6 into a clean feature checkout.

```bash
mkdir hello-lovable && cd hello-lovable
git init -b main
git commit --allow-empty -m "Start local exercise"
git switch -c feature/messages
```

**Team project.** One maintainer creates a new Lovable project with a simple welcome page. Ask Lovable to leave the backend unconfigured. In [Lovable’s GitHub settings](https://docs.lovable.dev/integrations/github), connect the project to your GitHub organization. Initial sync creates a repository. Verify it is private, wait for the first commit, and invite the team. Replace the example clone URL with the actual URL. These examples use `main` for the default branch. Substitute `master` throughout if applicable.

```bash
git clone https://github.com/YOUR_ORG/hello-lovable.git hello-lovable
cd hello-lovable
git switch -c staging
git push -u origin staging
git switch -c feature/messages
```

One developer adds the shared schema and page below. Other team members should wait for that PR to land on staging, then branch from the updated staging branch with unique names. A feature branch is visible to people with repository access.

## 3. Create the database files

Run the remaining commands from the root of `hello-lovable`. Use a fresh demo with no existing Supabase configuration or `public/messages.html`. The file creation commands overwrite matching paths. Paste each complete block, including the final delimiter on its own line.

```bash
supabase init
```

This creates the project configuration. CLI 3.6.0 produced `supabase/config.jsonc` in the test. Some versions produce `config.toml`. Keep the generated file. The next block creates the migration and seed file itself. The digits in the filename give the migration its sort order. Only one teammate should create this migration.

```bash
mkdir -p supabase/migrations
cat > supabase/migrations/20260913000100_create_messages.sql <<'SQL'
create table public.messages (
  id uuid primary key default gen_random_uuid(),
  body text not null check (char_length(btrim(body)) between 1 and 280),
  created_at timestamptz not null default now()
);
alter table public.messages enable row level security;
revoke all on public.messages from public, anon, authenticated;
grant select, insert on public.messages to anon, authenticated;
create policy demo_read on public.messages for select
  to anon, authenticated using (true);
create policy demo_write on public.messages for insert
  to anon, authenticated with check (true);
SQL

cat > supabase/seed.sql <<'SQL'
insert into public.messages (body) values ('Hello from the seed file');
SQL
```

The migration creates the table and permits reads and inserts. The seed supplies a sample row for the first local start. Commit new migrations for future schema changes instead of editing a migration that has already run.

## 4. Start the local database and API

```bash
supabase start -x realtime,storage-api,imgproxy,mailpit,postgres-meta,studio,edge-runtime,logflare,vector,supavisor
```

This skips services the exercise does not use. Allow time for Docker image downloads. On the first start, look for the migration and seed filenames in the output. To display only the two browser settings, run the following in Terminal.

```bash
supabase status -o env | grep -E '^(API_URL|PUBLISHABLE_KEY)='
```

Copy the values without surrounding quotes. The local API normally uses `http://127.0.0.1:54321`. The key starts with `sb_publishable_`. Never paste a secret, service-role key, or database password into the page, Lovable or Git.

## 5. Build and test the page

The following page runs independently of Lovable’s generated app. It uses the browser’s built-in Fetch API. Enter the connection settings at runtime so each reviewer can select the correct database without changing source files.

```bash
mkdir -p public
cat > public/messages.html <<'HTML'
<!doctype html>
<html lang="en">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Hello World | Team messages</title>
<style>
  body { max-width: 36rem; margin: 8vh auto; padding: 1rem; font: 17px/1.5 system-ui; background: #f3f7fa; color: #16314a }
  input, button { font: inherit; padding: .55rem; border: 1px solid #789; border-radius: .4rem }
  input { display: block; width: 100%; box-sizing: border-box; margin-bottom: .7rem }
  button { background: #145f60; color: white; cursor: pointer }
  li { overflow-wrap: anywhere; padding: .4rem }
</style>
<h1>Hello World</h1>
<form id="connect">
  <label>Project URL<input id="url" type="url" required value="http://127.0.0.1:54321"></label>
  <label>Publishable key<input id="key" required autocomplete="off"></label>
  <button>Connect</button>
</form>
<p id="result" role="status"></p>
<form id="send" hidden>
  <label>Message<input id="message" maxlength="280" required></label>
  <button>Save message</button>
</form>
<ul id="list"></ul>
<script>
const el = id => document.getElementById(id)
let endpoint, headers
async function request(options = {}) {
  const response = await fetch(endpoint, { headers, ...options })
  if (!response.ok) throw Error(response.status + ' ' + await response.text())
  return response
}
async function refresh() {
  const rows = await (await request()).json()
  el('list').replaceChildren(...rows.map(row => {
    const li = document.createElement('li')
    li.textContent = row.body
    return li
  }))
  el('result').textContent = rows.length + ' recent messages · ' + new URL(endpoint).host
}
el('connect').onsubmit = async event => {
  event.preventDefault()
  el('send').hidden = true
  el('list').replaceChildren()
  el('result').textContent = 'Connecting…'
  try {
    const origin = new URL(el('url').value).origin
    const key = el('key').value.trim()
    if (!key.startsWith('sb_publishable_')) throw Error('Use a publishable key.')
    endpoint = origin + '/rest/v1/messages?select=body&order=created_at.desc&limit=50'
    headers = { apikey: key, 'Content-Type': 'application/json' }
    await refresh()
    el('send').hidden = false
  } catch (error) { el('result').textContent = error.message }
}
el('send').onsubmit = async event => {
  event.preventDefault()
  const body = el('message').value.trim()
  if (!body) return
  const button = el('send').querySelector('button')
  button.disabled = true
  try {
    const response = await fetch(endpoint.split('?')[0], {
      method: 'POST', headers, body: JSON.stringify({ body })
    })
    if (!response.ok) throw Error(response.status + ' ' + await response.text())
    el('message').value = ''
    await refresh()
  } catch (error) { el('result').textContent = error.message }
  finally { button.disabled = false }
}
</script>
</html>
HTML
```

Serve only the public directory. Leave this Terminal window running.

```bash
python3 -m http.server 8765 --bind 127.0.0.1 --directory public
```

1. Open [the local message board](http://127.0.0.1:8765/messages.html). Enter the local API URL and publishable key, then click **Connect**.
2. Confirm the host and look for **Hello from the seed file**.
3. Enter a unique message such as `Rajiv M5 test 01` and click **Save message**. It should appear first.
4. Reload, enter the same settings and connect again. The message should still appear. The page shows the latest 50 messages.
5. Press Control-C in Terminal to stop the web server. Leave Supabase running for further local tests or run `supabase stop` from this project to stop it while retaining its local data.

## 6. Commit exactly the files you tested

If you started locally and now want the team workflow, first stop the local services. Follow the team setup in section 2 from a different parent folder. Copy only the files below into the new feature checkout, preserving their paths. Leave `.git`, `.temp`, local environment files and credentials behind.

```bash
git status --short -uall
git add public/messages.html
git add supabase/migrations/20260913000100_create_messages.sql supabase/seed.sql
git add supabase/config.jsonc
git add supabase/.gitignore
git diff --cached --check
git diff --cached --stat
git diff --cached
```

Use the generated configuration filename if different. Skip the `.gitignore` line if absent. The generated Supabase README is optional. Use `git add supabase/README.md` if you want to include it. Confirm that the page, configuration, migration and seed appear in the diff. Press `q` to exit the pager if needed.

```bash
git commit -m "Add a message board with a Supabase migration and sample data"
```

**Local exercise complete.** The remaining steps use hosted services and may incur charges.

## 7. Connect the team environments

Use a disposable Supabase project on a plan that supports branching. Confirm the costs of preview and persistent databases before enabling them. Use a GitHub plan that supports protected branches in private repositories.

| Git branch | Supabase database | Test message |
| --- | --- | --- |
| `feature/messages` | Temporary preview | `preview-01` |
| `staging` | Persistent staging | `staging-01` |
| `main` | Disposable production project | `release-01` |

1. Create the empty practice production project. Under its GitHub integration, authorize the demo repository and use the repository root as the working directory. Select the actual default Git branch for production.
2. Enable **Automatic branching** and **Deploy to production** only for this demo. Check whether a Supabase branch already maps to Git branch `staging`. If so, ensure it is persistent and skip creation. Otherwise run the following from your team checkout, replacing the project reference with the one from the practice project settings.

```bash
supabase login
supabase link --project-ref YOUR_DEMO_PROJECT_REF
supabase --experimental branches create staging --persistent --git-branch staging
```

3. Check the branch dashboard. Confirm exactly one persistent staging database maps to Git branch `staging`, with a different project URL from production. Stop if the mapping is missing. See [Supabase branch configuration](https://supabase.com/docs/guides/deployment/branching/configuration).
4. Require PRs and one reviewer on `staging` and `main`. Block force pushes and deletion. Require the actual Supabase check after observing that it runs for the target branch. Keep Lovable edits off protected branches.

## 8. Review a feature with Lovable and GitHub

```bash
git push -u origin feature/messages
```

In Lovable, use the GitHub branch picker to select `feature/messages`. Confirm the active branch before editing. Coordinate with teammates because the project syncs to the selected branch. Wait for sync, then try this prompt if you want to customize the page.

> Add a link to /messages.html on the welcome page. Keep public/messages.html unchanged. Do not add a backend, modify the SQL, or embed credentials.

If Lovable made a commit, check it on GitHub and pull it into your checkout with `git pull --ff-only origin feature/messages`. The Python server serves the standalone page only. Use the Lovable preview to test the generated welcome page separately. If the preview does not serve the static page, use the local URL in section 5 for the database tests.

Open a PR from `feature/messages` into `staging`. In [Supabase’s GitHub integration](https://supabase.com/docs/guides/deployment/branching/github-integration), find the matching preview and inspect the migration logs. Wait for success. In that database’s SQL editor run

```sql
select to_regclass('public.messages');
```

Expect `messages` or `public.messages`. A null result means the table is absent. Verify the branch and migration log before continuing.

Restart the Python server from section 5. Reload the page, replace the local URL with the preview project URL and use **that preview’s** publishable key. Click **Connect**, check the displayed host, save `preview-01` and reconnect. Confirm it persists. A hosted database can start with no seed rows.

## 9. Promote the same code and verify isolation

1. After review, merge the feature PR into `staging`. Wait for the persistent staging deployment. Verify the table with the SQL query above.
2. In a fresh tab, connect the page to the staging URL and staging publishable key. Confirm `preview-01` is absent. Save `staging-01` and reconnect. If a message crosses environments, stop and check the project URLs.
3. Open a release PR from `staging` to `main`. Check the migration and permissions before approving. The practice production table may still be absent at this point.
4. Merge after approval. Wait for the production integration to apply the migration. Confirm the table exists and connect the page with the practice production settings. Neither test message should appear. Save `release-01` and reconnect.
5. GitHub merges and database migrations do not publish a website. This exercise tests the hosted databases using the local page. If you publish a frontend separately, verify its URL and access controls before inviting users.

Close obsolete PRs and verify temporary databases have been removed. Persistent staging can continue billing. When the exercise ends, review the demo resources with the owner and retire anything no longer needed.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Docker daemon unavailable | Open Docker Desktop and wait for `docker info` to succeed. |
| Port already allocated | Check for another local Supabase project. Stop it from its own directory only if safe. For a web server conflict, use port 8766 in both the command and URL. |
| No seed message | Check the migration and seed filenames. A previous local start may have initialized the database before the files existed. Use a fresh disposable project to repeat the first-start test. |
| Failed to fetch or 401 | Confirm the service is running and the URL and publishable key belong to the same project. Use the project URL without `/rest/v1`. |
| Missing table or permission error | Verify the migration ran on the selected branch and inspect its grants and row-level policies. Never bypass this with a service-role key in the browser. |
| PR has no preview | Check GitHub integration permissions, automatic branching, the working directory and the changed files in the PR. |
