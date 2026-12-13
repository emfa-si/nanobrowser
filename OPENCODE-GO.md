# Nanobrowser + OpenCode Go (fork notes)

Personal notes for this fork. They are not part of upstream and not linked from `README.md`.

This fork adds custom HTTP headers for OpenAI-compatible providers (commit `de9c883`).
It also adds the `x-opencode-session` header automatically when the server host is `opencode.ai`.
OpenCode Go rejects requests without that header with HTTP 400 `MissingSessionID`.

- Upstream issue to watch: https://github.com/nanobrowser/nanobrowser/issues/367
- When that issue is closed and released upstream, retest without this patch (see section 3.4).

Last verified: 2026-12-13, Debian, Chromium, Node 24.24.0, pnpm 10.34.x, WXT 0.21.4.

---

## 1. One time: local install and build

### 1.1 Requirements

| Tool     | Version                   | Check                |
| -------- | ------------------------- | -------------------- |
| git      | any recent                | `git --version`      |
| Node.js  | 24 LTS, 24.11.0 or later  | `node --version`     |
| pnpm     | 10.x                      | `pnpm --version`     |
| Chromium | recent (or Chrome / Edge) | `which chromium`     |

### 1.2 Install Node 24 and pnpm 10 (nvm, no sudo)

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.41.0/install.sh | bash

export NVM_DIR="$HOME/.nvm"
. "$NVM_DIR/nvm.sh"

nvm install 24
nvm alias default 24

export COREPACK_ENABLE_DOWNLOAD_PROMPT=0
corepack enable
corepack prepare pnpm@10 --activate

node --version   # v24.11.0 or higher
pnpm --version   # 10.x.x
```

New terminals load nvm from `~/.bashrc`. If `pnpm` is not found, run `. "$HOME/.nvm/nvm.sh"`.

### 1.3 Clone the fork and add the upstream remote

```bash
mkdir -p ~/git && cd ~/git
git clone https://github.com/emfa-si/nanobrowser nanobrowser
cd nanobrowser
git remote add upstream https://github.com/nanobrowser/nanobrowser.git
git remote -v
```

### 1.4 Install dependencies and build

```bash
cd ~/git/nanobrowser
pnpm install
pnpm build
ls -l dist/manifest.json
```

Notes:

- The build output is `dist/`, and `dist/manifest.json` must exist.
- The warning `Ignored build scripts: @swc/core` is harmless. Do not run `pnpm approve-builds`.
- `pnpm install` also runs `wxt prepare` (postinstall).

### 1.5 Load the extension into Chromium

Use a separate profile if you want it isolated from your logins and other extensions:

```bash
chromium --user-data-dir="$HOME/.chromium-nanotest" chrome://extensions >/dev/null 2>&1 &
```

In `chrome://extensions`:

1. Turn on **Developer mode** (top right).
2. Select **Load unpacked**.
3. In the file dialog press Ctrl+L, paste `/home/usuario/git/nanobrowser/dist` and press Enter. If it only opens the folder, select **Select**.
4. On the **Nanobrowser** card select **Details** and check that **Source** shows `~/git/nanobrowser/dist`.
5. Pin the icon: puzzle-piece menu, then the pin next to Nanobrowser.

Notes:

- Unpacked extensions get their ID from the folder path. With this path the ID is `gmkhnlegkikcpfkekojidejnaaeflhhp`, in every profile.
- Each profile keeps its own provider settings and API key. Repeat section 2 in each profile.
- If a Nanobrowser card from another folder (for example an old upstream clone) exists, remove it first. Otherwise you can test the wrong build.
- Removing an extension deletes its stored settings, including the key.

---

## 2. One time: configure OpenCode Go

### 2.1 Values

| Field          | Value                                                                  |
| -------------- | ---------------------------------------------------------------------- |
| Provider type  | OpenAI-compatible                                                      |
| Name           | `OpenCode Go`                                                          |
| Server address | `https://opencode.ai/inference/go/openai/v1`                           |
| API key        | your OpenCode Go key (`sk-...`), from the OpenCode console             |
| Model          | `deepseek-v4.1-flash`                                                  |
| Custom headers | leave empty. The session header is added automatically for opencode.ai |

Use the server address above, not `https://opencode.ai/zen/go/v1`. The model list at
`https://opencode.ai/zen/go/v1/models` shows `https://opencode.ai/inference/go/openai/v1`
as the chat-completions base URL.
Models change over time. Re-check the list if a model name stops working.

### 2.2 Check the key from a terminal first (optional but quick)

The key is read without echo and is not stored in shell history.

```bash
read -rs -p "OpenCode Go API key: " OCKEY; echo

echo "--- WITHOUT session header (expected: HTTP 400 MissingSessionID) ---"
curl -s -w "\nHTTP %{http_code}\n" https://opencode.ai/inference/go/openai/v1/chat/completions \
  -H "Authorization: Bearer $OCKEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"deepseek-v4.1-flash","messages":[{"role":"user","content":"Reply with OK"}]}'

echo "--- WITH session header (expected: HTTP 200, billing_source go) ---"
curl -s -w "\nHTTP %{http_code}\n" https://opencode.ai/inference/go/openai/v1/chat/completions \
  -H "Authorization: Bearer $OCKEY" \
  -H "Content-Type: application/json" \
  -H "x-opencode-session: ses_test123" \
  -d '{"model":"deepseek-v4.1-flash","messages":[{"role":"user","content":"Reply with OK"}]}'

unset OCKEY
```

