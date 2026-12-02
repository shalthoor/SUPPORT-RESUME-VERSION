# Git and GitHub Troubleshooting SOP

## Project details

- Repository: `SUPPORT-RESUME-VERSION`
- Local path: `C:\DEVOPS\SUPPORT-RESUME-VERSION`
- Shell: Windows PowerShell
- Branch: `main`
- Remote: `origin`
- Remote URL: `https://github.com/shalthoor/SUPPORT-RESUME-VERSION.git`
- Resume files can contain personal information. Review repository visibility and file contents before pushing.

This SOP covers the normal update workflow and troubleshooting experienced in this project: paths with spaces, missing staged changes, amended commits, modified and untracked files, README merge conflicts during rebase, a stale VS Code editor buffer, whitespace errors, and post-rebase verification.

## 1. Start safely

Open PowerShell and change to the repository:

```powershell
cd C:\DEVOPS\SUPPORT-RESUME-VERSION
```

Check the current branch, working tree, and remote before changing anything:

```powershell
git status
git branch --show-current
git remote -v
```

If Git reports that a merge or rebase is already in progress, do not start another `pull`, merge, or rebase. Follow the in-progress operation first. Do not stage unrelated files while resolving a conflict.

## 2. Normal resume update workflow

When no merge or rebase is in progress:

Before pulling, check `git status`. If you have local changes, review and preserve them first; do not assume `git pull` can safely overwrite or combine uncommitted work.

1. Get the latest remote changes:

   ```powershell
   git pull origin main
   ```

   If Git reports conflicts, stop and check `git status` to see whether a merge or rebase is in progress. Follow the matching resolution process; Section 7 covers this project's README rebase conflict. Do not start another integration operation while one is already in progress.

2. Edit the intended resume file, then review what changed:

   ```powershell
   git status
   git diff
   ```

3. Stage only the file or files you intend to commit. Quote paths containing spaces:

   ```powershell
   git add "CENDYN SANDESH HALTHOOR-25-11.txt"
   ```

   Or, if you have reviewed every changed and untracked file and intend to include all of them:

   ```powershell
   git add .
   ```

4. Review the staged changes and check whitespace:

   ```powershell
   git diff --cached
   git diff --cached --check
   git status
   ```

5. Commit with a clear message:

   ```powershell
   git commit -m "Resume updated on 02-12-2026 V15"
   ```

6. Verify the commit and publish it if intended:

   ```powershell
   git log -1 --oneline
   git push origin main
   git status
   ```

After a successful push, Git should report that the branch is up to date with `origin/main` and that there is nothing to commit, unless you have other local changes or untracked files.

## 3. Troubleshooting: filenames containing spaces

**Symptom:** A command such as `git add CENDYN SANDESH HALTHOOR-25-11.txt` reports that `CENDYN` is not a pathspec.

**Cause:** PowerShell passes the words separated by spaces as separate arguments.

**Fix:** Put the complete filename in quotes:

```powershell
git add "CENDYN SANDESH HALTHOOR-25-11.txt"
```

Check the exact filename with:

```powershell
Get-ChildItem
```

If `git add` is entered with no path, Git cannot infer which file you intend to stage. Provide a quoted path, or use `git add .` only after reviewing all files that it would stage.

## 4. Troubleshooting: “nothing added to commit”

**Symptom:** `git commit` says `nothing added to commit but untracked files present`.

**Cause:** A commit records staged changes only. A modified tracked file may not have been staged, or a new file may still be untracked.

**Diagnose:**

```powershell
git status
git diff
git diff --cached
```

**Fix:** Stage only the intended file, verify the staged diff, and commit:

```powershell
git add -- "CENDYN SANDESH HALTHOOR-25-11.txt"
git diff --cached
git status
git commit -m "Describe the resume update"
```

An untracked DOCX is not automatically included. Add it only if you intend to track that file and have checked that it is appropriate to publish.

## 5. Troubleshooting: modified versus untracked files

`git status` distinguishes file states:

- **Modified:** Git already tracks the file, and its working copy changed.
- **Untracked:** Git does not yet track the file.
- **Staged:** The changes are selected for the next commit.
- **Committed:** The changes are saved in local history.
- **Pushed:** The commit has been sent to the remote.

For example, the project status showed `CENDYN SANDESH HALTHOOR-27-11.docx` as untracked. That did not make it a rebase conflict. Leave it untracked unless you have reviewed it and decided to add it:

```powershell
git add -- "CENDYN SANDESH HALTHOOR-27-11.docx"
```

Do not use `git add .` as a shortcut when resolving one file; it may stage this or other unrelated files.

## 6. Troubleshooting: correcting the latest commit message

If the latest commit is local and has not been pushed, amend its message:

```powershell
git commit --amend -m "Corrected commit message"
git log -1 --oneline
```

Amending creates a different commit hash. Avoid amending a commit already shared with others unless a history rewrite has been agreed upon. The V12 message correction in this project was amended and subsequently pushed.

## 7. README conflict during rebase

### 7.1 Confirm the active operation and unresolved files

Run these commands from the repository folder, in the same terminal:

```powershell
git status
git diff --name-only --diff-filter=U
git ls-files -u
```

