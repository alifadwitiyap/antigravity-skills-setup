# Antigravity Skills Setup Runbook

Machine-executable setup guide for installing the public skills, plugins, and optional global rule into Google Antigravity / Gemini CLI.

Manifest: [`skills-manifest.json`](./skills-manifest.json)

## Execution Rules for the Agent

1. **Run non-interactively.** Always pass `-y` / `--yes` so installers do not block. Do not ask the user to confirm each skill individually.
2. **Be idempotent.** Before installing a skill or plugin, check if it already exists under `~/.agents/skills/<name>`, `~/.gemini/config/skills/<name>`, `~/.gemini/skills/<name>`, or `~/.gemini/config/plugins/<name>`. Skip already-installed items unless the user asked to force/update.
3. **Never halt the whole run on one failure.** If a single package fails or requires an interactive TTY, record it and continue with the remaining steps.
4. **Windows PowerShell 5.1 note.** Do not chain commands with `&&` or `||` in PowerShell 5.1; use `;` and check `$LASTEXITCODE`.

---

## Step 0 — Preflight

Check required tools:

- **Required:** `node` and `npx` (`node -v`, `npx -v`)
- **Recommended:** `git` (`git --version`)
- **Optional (needed only for `graphify`):** `uv` (`uv --version`) or `python` / `pip` (`python --version`)

If `node` or `npx` is missing, stop and ask the user to install Node.js LTS first.

---

## Step 1 — Install Skill Packs via `npx skills`

Target agents: try `-a antigravity -a gemini-cli`. If the installed `skills` CLI version rejects `-a antigravity`, retry the command with `-a gemini-cli`.

Run each command below (skipping packs whose skills are already present):

```bash
npx --yes skills@latest add addyosmani/agent-skills -g -a antigravity -a gemini-cli -s '*' -y
npx --yes skills@latest add mattpocock/skills -g -a antigravity -a gemini-cli -s '*' -y
npx --yes skills@latest add emilkowalski/skills -g -a antigravity -a gemini-cli -s '*' -y
npx --yes skills@latest add nextlevelbuilder/ui-ux-pro-max-skill -g -a antigravity -a gemini-cli -s '*' -y
npx --yes skills@latest add DietrichGebert/ponytail -g -a antigravity -a gemini-cli -s '*' -y
npx --yes skills@latest add shadcn/ui -g -a antigravity -a gemini-cli -s '*' -y
npx --yes skills@latest add Leonxlnx/taste-skill -g -a antigravity -a gemini-cli -s '*' -y
npx --yes skills@latest add sergebulaev/linkedin-skills -g -a antigravity -a gemini-cli -s '*' -y
npx --yes skills@latest add streamlit/agent-skills -g -a antigravity -a gemini-cli -s '*' -y
npx --yes skills@latest add vercel-labs/skills -g -a antigravity -a gemini-cli -s '*' -y
npx --yes skills@latest add upstash/context7 -g -a antigravity -a gemini-cli -s find-docs -y
npx --yes skills@latest add https://clawhub.ai/thesethrose/skills/context7 -g -a antigravity -a gemini-cli -s '*' -y
npx --yes skills@latest add ayghri/i-have-adhd -g -a antigravity -a gemini-cli -s i-have-adhd -y
npx --yes skills@latest add HKUDS/CLI-Anything -g -a antigravity -a gemini-cli --full-depth -s cli-anything -s cli-hub-meta-skill -y
```

### Fallback for `HKUDS/CLI-Anything`

If `npx skills add HKUDS/CLI-Anything` misses either skill, shallow-clone and copy the two skill folders into `~/.gemini/config/skills/`:

**PowerShell (Windows):**
```powershell
$tmp = Join-Path $env:TEMP "cli-anything-tmp"
git clone --depth 1 https://github.com/HKUDS/CLI-Anything.git $tmp
if ($LASTEXITCODE -eq 0) {
  Copy-Item "$tmp\codex-skill" "$env:USERPROFILE\.gemini\config\skills\cli-anything" -Recurse -Force
  Copy-Item "$tmp\skills\cli-hub-meta-skill" "$env:USERPROFILE\.gemini\config\skills\cli-hub-meta-skill" -Recurse -Force
  Remove-Item $tmp -Recurse -Force
}
```

**Bash (macOS / Linux):**
```bash
tmp=$(mktemp -d)
git clone --depth 1 https://github.com/HKUDS/CLI-Anything.git "$tmp" && \
  mkdir -p ~/.gemini/config/skills && \
  cp -r "$tmp/codex-skill" ~/.gemini/config/skills/cli-anything && \
  cp -r "$tmp/skills/cli-hub-meta-skill" ~/.gemini/config/skills/cli-hub-meta-skill && \
  rm -rf "$tmp"
```

---