The first call failing and the second returning HTTP 200 is exactly the behaviour this fork fixes.
In the second response, `billing_source` should be `"go"`.

### 2.3 Add the provider in the extension

1. Open this address in a new tab:
   `chrome-extension://gmkhnlegkikcpfkekojidejnaaeflhhp/options.html#providers`
   (or right-click the Nanobrowser icon, then **Options**, then **Providers**).
2. Leave the dropdown on **OpenAI-compatible** and select **Add a provider**.
3. Fill **Name**, **API key** and **Server address** from the table above.
4. In **Models**, type `deepseek-v4.1-flash` and select **Add**. A chip with a check mark should appear.
5. Select **Test models**. A red error box means failure. No red box means it passed.
6. In **Default model**, select `deepseek-v4.1-flash`.

### 2.4 Smoke test

1. Open `https://example.com` in a normal tab (not a popup or app window).
2. Open the Nanobrowser side panel and choose `deepseek-v4.1-flash`. Keep **Ask** mode.
3. Run: `Tell me the main heading of this page.`
4. Then run: `Click the "Learn more" link and tell me the title of the page that opens.`

Expected: an answer in about 20 seconds, and the tab navigates to `iana.org`. The banner
"Nanobrowser started debugging this browser" is normal while a task runs.

### 2.5 Troubleshooting

| Symptom                                       | Likely cause and fix                                                                                         |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `MissingSessionID`                            | Unpatched build loaded. Check **Source** in Details. Load `~/git/nanobrowser/dist`.                          |
| "Model ... isn't included in OpenCode Go"     | Wrong model name. Use a model id from the models list.                                                       |
| Region or privacy error on DeepSeek V4.1      | In the OpenCode console, Settings, Privacy: select **Global** under Regions (owner or admin).                |
| No **Custom headers** field in Providers      | Unpatched build loaded.                                                                                      |
| `pnpm: command not found`                     | Run `. "$HOME/.nvm/nvm.sh"`.                                                                                 |
| Usage not counted against Go                  | Check the usage page of the OpenCode console. Confirm `billing_source` is `go` with the curl test.           |

---

## 3. Regular basis: keep the fork updated

### 3.1 Check for upstream changes (read-only)

```bash
cd ~/git/nanobrowser
git status --short                        # must print nothing
git fetch upstream
git log --oneline HEAD..upstream/master
git diff --stat HEAD...upstream/master -- package.json pnpm-lock.yaml wxt.config.ts
```

If the log is empty, you are up to date. Stop here.
If there are commits, review them first. The extension has debugger access and can read all sites,
so do not take upstream code blindly. Pay attention to new dependencies and permission changes.

### 3.2 Rebase the patch, build and test

```bash
git branch -f backup-pre-update
git rebase upstream/master
pnpm install && pnpm test && pnpm type-check && pnpm build
```

The `&&` chain stops at the first failure, so a failed build does not replace `dist/`.

Files this fork changes (conflicts are possible if upstream edits the same lines):
`src/llm/providers.ts`, `src/llm/connection.ts`, `src/options/ProvidersSection.tsx`,
`src/options/model-test.ts`, `src/store/settings.ts`, `src/extension/models.ts`,
`src/ui/locales/*.json`, `src/llm/__tests__/providers.test.ts`.

### 3.3 Reload and verify

1. Open `chrome://extensions` in each profile that loads the extension.
2. Select the circular **reload** icon on the **Nanobrowser** card. The ID stays the same, so provider and key are kept.
3. Close and reopen the side panel.
4. In **Providers**, select **Test models** (no red box expected), then repeat the smoke test from 2.4.
5. Only after it passes:

```bash
git push --force-with-lease origin master
```

The force push is needed because the rebase rewrites the patch commits.

### 3.4 Roll back or conflicts

| Situation                          | Action                                                                                          |
| ---------------------------------- | ----------------------------------------------------------------------------------------------- |
| Rebase stops with conflicts        | Fix the marked files, then `git add -A && git rebase --continue`. Cancel with `git rebase --abort`. |
| Tests or build fail after rebase   | `git reset --hard backup-pre-update`, then `pnpm install && pnpm build` and reload.             |
| Upstream fixed issue #367          | See below.                                                                                      |

### 3.5 When upstream issue #367 is closed

Issue: https://github.com/nanobrowser/nanobrowser/issues/367

1. Read what upstream implemented (custom headers field, automatic `x-opencode-session`, or both).
2. Test upstream without this patch, on a scratch branch:

```bash
cd ~/git/nanobrowser
git fetch upstream
git switch -c test-upstream upstream/master
pnpm install && pnpm build
```

3. Reload the extension, add the provider (section 2) and select **Test models**.
   If upstream only adds a headers field, set Custom headers to `{"x-opencode-session": "ses_<any id>"}`.
   A fixed value works for routing but loses per-task routing and cache reuse.
4. If it works well enough, switch the fork to upstream and drop the patch:

```bash
git switch master
git reset --hard upstream/master
git push --force-with-lease origin master
```

   Keep this file if you still want the notes. Otherwise delete it.
5. If not, go back to the patched branch: `git switch master`, then `pnpm install && pnpm build` and reload.

### 3.6 Housekeeping

- Do not run `pnpm clean` while the extension is loaded, since it deletes `dist/`. If you do, run `pnpm build` and reload.
- This file is only in the fork. Do not include it in an upstream pull request.
