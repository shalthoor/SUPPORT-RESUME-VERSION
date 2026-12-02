# SUPPORT-RESUME-VERSION
I HAVE DIFFERENT VERSION OF MY SUPPORT ENGINEER RESUME


Complete SOP1 – Git & GitHub Resume Version Control Project
Project successfully pushed to GitHub
This SOP documents your actual project using Windows PowerShell + Git + GitHub to maintain different versions of your Technical Support Engineer resume.

The project demonstrates how to:
- Clone an existing GitHub repository.
- Maintain resume versions in PDF, TXT and DOCX formats.
- Track file modifications.
- Stage and commit changes.
- Update commit messages.
- Push changes to GitHub.
- Verify local and remote repository synchronization.
- Maintain a version history (V1 to V14).

1. Project overview
Component	Configuration
Project name	SUPPORT-RESUME-VERSION
Local OS	Windows
Terminal	PowerShell
Working directory	C:\DEVOPS
Repository folder	SUPPORT-RESUME-VERSION
GitHub username	shalthoor
Branch	main
Repository	SUPPORT-RESUME-VERSION
Version history	V1 to V14
File formats	PDF, TXT, DOCX

GitHub repository:
Open SUPPORT-RESUME-VERSION on GitHub



2. Project architecture
Windows Laptop

PowerShell / Git
Working directory
C:\DEVOPS\SUPPORT-RESUME-VERSION
PDF resume versions
TXT resume versions
DOCX resume versions
Local Git repository (.git)
Working tree → Staging area → Local commits
git push / git pull
GitHub – Remote Repository

origin / main
Workflow:

Edit → git status → git add → git commit → git push → git status


3. Initial project setup
Step 1: Open PowerShell
Navigate to your project directory.
cd C:\DEVOPS
Check existing folders:
dir
Step 2: Clone the GitHub repository
git clone https://github.com/shalthoor/SUPPORT-RESUME-VERSION.git
This downloads the remote repository into your local system.
Step 3: Enter the repository
cd SUPPORT-RESUME-VERSION
Check repository status:
git status
Check the remote URL:
git remote -v
Expected remote:
origin  https://github.com/shalthoor/SUPPORT-RESUME-VERSION.git (fetch)
origin  https://github.com/shalthoor/SUPPORT-RESUME-VERSION.git (push)
Important: You already cloned the repository, so git init is unnecessary. Cloning automatically initializes the local Git repository.


4. Resume version management
Your project maintained the following sequence of updates.
Version	File	Commit message / activity
V1	PDF – 25-11	Initial resume
V2	PDF – 26-11	Resume updated
V3	PDF – 27-11	Resume updated
V11	TXT – 25-11	Text resume created
V12	TXT – 25-11	Updated on 26-11
V13	TXT – 25-11	Updated on 27-11
V14	TXT – 25-11	Updated for Git repository on 01-12
These versions reflect your recorded Git activity.
The DOCX file CENDYN SANDESH HALTHOOR-27-11.docx was also present as an untracked file in the latest recorded status. Pasted text(20261202-032718).txt
Pasted text(20261202-032718).txt
Pasted text(20261202-032718).txt


6. Git commands used in your actual project
Step 1: Check file status
git status
This identifies:
- Modified files.
- New untracked files.
- Staged files.
- Uncommitted changes.
Step 2: Add files to staging
For a specific file:
git add "CENDYN SANDESH HALTHOOR-25-11.txt"
For all modified and new files:
git add .
Why quotation marks?
Your filenames contain spaces. Quotation marks ensure Git recognizes the complete filename as one argument.
Step 3: Commit changes
git commit -m "CENDYN SANDESH HALTHOOR-25-11.txt file was updated for git repo on 01-12-2026 V14"
A commit saves a snapshot of the staged changes in your local Git history.
Step 4: Verify the latest commit
git log -1 --oneline
Your recorded latest commit was:
c2696f3 CENDYN SANDESH HALTHOOR-25-11.txt file was updated for git repo on 01-12-2026 V14
Step 5: Push changes to GitHub
git push origin main
This uploads your local commits to the remote GitHub main branch.
Step 6: Verify synchronization
git status
Expected successful result:
On branch main
Your branch is up to date with 'origin/main'.
nothing to commit, working tree clean
This is the ideal final state.


