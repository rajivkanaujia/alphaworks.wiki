# Working tutorial: Lovable Hello World → private branch → staging → production

This exercise lets a four-person team build a tiny Hello World page, test it with an isolated Supabase backend, release it to staging, then promote it to `master` (production). Use no real customer data.

```text
feature/your-name-hello-world
  → PR to staging → temporary Supabase Preview database
  → merge to staging → persistent Supabase Staging database
  → release PR from staging to master → Production database
```

## What you need

- Lovable Pro workspace with the team invited as Editors.
- Supabase Pro organization: preview branching requires Pro.
- GitHub Team private repository: required reviews and protected branches.
- Git and Node.js 20+ on each developer machine.

Use one canonical Lovable project and one canonical GitHub repository. Lovable drafts are private UI workspaces; they are not Git branches. GitHub is the source of truth for approved code and migrations.

## One-time setup

### 1. GitHub

Create a private repository called `hello-lovable`, with `master` as the default branch. Create `staging` from it:

```bash
git clone git@github.com:YOUR_ORG/hello-lovable.git
cd hello-lovable
git switch -c staging
git push -u origin staging
```

Protect both `staging` and `master` in repository settings:

- Pull requests only; no direct pushes
- One approval required
- Dismiss stale approval on new commits
- Branch must be up to date before merge
- Require the Supabase Preview check
- Block force pushes and deletion

### 2. Supabase

1. Create a Pro project named `hello-lovable-production`.
2. In **Project Settings → Integrations → GitHub Integration**, authorize only this repository and set working directory to `.`.
3. Enable **Automatic branching**, make `master` the production Git branch, enable **Deploy to production**, and turn on the Supabase required check.
4. Create a persistent branch named `staging`:

```bash
npx supabase init
npx supabase login
npx supabase link --project-ref YOUR_PRODUCTION_PROJECT_REF
npx supabase --experimental branches create --persistent
```

When prompted, name it `staging`. In Supabase, associate this persistent backend with the Git `staging` branch. It has its own URL and publishable key, separate from production.

### 3. Lovable

Create a single Lovable project in the team workspace, connect it to the GitHub repository, and invite everyone as Editors. Set a workspace credit limit and per-person caps for the trial.

## Build Hello World on a private branch

### 1. Start your branch

```bash
git switch staging
git pull --ff-only origin staging
git switch -c feature/YOUR-NAME-hello-world
```

### 2. Add the backend as a migration

Create `supabase/migrations/20260913000100_create_messages.sql`:

```sql
create table if not exists public.messages (
  id uuid primary key default gen_random_uuid(),
  body text not null check (char_length(body) between 1 and 280),
  created_at timestamptz not null default now()
);

alter table public.messages enable row level security;

create policy "demo read messages"
on public.messages for select to anon, authenticated using (true);

create policy "demo create messages"
on public.messages for insert to anon, authenticated with check (true);
```

Create `supabase/seed.sql`:

```sql
insert into public.messages (body) values ('Hello from Supabase Preview');
```

Never make production schema changes manually in the dashboard. Committed migrations let Supabase reproduce the backend on every branch.

### 3. Build the page in a Lovable draft

Use this prompt:

> Create a Hello World page with heading “Hello from my private branch”, a Message input, a “Save message” button, and a list of saved messages. Include loading, empty, and error states. Use the existing Supabase client and `public.messages`. Do not create or modify database tables or policies; those are managed as Git migrations.

Review the generated code, move it to your local feature checkout, and commit it. Browser code may use only the Supabase URL and publishable/anon key—never a database password, service-role key, or secret key.

### 4. Push and open the private-branch PR

```bash
git add .
git commit -m "Add Hello World messages page"
git push -u origin feature/YOUR-NAME-hello-world
```

Open this pull request:

```text
feature/YOUR-NAME-hello-world → staging
```

## Test the isolated preview backend

With Automatic branching enabled, pushing the feature branch creates its matching temporary Supabase branch; opening the PR attaches the **Supabase Preview** status/check. Wait for that check to pass.

1. In Supabase, select the preview branch from the branch selector.
2. Under **Settings → API**, copy its unique preview URL and publishable key.
3. Run this in the preview branch SQL editor:

   ```sql
   select * from public.messages order by created_at;
   insert into public.messages (body) values ('Only in my private preview');
   ```

4. Switch the dashboard to production and run `select * from public.messages;`. The preview-only row must not be present.
5. Run the frontend locally using the preview URL/key or use a Vercel PR preview. Save a message and refresh; it must persist only in that preview backend. Do not commit `.env.local`.

For hands-off browser previews, connect Vercel to the GitHub repository and install Supabase’s Vercel integration. It supplies each PR deployment with the matching preview Supabase variables.

## Merge and test staging

First merge the newest staging code into the feature branch:

```bash
git fetch origin
git merge origin/staging
# Resolve conflicts, test again, then push.
git push
```

After approval and passing checks, merge the PR to `staging`.

Test staging:

1. Confirm the persistent Supabase `staging` branch applied the migration.
2. Configure the staging frontend with the persistent staging branch URL/key.
3. Save a test message, refresh, and verify it persists.
4. Confirm that message is absent from production.
5. Check Supabase logs for errors.

## Promote to production

Open the release PR:

```text
staging → master
```

Require final approval and passing checks. When it merges, Supabase deploys the migration to production. Run a smoke test in production: save `Hello from production smoke test`, refresh, confirm it remains, and inspect Supabase logs. Delete the test row if your final UI supports deletion.

Close obsolete PRs: their temporary preview backends are removed automatically. Keep the persistent staging backend for the next release.

## Expected environment mapping

| Environment | Git source | Backend | Tester |
|---|---|---|---|
| Private work | `feature/*` | Temporary Supabase Preview branch | Developer and reviewer |
| Staging | `staging` | Persistent Supabase staging branch | Team / QA |
| Production | `master` | Production Supabase project | Release owner |

## Guardrails and cost

- Preview branches cost money while running; close stale PRs.
- A persistent Micro staging backend is roughly $10/month on top of Supabase Pro.
- Seed only synthetic data. Never copy production records to preview/staging by default.
- Keep passwords and service/secret keys out of Lovable, browser code, Git, and PR logs.

## Official references

- Lovable GitHub: https://docs.lovable.dev/integrations/github
- Lovable drafts: https://docs.lovable.dev/features/collaboration
- Supabase GitHub branching: https://supabase.com/docs/guides/deployment/branching/github-integration
- Supabase persistent branches: https://supabase.com/docs/guides/deployment/branching/configuration
- Supabase branch isolation: https://supabase.com/docs/guides/deployment/branching/working-with-branches
- GitHub protection: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches
