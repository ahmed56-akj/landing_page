# Fluxr — SaaS Landing Page

A production-ready SaaS landing page with dark luxury aesthetic, smooth animations, and complete Vercel deployment setup.

---

## 🚀 Deploy to Vercel (3 ways)

### Option 1 — Vercel CLI (Recommended)

```bash
# 1. Install Vercel CLI globally
npm install -g vercel

# 2. Login to your Vercel account
vercel login

# 3. Go to the project folder
cd fluxr-landing

# 4. Deploy (follow prompts)
vercel

# 5. Deploy to production
vercel --prod
```

---

### Option 2 — GitHub + Vercel Dashboard (Auto-deploy)

1. Push this folder to a GitHub repository:
   ```bash
   git init
   git add .
   git commit -m "initial commit"
   git remote add origin https://github.com/YOUR_USERNAME/fluxr-landing.git
   git push -u origin main
   ```

2. Go to [vercel.com/new](https://vercel.com/new)

3. Click **"Import Git Repository"** → select your repo

4. Vercel auto-detects the config from `vercel.json`

5. Click **"Deploy"** — done! 🎉

Every future `git push` to `main` will trigger an automatic redeploy.

---

### Option 3 — Drag & Drop

1. Go to [vercel.com/new](https://vercel.com/new)
2. Drag and drop the entire `fluxr-landing/` folder onto the page
3. Click Deploy

---

## 📁 Project Structure

```
fluxr-landing/
├── index.html      ← Main landing page (HTML/CSS/JS)
├── vercel.json     ← Vercel deployment config
└── README.md       ← This file
```

---

## ⚙️ Vercel Config Explained (`vercel.json`)

| Setting | Value | Purpose |
|---|---|---|
| `version` | `2` | Vercel platform version |
| `builds` | `@vercel/static` | Serves static HTML/CSS/JS |
| `routes` | `(.*)` | Handles all URL paths |
| `headers` | Security headers | XSS, clickjacking protection |
| `Cache-Control` | Immutable for assets | Fast CDN caching |

---

## 🌐 Custom Domain (Optional)

After deploying:
1. Open your project on [vercel.com/dashboard](https://vercel.com/dashboard)
2. Go to **Settings → Domains**
3. Add your domain (e.g. `fluxr.io`)
4. Update your DNS with the provided records

---

## ✏️ Customization

| What | Where in `index.html` |
|---|---|
| Brand name | Search `FLUXR` / `Fluxr` |
| Hero headline | `<h1>` in `.hero` section |
| Pricing numbers | `.plan-price` elements |
| Features | `.feature-card` blocks |
| Testimonials | `.testi-card` blocks |
| Colors | `:root` CSS variables |
| Accent color | `--accent: #e8ff47` |

---

## 🔒 Security Headers (Included)

- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `X-XSS-Protection: 1; mode=block`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy` — restricts camera/mic/geolocation

---

Built with plain HTML, CSS, and vanilla JS. Zero dependencies. Zero build step.