6. Important troubleshooting performed in your project
Issue 1: Git add failed because of spaces in filename
Incorrect command:
git add CENDYN SANDESH HALTHOOR-25-11.txt
Error:
fatal: pathspec 'CENDYN' did not match any files
Solution:
git add "CENDYN SANDESH HALTHOOR-25-11.txt"
Explanation: PowerShell passes unquoted words as separate arguments.

Issue 2: Nothing added to commit
You executed:
git commit -m "CENDYN SANDESH HALTHOOR-25-11.txt file was updated on 26-11-2026 V12"
Git reported:
nothing added to commit but untracked files present
Reason: Git had no newly staged changes. Your DOCX file was untracked, and the TXT file had not been staged again.
Solution:
git add "CENDYN SANDESH HALTHOOR-25-11.txt"
git commit -m "Your updated commit message"

Issue 3: Change the previous commit message
You initially created:
CENDYN SANDESH HALTHOOR-25-11.txt file was updated on 26-11-2026
You wanted to change it to V12.

You correctly used:
git commit --amend -m "CENDYN SANDESH HALTHOOR-25-11.txt file was updated on 26-11-2026 V12"
This replaced the latest local commit message and created a new commit hash.

Important distinction:
Situation	Command
Latest commit not pushed	git commit --amend -m "New message"
Latest commit already pushed	Avoid amending unless you coordinate a history rewrite
New changes to commit	git add followed by git commit
In your recorded project, the amended V12 commit was subsequently pushed successfully. Pasted text(20261202-032718).txt

Issue 4: Modified and untracked files
Your Git status showed:
Changes not staged for commit:
    modified: CENDYN SANDESH HALTHOOR-25-11.txt

Untracked files:
    CENDYN SANDESH HALTHOOR-27-11.docx
Meaning:
- modified: Previously tracked file has changed.
- untracked: New file is not yet tracked by Git.
- staged: Changes are ready to be committed.
- committed: Changes have been saved in local history.
- pushed: Changes have been uploaded to GitHub.
Pasted text(20261202-032718).txt

Issue 5: Resolve a README conflict during an interactive rebase

This procedure records how the README conflict was diagnosed and resolved in this repository. Run every command from the repository folder in PowerShell:

cd C:\DEVOPS\SUPPORT-RESUME-VERSION

Step 1: Confirm the repository and rebase state
git status
git diff --name-only --diff-filter=U

The status should say that an interactive rebase is in progress and identify the unmerged file. In this incident, the unmerged file was README.md and the rebase was replaying commit 98abaf6 onto 96fd8fb. Run these checks in the same repository and close together in time: an older status output had named a DOCX, but the live status showed README.md as unmerged and the DOCX as untracked.

An untracked file is not a rebase conflict. Do not stage it while resolving README.md unless you separately intend to add it to Git.

Step 2: Inspect the conflict before editing
git diff --cc -- README.md
git ls-files -u

The combined diff shows the competing README changes. The index stages mean:
- Stage 1 is the common ancestor.
- Stage 2 is the current rebased/base side.
- Stage 3 is the commit being replayed.

During a rebase, do not assume that “ours” and “theirs” correspond to what you expected from a normal merge. Review the content from both sides before choosing what to keep:
git show :2:README.md
git show :3:README.md

The working file may already have been manually edited and have no literal conflict-marker lines, while Git still reports it as unmerged. Git considers the conflict resolved only after the finished file is staged.

Step 3: Handle a VS Code “file is newer” save warning

The warning means the editor buffer and the file saved on disk differ. Do not blindly choose Overwrite, because that can replace newer disk content with an older editor buffer.

Use VS Code Compare to review both versions. Copy any intended unsaved edits into the newer file, or close the stale editor without saving and reopen README.md from disk. In this incident, the editor snapshot differed only in spacing around the command list; the on-disk content was retained.

Step 4: Edit and validate README.md

Keep the intended content from both sides, remove any literal conflict markers (<<<<<<<, ======= and >>>>>>>) if present, and save the file. Check for whitespace errors:
git diff --check

In this incident, this check found trailing whitespace after the final command-list entry. Removing that whitespace made the check pass. A VS Code startup/bootstrap command is not a project Git command; omit it from a project command list unless there is a specific reason to document it.

Step 5: Stage only the resolved README
git add -- README.md
git status --short
git diff --name-only --diff-filter=U

Confirm README.md is staged and no longer appears in the unmerged-file list. Do not use git add . during conflict resolution: it can also stage unrelated files such as an untracked resume document.

Step 6: Continue the rebase
git rebase --continue

