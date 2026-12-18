# Blue Ocean Finance: DSCR Client Portal (Otto Investment Group)

An interactive DSCR calculator behind a passcode screen, built to run on GitHub Pages.

## Files

- `index.html`: the calculator and login screen
- `make-passcode.html`: a helper page that creates your passcode line (you do not need to upload this, but it is harmless if you do)
- `README.md`: this guide

## Setup, step by step

1. **Pick a passcode.** Open `make-passcode.html` in your browser (double click it). Type the passcode you want Otto to use, at least 10 characters. Click "Create the line" and copy the line it shows. It looks like `const PASS_HASH='3f9a...';`
2. **Put the line in index.html.** Open `index.html` in a text editor (Notepad, TextEdit in plain text mode, or VS Code). Search for `const PASS_HASH='';` and replace that whole line with the one you copied. Save.
3. **Create the repository.** On github.com, click New repository. Name it something like `otto-dscr`. Choose Private if your GitHub plan allows Pages on private repos, otherwise Public. Click Create repository.
4. **Upload.** Click "uploading an existing file", drag in `index.html` (and `README.md` if you like), then click Commit changes.
5. **Turn on Pages.** Go to Settings, then Pages. Under Build and deployment, set Source to "Deploy from a branch", Branch to `main`, folder `/ (root)`. Click Save.
6. **Get the link.** After a minute or two, the Pages screen shows the address, for example `https://your-username.github.io/otto-dscr/`. Open it and test your passcode.
7. **Send it to Otto.** Send the link and the passcode in two separate messages (for example, the link by email and the passcode by text).

## Changing the passcode

Repeat steps 1 and 2, then upload the new `index.html` over the old one (Add file, Upload files, Commit). Anyone already logged in is logged out when they close the browser tab.

## How it behaves for the client

- The passcode screen appears first. After a correct entry they stay logged in until they close the tab or click Log out.
- Every field they edit is outlined in hot pink. Their entries are saved in their own browser, so the numbers are still there when they come back on the same device.
- "Email this deal to Neb" opens their email app with a filled-in summary addressed to neb@blueoceanfc.com. "Copy deal summary" copies the same text.

## What the passcode does and does not protect

GitHub Pages only serves static files, so the passcode check runs in the visitor's browser. It keeps casual visitors and search engines out, but someone technical who opens the page source can read everything on the page, including the sample figures and the $440,000 starting liquidity. Do not put account numbers, tax IDs or anything confidential in this file. Entries the client types stay in their browser and are not sent to GitHub or to Blue Ocean unless they use the email button.

For true per-user logins (each person has an account, entries stored centrally), the page would need a login service such as Supabase, Firebase Authentication or Netlify Identity.
