# Suneth Migara — Personal Cybersecurity Portfolio Website

A professional personal portfolio website for **Suneth Migara**, Cybersecurity Analyst, Penetration Tester, and SOC Specialist.

## 🚀 Hosting on GitHub Pages

### Step 1 — Create the Repository
1. Go to [github.com](https://github.com) and create a **new repository** named exactly:
   ```
   hmsmigara.github.io
   ```
   *(Replace `hmsmigara` with your exact GitHub username)*
2. Set it to **Public**
3. Do **not** initialise with README (you already have one)

### Step 2 — Upload the Files
1. Click **"uploading an existing file"** in the new repo
2. Drag and drop `index.html` and `README.md`
3. Commit the files

### Step 3 — Enable GitHub Pages
1. Go to **Settings → Pages**
2. Under **Source**, select **"Deploy from a branch"**
3. Choose **`main`** branch → **`/ (root)`** folder
4. Click **Save**

### Step 4 — Access Your Site
Your site will be live at:
```
https://hmsmigara.github.io
```
*(It may take 1–2 minutes to propagate)*

---

## ✏️ Customisation

To update content, simply edit `index.html`:
- **Hero bio:** Search for `hero-bio` class
- **Social links:** Update the `href` values in the hero socials section
- **Skills:** Adjust the `data-w` attribute (percentage) on each `.skill-fill` element
- **Contact info:** Update the email and phone in the contact section

---

## 📄 Structure

```
/
├── index.html      ← Single-file website (all CSS, JS, and photo embedded)
└── README.md       ← This file
```

The entire site is a **single self-contained HTML file** — no dependencies, no build process, no CDN required.