If Git opens an editor for the commit message, keep the existing message, save, and close the editor. In a non-interactive terminal, this command continues with the existing message:
git -c core.editor=true rebase --continue

Use git rebase --abort only when you intend to cancel the entire rebase and return to the pre-rebase branch state. Use git rebase --skip only when you intend to omit the commit currently being replayed; skipping can discard that commit's changes. Neither command is a routine conflict-resolution step.

Step 7: Verify the result
git status --short --branch
git status
git log -3 --oneline --graph --decorate
git diff --check

In this incident, Git reported that the rebase completed and created commit 1351183. The branch was one commit ahead of origin/main, and the DOCX remained untracked. This means the rebase succeeded; the local commit has not yet been pushed.

Review the commit and files before publishing. If you intend to publish the rebased commit, push it with:
git push origin main

Do not add the untracked DOCX unless you have reviewed it and decided it belongs in the repository. Resume files can contain personal information, so check repository visibility and contents before pushing.



7. Understanding Git architecture
Git four-stage workflow
1. Working Directory
   You create or edit your resume files.
   Example: TXT, PDF and DOCX
2. Staging Area
   git add .
   Selects changes for the next commit.
3. Local Repository
   git commit -m "Resume updated V14"
   Saves the selected snapshot in Git history.
4. Remote Repository
   git push origin main
   Publishes local commits to GitHub.
Important Git terminology
Term	Function
Repository	Project managed by Git
.git	Stores Git metadata and history
Working tree	Current project files
Staging area	Changes selected for commit
Commit	Saved snapshot
Branch	Independent development line
main	Primary branch
origin	Default remote repository name
HEAD	Current checked-out commit
Hash	Unique identifier of a commit
Push	Upload local commits
Pull	Fetch and integrate remote changes
Clone	Download a remote repository


8. Recommended project folder structure
You can organize your resume repository like this:
SUPPORT-RESUME-VERSION/
│
├── .git/
│
├── PDF/
│   ├── CENDYN-SANDESH-25-11.pdf
│   ├── CENDYN-SANDESH-26-11.pdf
│   └── CENDYN-SANDESH-27-11.pdf
│
├── TXT/
│   └── CENDYN-SANDESH-25-11.txt
│
├── DOCX/
│   └── CENDYN-SANDESH-27-11.docx
│
└── README.md
This is a suggested future structure, not the folder layout shown in your actual terminal output.


9. Git commands cheat sheet
Requirement	Command
Check Git version	git --version
Initialize repository	git init
Clone repository	git clone URL
Check status	git status
Check files	git ls-files
Add one file	git add "filename"
Add everything	git add .
Commit	git commit -m "message"
Change last message	git commit --amend -m "message"
View latest commit	git log -1 --oneline
View complete history	git log --oneline
Check remote	git remote -v
Push	git push origin main
Download remote updates	git pull origin main
Compare changes	git diff
View staged changes	git diff --cached
Unstage a file	git restore --staged "filename"
Discard unstaged changes	git restore "filename"
Warning: git restore can discard local modifications. Use it only when you intentionally want to discard those changes.


10. Daily SOP – Whenever you update your resume
This is the most important procedure to follow every time you update your resume.
Step 1 – Open the project
cd C:\DEVOPS\SUPPORT-RESUME-VERSION
Step 2 – Get the latest GitHub changes
git pull origin main
Step 3 – Update your resume
Edit your TXT, PDF or DOCX files.

Step 4 – Check changes
git status

Step 5 – Stage the updated file
For TXT:
git add "CENDYN SANDESH HALTHOOR-25-11.txt"
For DOCX:
git add "CENDYN SANDESH HALTHOOR-27-11.docx"
Or stage everything:
git add .
Step 6 – Commit with a meaningful version
git commit -m "Sandesh Halthoor resume updated on 02-12-2026 V15"
Step 7 – Push to GitHub
git push origin main
Step 8 – Final verification
git status
git log -5 --oneline
Your branch should be synchronized with GitHub, and your latest commit should appear in the history.


11. Important best practices
1. Always execute git status before committing.
2. Use meaningful commit messages with dates and version numbers.
3. Use quotation marks around filenames containing spaces.
4. Do not run git init repeatedly after cloning.
5. Never use git reset --hard unless you understand its consequences.
6. Always push after committing if you want the changes available on GitHub.
7. Keep backup copies of important resume versions.
8. Check repository visibility before pushing personal information. A public repository can expose your resume and contact details.
9. Avoid storing passwords, access tokens or private keys in Git.