## Step 2 — Install Native CLI Skills

If any interactive TUI blocks in non-TTY mode, abort that command cleanly and record it under **Manual / Interactive Required** with the exact command for the user.

1. **impeccable** (`pbakaus/impeccable`)
   ```bash
   npx --yes skills@latest add pbakaus/impeccable -g -a antigravity -a gemini-cli -s '*' -y
   ```
   Alternative interactive CLI if needed: `npx --yes impeccable install`

2. **graphify** (`safishamsi/graphify`, PyPI package `graphifyy`)
   ```bash
   uv tool install graphifyy
   graphify install
   ```
   *(If `uv` is not installed, use `pip install graphifyy` or `python -m pip install graphifyy`, then `graphify install`.)*

3. **reverse-engineer-anything** (`morluto/rea`)
   ```bash
   npx --yes rea-agents setup
   ```

4. **hindsight-coding-agent** (`@vectorize-io/hindsight-coding-agents`, optional)
   ```bash
   npx --yes @vectorize-io/hindsight-coding-agents install all
   ```

---

## Step 3 — Install Antigravity Plugins

1. **agy-fast** (`INK-Q/agy-fast`)
   - **Windows (PowerShell):**
     ```powershell
     irm https://raw.githubusercontent.com/INK-Q/agy-fast/main/install.ps1 | iex
     ```
   - **macOS / Linux (Bash):**
     ```bash
     curl -fsSL https://raw.githubusercontent.com/INK-Q/agy-fast/main/install.sh | sh
     ```

2. **context-mode** (`Domush/antigravity-plugin-context-mode`)
   ```bash
   npx --yes @domush/antigravity-plugin-context-mode install
   ```

3. **google-antigravity-sdk**
   - Install from the official Antigravity plugin marketplace (`antigravity-plugins-official/plugin/google-antigravity-sdk`) if available in the client. Skip if not exposed via CLI.

---

## Step 4 — Optional Global ADHD Output Rule

Skip this step if the user asked to skip rules.

Fetch `https://raw.githubusercontent.com/ayghri/i-have-adhd/main/GEMINI.md` and write or append it to `~/.gemini/config/GEMINI.md` **only if** `~/.gemini/config/GEMINI.md` does not already contain `# i-have-adhd`:

**PowerShell (Windows):**
```powershell
$geminiMd = "$env:USERPROFILE\.gemini\config\GEMINI.md"
New-Item -ItemType Directory -Force -Path (Split-Path $geminiMd) | Out-Null
$existing = if (Test-Path $geminiMd) { Get-Content $geminiMd -Raw } else { "" }
if ($existing -notmatch '# i-have-adhd') {
  $rule = (Invoke-WebRequest -Uri "https://raw.githubusercontent.com/ayghri/i-have-adhd/main/GEMINI.md" -UseBasicParsing).Content
  Add-Content -Path $geminiMd -Value "`n$rule"
}
```

**Bash (macOS / Linux):**
```bash
mkdir -p ~/.gemini/config
if ! grep -q '# i-have-adhd' ~/.gemini/config/GEMINI.md 2>/dev/null; then
  curl -fsSL https://raw.githubusercontent.com/ayghri/i-have-adhd/main/GEMINI.md >> ~/.gemini/config/GEMINI.md
fi
```

---

## Step 5 — Sync to `~/.gemini/config/skills/` & Verify

Antigravity discovers global skills from `~/.gemini/config/skills/`. Link any skill installed into `~/.agents/skills/` that is missing from `~/.gemini/config/skills/`:

**PowerShell (Windows):**
```powershell
$srcRoot = "$env:USERPROFILE\.agents\skills"
$dstRoot = "$env:USERPROFILE\.gemini\config\skills"
New-Item -ItemType Directory -Force -Path $dstRoot | Out-Null
if (Test-Path $srcRoot) {
  Get-ChildItem $srcRoot -Directory | ForEach-Object {
    $target = Join-Path $dstRoot $_.Name
    if (-not (Test-Path $target)) {
      New-Item -ItemType Junction -Path $target -Target $_.FullName | Out-Null
    }
  }
}
```

**Bash (macOS / Linux):**
```bash
mkdir -p ~/.gemini/config/skills
if [ -d ~/.agents/skills ]; then
  for d in ~/.agents/skills/*/; do
    name=$(basename "$d")
    [ -e ~/.gemini/config/skills/"$name" ] || ln -s "$d" ~/.gemini/config/skills/"$name"
  done
fi
```

### Final Verification & Report

Count installed items in:
- `~/.gemini/config/skills/`
- `~/.gemini/skills/`
- `~/.gemini/config/plugins/`

Return a compact summary grouped into:
1. **Installed** (count + names/packs)
2. **Skipped (already present)**
3. **Failed / Needs manual step** (with exact command to run)
