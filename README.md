# Mr. Ashraf's CS Portal — Deployment Guide

Cambridge IGCSE Computer Science 0478 · AI-Powered Practice Platform

---

## What You'll End Up With

A **permanent website URL** (e.g. `https://mrashraf-cs.netlify.app`) that your students
can open from any phone, tablet, or computer — no installation required.

---

## What You Need Before Starting

- A computer with internet access
- An email address (for creating free accounts)
- The project files (the folder you downloaded)
- About **15 minutes**

You do NOT need to know how to code. Every step is clicking and copy-pasting.

---

## STEP 1 — Create a Free GitHub Account

GitHub is where your project files will be stored online.

1. Go to **https://github.com**
2. Click **"Sign up"** (top right)
3. Enter your email, create a password, choose a username (e.g. `mrashraf-cs`)
4. Verify your email address
5. On the welcome page, click **"Skip personalization"** at the bottom

---

## STEP 2 — Install GitHub Desktop (Easy File Upload Tool)

GitHub Desktop lets you upload files without using the command line.

1. Go to **https://desktop.github.com**
2. Click **"Download for macOS"** or **"Download for Windows"**
3. Install it and sign in with the GitHub account you just created

---

## STEP 3 — Create a New Repository on GitHub

A "repository" is just a folder stored on GitHub.

1. Open **GitHub Desktop**
2. Click **File → New Repository**
3. Fill in:
   - **Name:** `mrashraf-cs-portal`
   - **Local Path:** Choose a folder on your Desktop
   - Leave everything else as default
4. Click **"Create Repository"**

---

## STEP 4 — Add Your Project Files

1. Open the repository folder on your computer
   - In GitHub Desktop: click **"Show in Finder"** (Mac) or **"Show in Explorer"** (Windows)
2. Copy ALL the project files into this folder:
   ```
   📁 mrashraf-cs-portal/
   ├── 📄 package.json
   ├── 📄 vite.config.js
   ├── 📄 index.html
   ├── 📄 netlify.toml
   └── 📁 src/
       ├── 📄 main.jsx
       ├── 📄 index.css
       └── 📄 App.jsx
   ```
3. Go back to **GitHub Desktop** — you'll see all the files listed as changes
4. At the bottom left, type a message in the **Summary** box: `Initial upload`
5. Click **"Commit to main"**
6. Click **"Publish repository"** (blue button, top right)
7. Make sure **"Keep this code private"** is UNCHECKED (Netlify needs to read it)
8. Click **"Publish Repository"**

Your files are now on GitHub! ✅

---

## STEP 5 — Create a Free Netlify Account

Netlify is the hosting service that turns your files into a live website.

1. Go to **https://netlify.com**
2. Click **"Sign up"**
3. Choose **"Sign up with GitHub"** — this links the two accounts automatically
4. Authorize Netlify to access your GitHub

---

## STEP 6 — Deploy Your Site on Netlify

1. After signing in, you'll see your Netlify dashboard
2. Click **"Add new site"** → **"Import an existing project"**
3. Click **"Deploy with GitHub"**
4. Find and click **"mrashraf-cs-portal"** in the list
5. Netlify will auto-detect the settings. Verify they look like this:
   - **Build command:** `npm run build`
   - **Publish directory:** `dist`
6. Click **"Deploy mrashraf-cs-portal"**

Netlify will now build and deploy your site. This takes about **1–2 minutes**.

---

## STEP 7 — Get Your Website URL

1. After deployment, Netlify gives you a URL like:
   `https://amazing-wilson-3f4a2b.netlify.app`
2. Click **"Domain settings"** to rename it to something nicer:
   - Click **"Options"** → **"Edit site name"**
   - Type: `mrashraf-cs` (or any name you like)
   - Your URL becomes: `https://mrashraf-cs.netlify.app`
3. Share this URL with your students! 🎉

---

## STEP 8 — Add Your Anthropic API Key (Required for AI Marking)

The AI marking feature needs an API key from Anthropic. Without it, written
questions show a "connection error" message.

