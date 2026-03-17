# My Blog

A personal blog built with [Zola](https://www.getzola.org/) and deployed on [Cloudflare Pages](https://pages.cloudflare.com/) (free tier).

**Features:** retro/playful design · dark mode · tags · about page · syntax highlighting

---

## Local Development

### 1. Install Zola

**macOS**
```bash
brew install zola
```

**Linux**
```bash
ZOLA_VERSION="0.19.2"
curl -sL "https://github.com/getzola/zola/releases/download/v${ZOLA_VERSION}/zola-v${ZOLA_VERSION}-x86_64-unknown-linux-gnu.tar.gz" \
  | tar xz -C /usr/local/bin
```

**Windows**
Download the binary from [github.com/getzola/zola/releases](https://github.com/getzola/zola/releases) and add it to your PATH.

### 2. Run locally

```bash
zola serve
```

Visit [http://127.0.0.1:1111](http://127.0.0.1:1111). The site hot-reloads on file changes.

### 3. Build

```bash
zola build
# output is in ./public/
```

---

## Writing Posts

Create a new file in `content/posts/`:

```bash
# content/posts/my-new-post.md
```

Every post needs front matter at the top:

```toml
+++
title = "My New Post"
date = 2024-04-01
description = "A short description shown in the post list."
[taxonomies]
tags = ["tech", "personal"]
+++

Your content here in Markdown...
```

- **`title`** — shown in the post card and page `<title>`
- **`date`** — used for sorting (newest first)
- **`description`** — shown as excerpt in the post list
- **`tags`** — one or more tags; must be lowercase, hyphenated

---

## Customising the Blog

### Change the blog name, author & tagline

Edit `config.toml`:

```toml
title = "My Blog"          # shown in header & <title>
description = "..."        # meta description

[extra]
author = "Your Name"
tagline = "bits, pixels & thoughts"
```

### Update the About page

Edit `content/about.md` — plain Markdown, no special front matter needed beyond `title`.

### Change the accent colour

Edit `static/css/style.css` and update the `--accent` variable in `:root`:

```css
:root {
  --accent: #e85d34;  /* ← change this */
}
[data-theme="dark"] {
  --accent: #ff6b3d;  /* ← and this for dark mode */
}
```

---

## Deploying to Cloudflare Pages

### Option A — Git integration (recommended)

1. Push this repo to GitHub.
2. Go to [Cloudflare Dashboard](https://dash.cloudflare.com/) → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Select your repo.
4. Set the build settings:
   - **Framework preset:** None
   - **Build command:** `zola build`
   - **Build output directory:** `public`
   - **Environment variable:** `ZOLA_VERSION` = `0.19.2`
5. Click **Save and Deploy**.

Every push to `main` will automatically redeploy.

### Option B — GitHub Actions (included)

The workflow at `.github/workflows/deploy.yml` runs on every push to `main`.

Add these secrets to your GitHub repo (**Settings → Secrets → Actions**):

| Secret | Where to find it |
|--------|-----------------|
| `CLOUDFLARE_API_TOKEN` | Cloudflare Dashboard → My Profile → API Tokens → Create Token (use the "Edit Cloudflare Workers" template) |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare Dashboard → Workers & Pages → right sidebar |

Update `projectName` in the workflow file to match your Cloudflare Pages project name.

### Custom domain (optional)

In Cloudflare Pages → your project → **Custom domains** → add your domain. DNS is configured automatically if the domain is on Cloudflare.

Then update `base_url` in `config.toml`:

```toml
base_url = "https://yourdomain.com"
```

---

## Project Structure

```
.
├── config.toml                  # Site config
├── content/
│   ├── about.md                 # About page
│   ├── posts/
│   │   ├── _index.md            # Posts section config
│   │   ├── hello-world.md       # Sample post
│   │   └── why-zola.md          # Sample post
│   └── tags/
│       └── _index.md            # Tags section config
├── templates/
│   ├── base.html                # Shared layout (header, footer)
│   ├── index.html               # Home page
│   ├── page.html                # Static pages (about, etc.)
│   ├── post.html                # Individual blog post
│   └── tags/
│       ├── list.html            # All tags page
│       └── single.html          # Single tag page
├── static/
│   ├── css/style.css            # All styles
│   └── js/theme.js              # Dark mode toggle
├── wrangler.toml                # Cloudflare config
└── .github/workflows/deploy.yml # CI/CD pipeline
```
