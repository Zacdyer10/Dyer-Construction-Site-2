# Dyer Construction Group — Website Setup

## What's in this folder

```
dyer-site/
├── index.html          ← Your main website
├── netlify.toml        ← Netlify configuration
├── admin/
│   ├── index.html      ← CMS login panel (yoursite.com/admin)
│   └── config.yml      ← CMS field definitions
├── _data/
│   ├── general.json    ← Phone, email, hero text
│   └── portfolio/      ← One JSON file per project
│       └── manifest.json
└── images/
    └── uploads/        ← Photo uploads go here
```

---

## Step 1 — Create a GitHub account (free)
Go to https://github.com and sign up if you don't have one.

## Step 2 — Upload this folder to GitHub
1. Go to https://github.com/new
2. Name it `dyer-construction-site`, click **Create repository**
3. Click **uploading an existing file**
4. Drag the entire contents of this folder into the browser
5. Click **Commit changes**

## Step 3 — Deploy to Netlify (free)
1. Go to https://netlify.com and sign up with your GitHub account
2. Click **Add new site → Import an existing project**
3. Choose **GitHub** and select `dyer-construction-site`
4. Leave all settings as-is, click **Deploy site**
5. Your site will be live at a random URL like `amazing-jones-123.netlify.app`

## Step 4 — Enable the CMS login system
1. In Netlify, go to **Site configuration → Identity**
2. Click **Enable Identity**
3. Under **Registration**, choose **Invite only**
4. Scroll to **Services → Git Gateway**, click **Enable Git Gateway**
5. Go to **Identity → Invite users**, enter your email
6. Check your email and accept the invite — set a password

## Step 5 — Connect your Squarespace domain
1. In Netlify, go to **Domain management → Add custom domain**
2. Type in `dyerconstructiongroup.com`
3. Netlify will show you DNS records to add
4. Log into Squarespace → **Settings → Domains → [your domain] → DNS Settings**
5. Add the records Netlify gives you
6. Wait up to 24 hours — your domain will point to Netlify

---

## How to add portfolio photos

1. Go to `yoursite.com/admin`
2. Log in with your email and password
3. Click **Portfolio Projects → New Portfolio Project**
4. Fill in the project name, upload a photo, pick a category
5. Click **Publish** — the photo appears on your site within seconds

## How to edit phone/email/text

1. Go to `yoursite.com/admin`
2. Click **Site Settings → General Info**
3. Edit whatever you want and click **Save**

---

## Need help?
The site is built with plain HTML — no complicated framework.
If you ever need changes, just reach out to whoever built this.
