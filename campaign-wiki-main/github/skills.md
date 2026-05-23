# GitHub Skills — campaign-wiki

Reference for common git operations on this repository.

**Repository:** `https://github.com/ebowen2024/campaign-wiki.git`
**Local path:** `C:/Users/edb19/iCloudDrive/iCloud~md~obsidian/Obsidian/campaign-wiki`
**Branch:** `main`
**Visibility:** Private
**Authentication:** HTTPS — credentials stored via Git Credential Manager

All commands below can be run in PowerShell or Git Bash. The `-C` flag targets the repo without needing to `cd` into it first.

---

## Check status

See what files have changed locally and whether the branch is ahead/behind origin:

```powershell
git -C "C:/Users/edb19/iCloudDrive/iCloud~md~obsidian/Obsidian/campaign-wiki" status
```

---

## Save changes (commit)

Stage all changed files and commit with a message:

```powershell
git -C "C:/Users/edb19/iCloudDrive/iCloud~md~obsidian/Obsidian/campaign-wiki" add .
git -C "C:/Users/edb19/iCloudDrive/iCloud~md~obsidian/Obsidian/campaign-wiki" commit -m "your message here"
```

To stage specific files only:

```powershell
git -C "C:/Users/edb19/iCloudDrive/iCloud~md~obsidian/Obsidian/campaign-wiki" add wiki/sources/some-source.md
```

---

## Push to GitHub

Upload committed changes to the remote:

```powershell
git -C "C:/Users/edb19/iCloudDrive/iCloud~md~obsidian/Obsidian/campaign-wiki" push
```

First push after a new local branch:

```powershell
git -C "C:/Users/edb19/iCloudDrive/iCloud~md~obsidian/Obsidian/campaign-wiki" push -u origin main
```

---

## Check for remote changes

Fetch and compare without changing local files:

```powershell
git -C "C:/Users/edb19/iCloudDrive/iCloud~md~obsidian/Obsidian/campaign-wiki" fetch origin
git -C "C:/Users/edb19/iCloudDrive/iCloud~md~obsidian/Obsidian/campaign-wiki" status
```

---

## Pull remote changes

Download and merge changes from GitHub into the local branch:

```powershell
git -C "C:/Users/edb19/iCloudDrive/iCloud~md~obsidian/Obsidian/campaign-wiki" pull
```

---

## View commit history

Show recent commits:

```powershell
git -C "C:/Users/edb19/iCloudDrive/iCloud~md~obsidian/Obsidian/campaign-wiki" log --oneline -10
```

---

## Update credentials (token rotated or GCM re-auth needed)

If using Git Credential Manager, delete the stored credential and re-authenticate:

1. Open: Control Panel → Credential Manager → Windows Credentials
2. Find and delete the entry for `git:https://github.com`
3. Run any git command (e.g. `git push`) — GCM will prompt for a fresh browser login

If using a PAT directly in the remote URL:

```powershell
git -C "C:/Users/edb19/iCloudDrive/iCloud~md~obsidian/Obsidian/campaign-wiki" remote set-url origin https://<NEW_TOKEN>@github.com/ebowen2024/campaign-wiki.git
```

Verify:

```powershell
git -C "C:/Users/edb19/iCloudDrive/iCloud~md~obsidian/Obsidian/campaign-wiki" remote -v
```

---

## Test the connection

```powershell
git -C "C:/Users/edb19/iCloudDrive/iCloud~md~obsidian/Obsidian/campaign-wiki" ls-remote origin
```

Returns the remote HEAD and branch refs if authentication is working.

---

## Typical backup workflow

Run after a wiki session to back up all changes:

```powershell
git -C "C:/Users/edb19/iCloudDrive/iCloud~md~obsidian/Obsidian/campaign-wiki" add .
git -C "C:/Users/edb19/iCloudDrive/iCloud~md~obsidian/Obsidian/campaign-wiki" commit -m "[YYYY-MM-DD] session backup"
git -C "C:/Users/edb19/iCloudDrive/iCloud~md~obsidian/Obsidian/campaign-wiki" push
```
