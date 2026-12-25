# Day 01 — Command Notes

## 1. PowerShell Commands

| Command | Description |
|---|---|
| `cd` | Change current directory |
| `Get-Content` | Read file contents |
| `New-Item` | Create files or directories |
| `tree` | Display directory structure |
| `Get-Item` | Get file or directory information |
| `Remove-Item` | Delete files or directories |
| `Format-List` | Display properties in list format |
| `Resolve-DnsName` | Query DNS records |
| `Test-NetConnection` | Test network connectivity |

### Examples

```powershell
# Enter project directory
cd W:\code\WhaleMarket-Learning

# Read README
Get-Content .\README.md

# Create directories
New-Item -ItemType Directory -Force -Path docs, daily-record, learning-notes

# Display project structure
tree . /F /A

# Test GitHub connection
Test-NetConnection github.com -Port 443
```

## 2. VS Code Commands

| Command | Description |
|---|---|
| `code .` | Open current directory in VS Code |
| `code README.md` | Open README.md |
| `code -n .` | Open current directory in a new window |
| `code --help` | Display command help |

### Important Concept

- `code` launches Visual Studio Code.
- `.` represents the current working directory.

## 3. Git Commands

| Command | Description |
|---|---|
| `git status` | Check repository status |
| `git diff` | Show unstaged changes |
| `git diff --check` | Check whitespace errors |
| `git add` | Stage changes |
| `git commit` | Create a local commit |
| `git log` | View commit history |
| `git push` | Upload commits to remote repository |
| `git ls-remote` | View remote repository references |
| `git config` | View or modify Git configuration |

### Git Workflow

```powershell
# 1. Check repository status
git status

# 2. Review modifications
git diff -- README.md

# 3. Check whitespace
git diff --check

# 4. Stage changes
git add README.md

# 5. Create a commit
git commit -m "docs: improve project README"

# 6. Upload to GitHub
git push
```

## 4. Network Troubleshooting Commands

| Command | Description |
|---|---|
| `curl.exe -I https://github.com` | Check HTTPS response |
| `Test-NetConnection github.com -Port 443` | Test TCP connection |
| `Resolve-DnsName github.com` | Check DNS resolution |
| `git ls-remote` | Test remote repository access |
| `git push --verbose` | Display detailed push information |

## 5. Important Git Concepts

| Concept | Meaning |
|---|---|
| Working Directory | Local files being edited |
| Staging Area | Changes prepared for committing |
| Local Repository | Local Git history |
| Remote Repository | Repository hosted on GitHub |
| Commit | A recorded version of changes |
| Push | Upload local commits |
| Branch | An independent development line |

### Git Workflow

Working Directory → Staging Area → Local Repository → Remote Repository

## 6. Learning Summary

Today I learned:

- How to navigate directories using PowerShell.
- How to inspect and create project files and directories.
- How to open projects using VS Code from the terminal.
- How to inspect changes using Git.
- How to stage, commit, and push changes.
- How to troubleshoot basic GitHub network connectivity.

## 7. Next Learning Goals

- Understand Git branches.
- Learn `git pull` and `git fetch`.
- Understand the difference between `git merge` and `git rebase`.
- Learn how to manage project documentation.
- Start analyzing the WhaleMarket requirements.