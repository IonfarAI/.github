# IonfarAI shared automation

Org-level shared GitHub Actions used across IonfarAI repositories.

## `auto-pr-publish` — open auto-merging PRs from a workflow

A composite action that stages paths, commits, pushes a branch, opens a PR, and
enables auto-merge — all using a GitHub App installation token so the resulting
PR triggers downstream workflows (the default `GITHUB_TOKEN` is suppressed by
GitHub's recursion guard and would block CI from ever running on the PR).

Source: [`.github/actions/auto-pr-publish/action.yml`](.github/actions/auto-pr-publish/action.yml)

### One-time org setup

1. **Create a GitHub App** in the IonfarAI org with these permissions:
   - `Contents: Read & Write`
   - `Pull Requests: Read & Write`
   - `Metadata: Read`
   - Webhook: off.
2. **Generate a private key** for the App and download the PEM.
3. Add an **org variable** `AUTO_PR_BOT_APP_ID` set to the App ID.
4. Add an **org secret** `AUTO_PR_BOT_PRIVATE_KEY` set to the full PEM contents.
   Initially scope it to "Selected repositories" — add repos as you onboard them.

### Per-repo onboarding

1. **Install the App** on the repo (org Settings → GitHub Apps → Configure).
2. Add the repo to the `AUTO_PR_BOT_PRIVATE_KEY` secret's selected-repos list.
3. In the repo's workflow that produces files to commit, add these two steps
   immediately after the file-producing step:

   ```yaml
   permissions:
     contents: write
     pull-requests: write

   # ... earlier steps that mutate the working tree ...

         - name: Mint App token
           id: app-token
           uses: actions/create-github-app-token@v3
           with:
             app-id: ${{ vars.AUTO_PR_BOT_APP_ID }}
             private-key: ${{ secrets.AUTO_PR_BOT_PRIVATE_KEY }}

         - name: Open auto-merging PR
           uses: IonfarAI/.github/.github/actions/auto-pr-publish@v1
           with:
             token: ${{ steps.app-token.outputs.token }}
             paths: |
               BENCHMARK.md
               results/
             branch-prefix: auto/daily-benchmark
             commit-message: |
               chore(benchmark): daily refresh

               Run ID: ${{ github.run_id }}
             pr-title: "chore(benchmark): daily refresh ${{ github.run_id }}"
             pr-body: |
               Automated daily benchmark refresh.
               Run ID: ${{ github.run_id }}
   ```

### Inputs

| Name | Required | Default | Notes |
|---|---|---|---|
| `token` | yes | — | App installation token. Must NOT be `GITHUB_TOKEN`. |
| `paths` | yes | — | Newline-separated git pathspecs. Missing paths tolerated. |
| `commit-message` | yes | — | Commit message body (multiline supported). |
| `pr-title` | yes | — | PR title. |
| `pr-body` | yes | — | PR body (multiline supported). |
| `branch-prefix` | no | `auto/update` | Branch will be `<prefix>-<run_id>`. |
| `base` | no | repo default branch | PR base. |
| `pr-labels` | no | (none) | Comma-separated labels (must exist on the repo). |
| `auto-merge` | no | `true` | Set to `false` to leave the PR open without auto-merge. |
| `merge-method` | no | `squash` | One of `squash`, `merge`, `rebase`. |
| `git-user-name` | no | `github-actions[bot]` | git author. |
| `git-user-email` | no | `41898282+github-actions[bot]@users.noreply.github.com` | git author email. |

### Outputs

| Name | Notes |
|---|---|
| `changed` | `"true"` if a PR was created, `"false"` if no staged changes. |
| `branch` | The branch that was pushed (empty if `changed=false`). |
| `pr-number` | Created PR number (empty if `changed=false`). |
| `pr-url` | Created PR URL (empty if `changed=false`). |

### Versioning

Pin to `@v1` for safe minor/patch updates. Pin to `@v1.0.0` (or any immutable
tag) to freeze. Breaking changes go in `@v2`.

### Why an App and not a PAT?

Short version: PATs are tied to a human account, expire on a calendar (not
auto-renewed), and have a 5K/hr API rate limit. App installation tokens are
org-owned, expire after one hour but are auto-renewed every workflow run, and
have a 15K/hr rate limit. For "set up once, use across many repos for years",
the App pattern is the right shape.

Both can break out of GitHub's recursion guard — that's the actual functional
requirement. The App is the more elegant way to satisfy it at scale.