`git status` identifies whether a rebase is in progress. `git diff --name-only --diff-filter=U` lists unresolved paths. Compare fresh outputs: an earlier status output in this incident mentioned a DOCX, while the live index showed `README.md` as unmerged and the DOCX as untracked.

### 7.2 Inspect both sides before editing

For a README conflict:

```powershell
git diff --cc -- README.md
git show :1:README.md
git show :2:README.md
git show :3:README.md
```

The index stages are:

- Stage 1: common ancestor.
- Stage 2: current rebased/base side.
- Stage 3: commit being replayed.

During a rebase, “ours” and “theirs” can feel reversed compared with a normal merge. Review the actual text in each stage; do not choose a side based only on its label. If the file is long, inspect just the relevant ending, for example:

```powershell
git show :2:README.md | Select-Object -Last 60
git show :3:README.md | Select-Object -Last 60
```

### 7.3 Resolve the README content

Open the file from the repository:

```powershell
notepad README.md
```

Keep the intended content from both versions. Remove any literal conflict-marker lines if present, save the file, and review it:

```powershell
git diff -- README.md
git diff --check
```

Git may still report a file as unmerged even if the working file no longer contains visible conflict markers. The index must be updated after the final content is saved.

### 7.4 Handle VS Code’s “file is newer” save warning

This warning means the editor buffer differs from the version currently saved on disk. Do not blindly choose **Overwrite**; that could replace newer disk content with an older buffer.

1. Use VS Code’s Compare action to inspect both versions.
2. Copy any intended unsaved edits into the newer on-disk file.
3. If the buffer has no needed edits, close it without saving and reopen `README.md` from disk.
4. Save the reconciled file and run `git diff --check` again.

In this incident, the editor snapshot differed mainly in spacing around the command list. The on-disk content was retained, and the reported trailing whitespace after the final command-list entry was removed. A VS Code startup/bootstrap command is not a project Git command and should not be listed as one unless there is a specific reason.

### 7.5 Stage only the resolved README

After reviewing the saved content and confirming `git diff --check` passes:

```powershell
git add -- README.md
git status
git diff --name-only --diff-filter=U
git diff --cached --check
```

Confirm that `README.md` is staged and no longer appears in the unresolved-file list. Do not stage the untracked DOCX as part of this resolution unless you separately intend to add it.

### 7.6 Continue, abort, or skip

Continue after the conflict is resolved and staged:

```powershell
git rebase --continue
```

If Git opens an editor for the commit message, keep the existing message, save, and close the editor. In a non-interactive terminal, this command continues without opening the editor and retains the existing message:

```powershell
git -c core.editor=true rebase --continue
```

Use the alternatives only when their effects are intended:

| Situation | Command | Effect |
|---|---|---|
| Continue after resolving and staging | `git rebase --continue` | Replays the next commit or completes the rebase |
| Cancel the entire rebase | `git rebase --abort` | Returns to the pre-rebase branch state |
| Omit the commit currently being replayed | `git rebase --skip` | Drops that commit's changes from the rebased branch |

Do not use `--skip` as a way to clear a conflict unless you intend to omit that commit. If another conflict occurs during `--continue`, repeat the inspect, edit, validate, and stage steps for that file.

### 7.7 Verify the completed rebase

After Git reports that the rebase completed:

```powershell
git status --short --branch
git status
git log -3 --oneline --graph --decorate
git diff --check
```

In this incident, the rebase completed with commit `1351183` (`updated some in readme`). The local `main` branch was one commit ahead of `origin/main`, and the DOCX remained untracked. “Ahead by 1” means there is a local commit not yet published; it does not mean the rebase failed.

Review the commit and files before pushing. If you intend to publish the commit:

```powershell
git push origin main
git status
```

Do not force-push as a routine rebase step. If a previously published branch was rewritten, coordinate with collaborators and understand the remote history before choosing a push strategy.

## 8. Troubleshooting command reference

| Situation | Command |
|---|---|
| Check current branch and changes | `git status` |
| List unresolved files | `git diff --name-only --diff-filter=U` |
| Open the conflicted README | `notepad README.md` |
| Inspect README conflict | `git diff --cc -- README.md` |
| Inspect README changes | `git diff -- README.md` |
| Inspect staged/unstaged changes | `git diff --cached` / `git diff` |
| Check whitespace errors | `git diff --check` |
| Mark README resolved | `git add -- README.md` |
| Continue rebase | `git rebase --continue` |
| Abort entire rebase | `git rebase --abort` |
| Skip current replayed commit | `git rebase --skip` |
| View full history graph | `git log --oneline --graph --all` |
| View recent history | `git log -3 --oneline --graph --decorate` |
| Check remote | `git remote -v` |
| Push reviewed local commits | `git push origin main` |

## 9. Safety checklist

- Confirm the repository path and branch before running Git commands.
- Read `git status` before staging or committing.
- During a rebase, resolve and stage only the intended conflicted file.
- Compare editor and disk versions before overwriting a newer file.
- Run `git diff --check` before continuing or committing.
- Do not stage or publish personal resume files without reviewing them.
- Use `git rebase --abort` and `git rebase --skip` only when their effects are intended.
- Verify the final history and status; push only when you intend to publish the local commit.
