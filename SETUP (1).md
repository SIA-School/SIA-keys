# S.I.A. School Keys: setup on GitHub only

- **Viewing:** anyone with the link sees the keys. No sign-in.
- **Editing:** inside the app, with an **editor password** that you create in GitHub.
- All the keys are saved in the file `keys.json` in your repository. Your 153 keys from buildings 10, 12, 25A and 25B are already in it.

## Step 1: Make the repository public
GitHub Pages is free only for public repositories.
github.com/Hanin278/School-keys → **Settings** → scroll to the bottom (**Danger Zone**) → **Change visibility** → **Public**.
(If it's already public, skip this.)

## Step 2: Upload the 3 files
In the repository: **Add file → Upload files** → drag in `index.html`, `logo.jpg` and `keys.json` → click **Commit changes**.

## Step 3: Turn on GitHub Pages
**Settings → Pages** → under "Build and deployment", Source: **Deploy from a branch** → Branch: **main** and **/(root)** → **Save**.
Wait 1–2 minutes and refresh. The link appears at the top: **https://hanin278.github.io/School-keys/**
Open it. You should see all the keys.

## Step 4: Create the editor password
1. Click your profile picture (top right) → **Settings**.
2. Left menu, at the very bottom: **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
3. Fill in:
   - Token name: `School keys editor`
   - Expiration: **Custom** → pick a date about a year from now
   - Repository access: **Only select repositories** → choose **School-keys**
   - Permissions → Repository permissions → **Contents** → **Read and write**
4. Click **Generate token**, then **copy** it. It starts with `github_pat_`.
   Save it somewhere safe (for example in your phone's notes or password manager). GitHub shows it only once.

## Step 5: Sign in as editor
Open the link → **Editor sign-in** → type your name and paste the editor password → **Sign in**.
Each phone or laptop only needs this once.
Give the password privately to the people who may edit.

## Good to know
- After someone edits, viewers see the change within about 1 minute (refresh the page).
- To stop everyone's editing (for example if the password is shared too widely): delete the token in GitHub (Step 4 menu) and make a new one.
- The password expires on the date you chose. Make a new one before then.
- Every change is saved in the repository history with the editor's name, so you can always see who changed what.
- Buildings 6 and 15: open their tab → **Import Excel** when their sheets are ready.
- On phones: **Share → Add to Home Screen** for an app icon with the school logo.
