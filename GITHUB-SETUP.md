# Getting this folder into GitHub for Claude cloud sessions

Git is already initialised here on branch `main` with one commit. Only these steps remain, and each needs your own login.

## 1. Create a free GitHub account (skip if you have one)
https://github.com/signup

## 2. Create an empty private repository
1. Go to https://github.com/new
2. Repository name: `claude-working`
3. Visibility: **Private**
4. Leave "Add a README", ".gitignore" and "license" unticked (the folder already has files)
5. Click **Create repository**

## 3. Push this folder (run in PowerShell from this folder)
Replace `YOUR-USERNAME` with your GitHub username.

```powershell
git remote add origin https://github.com/YOUR-USERNAME/claude-working.git
```

```powershell
git push -u origin main
```

Git for Windows opens a browser sign-in the first time. Sign in with your GitHub account; the token is stored by Windows Credential Manager.

## 4. Install the Claude GitHub App on the repo
1. Go to https://github.com/apps/claude
2. Click **Install**, choose your account, select **Only select repositories** and pick `claude-working`
3. Approve

## 5. Finish the "Add cloud environment" dialog in the Claude desktop app
- Name: `claude-working`
- Network access: leave **Limited** with package managers on
- Setup script and environment variables: leave empty
- Click **Add environment**

## 6. Start a session from your phone
Open the Claude mobile app (or https://claude.ai/code in the phone browser), choose the `claude-working` repository and the environment above, and type your task. The session runs in the cloud and keeps going when the phone locks.

## Notes
- Anything not committed and pushed is invisible to cloud sessions. After editing files here, run `git add -A`, `git commit -m "update"`, `git push`, or ask Claude in a local session to do it.
- `.gitignore` already excludes `.env` files, anything named credential, secret or token, key files and OneDrive noise. Keep real credentials out of this folder regardless.
- Skills installed only on this PC (plugins under your user profile) are not automatically present in the cloud. Account-level skills from claude.ai are.
