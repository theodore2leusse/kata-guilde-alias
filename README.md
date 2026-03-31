# Git Aliases Kata

A hands-on exercise to practice **oh-my-zsh git aliases** through a realistic workflow: branching, committing, interactive rebase, pulling, rebasing on main, and force pushing. By the end, you'll have built muscle memory for the most common git aliases.

**Estimated time:** ~20 minutes

---

## Prerequisites & Setup

### Requirements
- **Git** (>= 2.30 recommended, for `--force-if-includes` support)
- **Python 3** (to verify the exercise file runs — optional)

### Option 1: oh-my-zsh (Recommended)

If you use [oh-my-zsh](https://ohmyz.sh/), simply enable the `git` plugin in your `~/.zshrc`:

```bash
plugins=(git)
```

Then reload your shell:

```bash
source ~/.zshrc
```

**Verify it works:**

```bash
alias | grep gcmsg
# Should output: gcmsg='git commit --message'
```

> The full alias list is documented in the [oh-my-zsh git plugin](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/git).

<details>
<summary><strong>Option 2: Manual setup via <code>~/.gitconfig</code></strong></summary>

If you don't use oh-my-zsh, add these aliases to your `~/.gitconfig`:

```ini
[alias]
    st = status
    a = add
    cmsg = commit --message
    cb = checkout -b
    co = checkout
    cm = checkout main
    cn = commit --no-edit --amend
    rbi = rebase --interactive
    rbc = rebase --continue
    rba = rebase --abort
    rb = rebase
    l = pull
    psup = push --set-upstream origin HEAD
    pf = push --force-with-lease --force-if-includes
    log1 = log --oneline --decorate --graph
```

> **Note:** With manual aliases, the commands will be `git st`, `git a`, etc. instead of `gst`, `ga`, etc. Adapt the exercise steps accordingly.

</details>

### Editor for interactive rebase

When running `grbi`, your default editor opens. If it's **vim**:
- Press `i` to enter insert mode
- Edit the text (change `pick` to `edit`)
- Press `Esc`, then type `:wq` and press `Enter` to save and quit

> **Tip:** You can change your default editor with:
> ```bash
> git config --global core.editor "code --wait"  # VS Code
> git config --global core.editor "nano"          # Nano
> ```

---

## Cheat Sheet

### Aliases Used in This Exercise

| Alias | Full Command | Description |
|-------|-------------|-------------|
| `gst` | `git status` | Show working tree status |
| `ga` | `git add` | Stage file(s) |
| `gcmsg` | `git commit -m` | Commit with a message |
| `gcb` | `git checkout -b` | Create and switch to a new branch |
| `gco` | `git checkout` | Switch branches |
| `gcm` | `git checkout $(git_main_branch)` | Switch to the main branch |
| `gcn!` | `git commit --no-edit --amend` | Amend the last commit (keep message) |
| `grbi` | `git rebase -i` | Start an interactive rebase |
| `grbc` | `git rebase --continue` | Continue after a rebase step |
| `grba` | `git rebase --abort` | Abort a rebase in progress |
| `grb` | `git rebase` | Rebase current branch onto another |
| `gl` | `git pull` | Pull from remote |
| `gpsup` | `git push --set-upstream origin $(branch)` | Push and set upstream tracking |
| `gpf` | `git push --force-with-lease --force-if-includes` | Safe force push |
| `glog` | `git log --oneline --decorate --graph` | Compact visual log |

### Other Useful Aliases

| Alias | Full Command | Description |
|-------|-------------|-------------|
| `gaa` | `git add --all` | Stage all changes |
| `gd` | `git diff` | Show unstaged changes |
| `gds` | `git diff --staged` | Show staged changes |
| `gsta` | `git stash push` | Stash current changes |
| `gstp` | `git stash pop` | Pop latest stash |
| `gc!` | `git commit --amend` | Amend last commit (edit message) |
| `gca!` | `git commit --all --amend` | Stage all and amend |

---

## Exercise

> Every step shows the **alias** first, followed by the equivalent **full git command** in parentheses.

### Step 1 — Clone the repository

```bash
git clone https://github.com/theodore2leusse/kata-guilde-alias.git
cd kata-guilde-alias
```

### Step 2 — Create your personal branch

Replace `your_firstname` with your actual first name (lowercase, no spaces).

```bash
gcb your_firstname
# ↳ git checkout -b your_firstname
```

### Step 3 — Verify you're on your branch

```bash
gst
# ↳ git status
```

You should see: `On branch your_firstname`.

### Step 4 — Make 4 commits

Open `exercise.py` and add comments below the `# --- Add your comments below this line ---` marker.

**Commit 1:** Add `# 1st commit` at the bottom of the file.

```bash
ga exercise.py
# ↳ git add exercise.py

gcmsg "Add 1st comment"
# ↳ git commit -m "Add 1st comment"
```

**Commit 2:** Add `# 2nd commit` on the next line.

```bash
ga exercise.py
gcmsg "Add 2nd comment"
```

**Commit 3:** Add `# 3rd commit` on the next line.

```bash
ga exercise.py
gcmsg "Add 3rd comment"
```

**Commit 4:** Add `# 4th commit` on the next line.

```bash
ga exercise.py
gcmsg "Add 4th comment"
```

**Verify your history:**

```bash
glog
# ↳ git log --oneline --decorate --graph
```

You should see 4 commits on your branch.

### Step 5 — Interactive rebase: edit the first 2 commits

```bash
grbi HEAD~4
# ↳ git rebase -i HEAD~4
```

Your editor opens with something like:

```
pick abc1234 Add 1st comment
pick def5678 Add 2nd comment
pick ghi9012 Add 3rd comment
pick jkl3456 Add 4th comment
```

Change `pick` to `edit` for the **first two** commits:

```
edit abc1234 Add 1st comment
edit def5678 Add 2nd comment
pick ghi9012 Add 3rd comment
pick jkl3456 Add 4th comment
```

Save and close the editor.

### Step 6 — Edit the 1st commit

Git stops at the first commit. Open `exercise.py` and change:
- `# 1st commit` → `# 1st commit - EDITED`

Then:

```bash
ga exercise.py
# ↳ git add exercise.py

gcn!
# ↳ git commit --no-edit --amend

grbc
# ↳ git rebase --continue
```

### Step 8 — Push your branch

```bash
gpsup
# ↳ git push --set-upstream origin your_firstname
```

### Step 9 — ⏸ Wait for the instructor

> **PAUSE** — The instructor will now make a commit on `main`. Wait for their signal before continuing.

### Step 10 — Switch to main and pull

```bash
gcm
# ↳ git checkout main

gl
# ↳ git pull
```

### Step 11 — Switch back to your branch

```bash
gco your_firstname
# ↳ git checkout your_firstname
```

### Step 12 — Rebase your branch on main

```bash
grb main
# ↳ git rebase main
```

Since the instructor's commit touched a different file, there should be no conflicts.

### Step 13 — Force push (safely)

```bash
gpf
# ↳ git push --force-with-lease --force-if-includes
```

> **Why force push?** The rebase rewrote your commit history, so your local branch has diverged from the remote. `--force-with-lease` is safer than `--force` because it checks that nobody else pushed to your branch in the meantime. `--force-if-includes` adds an extra safety check that your local ref includes the remote tip.

### Step 14 — Verify the result

```bash
glog
# ↳ git log --oneline --decorate --graph
```

You should see your 4 commits (with the first 2 edited) sitting on top of the instructor's commit.

**Congratulations, you completed the kata!** 🎉

---

## Troubleshooting

### "I got a merge conflict during rebase"

Resolve the conflict in your editor, then:

```bash
ga exercise.py
grbc
# ↳ git rebase --continue
```

Or abort and start over:

```bash
grba
# ↳ git rebase --abort
```

### "I forgot to change `pick` to `edit`"

Abort the rebase and redo it:

```bash
grba
grbi HEAD~4
```

### "My aliases don't work"

Check that the oh-my-zsh git plugin is active:

```bash
alias | grep gcmsg
```

If nothing shows up, make sure `plugins=(git)` is in your `~/.zshrc` and run `source ~/.zshrc`.

### "I don't know how to use vim"

Press `i` to enter insert mode, make your changes, then press `Esc` and type `:wq` to save and quit. Or set a different editor (see [Setup](#editor-for-interactive-rebase)).