### Get your API key:
1. Go to **https://console.anthropic.com**
2. Sign up for a free account
3. Click **"API Keys"** in the left sidebar
4. Click **"Create Key"**, name it `cs-portal`
5. Copy the key (starts with `sk-ant-...`) — **save it somewhere safe**

### Add it to Netlify:
1. In your Netlify dashboard, go to your site
2. Click **"Site configuration"** → **"Environment variables"**
3. Click **"Add a variable"**
4. Set:
   - **Key:** `VITE_ANTHROPIC_API_KEY`
   - **Value:** paste your `sk-ant-...` key
5. Click **"Save"**
6. Go to **"Deploys"** tab → click **"Trigger deploy"** → **"Deploy site"**

> **Note:** Anthropic gives $5 free credit when you sign up, which is enough
> for hundreds of student answers. After that, usage is very cheap
> (roughly $0.003 per answer).

---

## STEP 9 — Update App.jsx to Use the Environment Variable

Currently the API key is called directly. For production security, update the
fetch call in `src/App.jsx`.

Find this line (around line 840):
```js
body: JSON.stringify({ model:"claude-sonnet-4-20250514", ...
```

The full fetch call starts with:
```js
const res = await fetch("https://api.anthropic.com/v1/messages", {
  method:"POST",
  headers:{"Content-Type":"application/json"},
```

Add the API key header — replace the headers object with:
```js
headers: {
  "Content-Type": "application/json",
  "x-api-key": import.meta.env.VITE_ANTHROPIC_API_KEY,
  "anthropic-version": "2023-06-01",
  "anthropic-dangerous-direct-browser-access": "true",
},
```

Save the file, then in GitHub Desktop:
1. You'll see the change listed
2. Summary: `Add API key header`
3. Click **"Commit to main"**
4. Click **"Push origin"**

Netlify will automatically redeploy in about 1 minute. ✅

---

## Admin Login Details

| Field | Value |
|-------|-------|
| Admin email | `admin@mrashraf.edu` |
| Admin password | `ashraf0478` |

> **To change the admin password:** Log in as admin → go to the **Settings** tab →
> enter your current password and choose a new one.

---

## How Students Use the Site

1. Student opens the URL on any device
2. Clicks **"Register"** → enters name, email, and password
3. Gets a 6-digit activation code (shown on screen — in future you can connect
   a real email service like SendGrid to send it automatically)
4. Enters the code to activate their account
5. Logs in and starts practising

---

## Making Updates to the Site

If you want to change questions, add new content, or fix anything:

1. Edit the files on your computer
2. Open GitHub Desktop
3. Type a summary (e.g. `Add new questions`)
4. Click **"Commit to main"** then **"Push origin"**
5. Netlify automatically rebuilds and updates the live site within ~1 minute

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Build fails on Netlify | Check that all 7 files are in the correct folders |
| AI marking shows "connection error" | API key not set — see Step 8 |
| Students can't register | The site is live but storage is per-browser in demo mode; Step 8 fixes persistence |
| Blank page after deploy | Check build logs in Netlify → "Deploys" tab for error details |
| Forgot admin password | Default is `ashraf0478` — or redeploy with updated `DEFAULT_ADMIN_HASH` |

---

## Project File Structure (Reference)

```
mrashraf-cs-portal/
│
├── index.html          ← Browser entry point (don't edit)
├── package.json        ← Project dependencies (don't edit)
├── vite.config.js      ← Build configuration (don't edit)
├── netlify.toml        ← Netlify deployment rules (don't edit)
│
└── src/
    ├── main.jsx        ← React startup file (don't edit)
    ├── index.css       ← Global styles (don't edit)
    └── App.jsx         ← ALL platform code, questions, and logic
                          (this is the file to edit for content changes)
```

---

## Need Help?

If anything goes wrong, the most common fixes are:
1. Make sure ALL 7 files are present before uploading to GitHub
2. Make sure the `src/` folder structure is correct
3. Re-trigger the deploy from Netlify's dashboard

Good luck, Mr. Ashraf! 🎓