12. Project completion checklist
Project verification
9/12 completed
[x] Git installed and configured
[x] GitHub repository cloned successfully
[x] Local repository verified
[x] PDF resume versions committed
[x] TXT resume versions committed
[x] V12 commit message amended successfully
[x] V13 commit pushed successfully
[x] V14 commit pushed successfully
[x] Remote origin verified
[ ] Final Git status checked
[ ] DOCX resume tracking reviewed
[ ] Repository visibility and privacy checked



13. Interview explanation – How to explain this project
You can use this explanation in a Git/GitHub interview:
I created a Git and GitHub version-control project to maintain my professional resume in multiple formats, including PDF, TXT and DOCX.

I cloned my remote GitHub repository into my Windows environment using PowerShell. I used Git commands such as git status, git add, git commit, git log, git remote and git push to manage different resume versions.

I maintained version history through meaningful commit messages, handled modified and untracked files, and used git commit --amend to correct a previous commit message before pushing.

Finally, I verified synchronization between my local repository and GitHub using git status and git log.

Final project result: Your recorded Git history confirms successful uploads of PDF versions V1–V3 and TXT versions V11–V14. Your V14 commit was successfully pushed to origin/main. Pasted text(20261202-032718).txt


You now have a reusable Git/GitHub SOP for maintaining your resume repository and demonstrating practical version-control skills in a DevOps interview.




COMMANDS USED IN THIS PROJECT
Id CommandLine                                                                                                                  -- -----------                                                                                                           
   1 try { . "c:\Users\Dell.DESKTOP-OEM7ACI\AppData\Local\Programs\Microsoft VS Code\8a14f0cc1b\resources\app\out\vs\workbench\c...
   2 git clone https://github.com/shalthoor/SUPPORT-RESUME-VERSION.                                                        
   3 git clone https://github.com/shalthoor/SUPPORT-RESUME-VERSION.git                                                      
   4 dir                                                                                                                    
   5 cd SUPPORT-RESUME-VERSION                                                                                              
   6 git init                                                                                                               
   7 git status                                                                                                             
   8 git add .                                                                                                             
   9 git commit -m "my initial resume format V1"                                                                           
  10 git push origin main                                                                                                   
  11 git status                                                                                                             
  12 git add                                                                                                                
  13 git add .                                                                                                              
  14 git commit -m "i have updated my rresume on 26/11/26 V2"                                                               
  15 git push origin main                                                                                                   
  16 git status                                                                                                             
  17 git add .                                                                                                              
  18 git commit -m "i have updated my resume on 27-11-2026 V3"                                                             
  19 git push origin main                                                                                                   
  20 git status                                                                                                             
  21 git add CENDYN SANDESH HALTHOOR-25-11.txt                                                                              
  22 git add "CENDYN SANDESH HALTHOOR-25-11.txt"                                                                            
  23 git commit -m "this is my resume in text format updated on 25-11-2026 V11"                                             
  24 git push origin main                                                                                                   
  25 git status                                                                                                             
  26 git add "CENDYN SANDESH HALTHOOR-25-11.txt"                                                                            
  27 git commit -m "CENDYN SANDESH HALTHOOR-25-11.txt file was updated on 26-11-2026"                                       
  28 git commit -m "CENDYN SANDESH HALTHOOR-25-11.txt file was updated on 26-11-2026 V12"                                  
  29 git commit --amend -m "CENDYN SANDESH HALTHOOR-25-11.txt file was updated on 26-11-2026 V12"                           
  30 git log -1 --oneline                                                                                                   
  31 git push origin main                                                                                                 
  32 git status                                                                                                             
  33 git add "CENDYN SANDESH HALTHOOR-25-11.txt"                                                                            
  34 git commit -m "CENDYN SANDESH HALTHOOR-25-11.txt file was updated on 27-11-2026 V13"                                   
  35 git log -1 --oneline                                                                                                   
  36 git status                                                                                                             
  37 git push origin main                                                                                                  
  38 git status                                                                                                             
  39 git add "CENDYN SANDESH HALTHOOR-25-11.txt"                                                                           
  40 git commit -m "CENDYN SANDESH HALTHOOR-25-11.txt file was updated for git repo on 01-12-2026 V14"                      
  41 git log -1 --oneline                                                                                                   
  42 git push origin main                                                                                                   
  43 git status                                                                                                             
  44 git add "README.md"
