# Jeff Picazio — personal website

A single-page Hugo site for [askjeffp.com](https://askjeffp.com/). It is meant to replace the current Squarespace placeholder with a free, static site you can preview locally and later publish on GitHub Pages.

This repository was scaffolded locally. Nothing has been pushed, deployed, or pointed at DNS yet.

The layout is a small custom theme (not PaperMod or hugo-theme-terminal) so the navy/charcoal palette, typography, and sections stay easy to control without a third-party submodule.

All page copy lives in [`data/profile.yaml`](data/profile.yaml). Edit that file rather than the templates.

## Requirements (Linux Mint)

Use the official **Hugo extended** release. The `apt` package is often several versions behind and may not match the GitHub Actions workflow.

```bash
# Current pinned version (also set in .github/workflows/hugo.yml)
HUGO_VERSION=0.171.0

# Option A: .deb (easiest on Linux Mint / Ubuntu)
curl -fsSL -O "https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_extended_${HUGO_VERSION}_linux-amd64.deb"
sudo dpkg -i "hugo_extended_${HUGO_VERSION}_linux-amd64.deb"
hugo version

# Option B: tarball into ~/.local/bin (no root required)
mkdir -p "$HOME/.local/bin" /tmp/hugo-extract
curl -fsSL -o /tmp/hugo.tgz \
  "https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_extended_${HUGO_VERSION}_linux-amd64.tar.gz"
tar -C /tmp/hugo-extract -xf /tmp/hugo.tgz
install -m 0755 /tmp/hugo-extract/hugo "$HOME/.local/bin/hugo"
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
hugo version
```

Confirm the version string reports `v0.171.0` (or newer, if you intentionally upgrade both locally and in the workflow).

Git is only needed when you are ready to put the site in a GitHub repository.

## Preview locally

From this directory:

```bash
cd /path/to/website
hugo server
```

Hugo will print a local URL, usually `http://localhost:1313/`. The server reloads when you change `data/profile.yaml`, the layouts, or the CSS.

Useful flags:

```bash
hugo server --bind 127.0.0.1 --port 1313 --disableFastRender
```

## Build

```bash
hugo --minify
```

The static site is written to `public/`. That directory is gitignored; Hugo recreates it on every build. To inspect the output without Hugo's dev server:

```bash
python3 -m http.server 8080 --directory public
# then open http://localhost:8080/
```

`baseURL` is set to `https://askjeffp.com/` in `hugo.yaml`, so canonical links, Open Graph tags, and absolute URLs in the built files point at the production domain even when you are previewing locally. That is expected.

## Project layout

```
.
├── .github/workflows/hugo.yml   # GitHub Pages build and deploy (not used until you push)
├── archetypes/                  # leftover Hugo default; unused
├── assets/css/main.css          # site styles, fingerprinted at build time
├── content/_index.md            # home page (title only; copy is in data/)
├── data/profile.yaml            # all visible content
├── hugo.yaml                    # site config, including baseURL
├── layouts/
│   ├── 404.html
│   ├── baseof.html
│   ├── home.html
│   └── _partials/               # head, header, footer
├── static/
│   ├── CNAME                    # askjeffp.com
│   ├── apple-touch-icon.png
│   ├── favicon.ico
│   ├── favicon.svg              # JP monogram
│   └── og-image.png             # 1200×630 placeholder social image
└── README.md
```

## Deploy to GitHub Pages

These steps are for you to run later. This project was not pushed or published from the machine that scaffolded it.

### 1. Create a GitHub repository

You have two reasonable naming options. Both work with the custom domain `askjeffp.com`.

| Repo name | Default GitHub URL (before the custom domain) | When to use it |
| --- | --- | --- |
| `<user>.github.io` | `https://<user>.github.io/` | A user site. Clean default URL if this will be your only GitHub Pages site. `<user>` must match your GitHub username exactly. |
| A project repo, for example `askjeffp` or `website` | `https://<user>.github.io/<repo>/` | Fine, and often clearer, when the custom domain is the real address. The path in the github.io URL goes away once `askjeffp.com` is attached. |

A project repo is a good default unless you already want `<user>.github.io` for this site. Replace `<user>` with your GitHub username everywhere below.

Create an empty public repository on GitHub (no README, if you already have this local repo). Then, from this directory:

```bash
git init   # already done if you are working from the scaffolded copy
git add .
git status
git commit -m "Initial Hugo site for askjeffp.com"
git branch -M main
git remote add origin git@github.com:<user>/<repo>.git
git push -u origin main
```

### 2. Turn on GitHub Pages from Actions

In the repository: **Settings → Pages**.

1. Under **Build and deployment → Source**, choose **GitHub Actions**.
2. The workflow in [`.github/workflows/hugo.yml`](.github/workflows/hugo.yml) runs on every push to `main`, and can also be started with **Run workflow**.
3. It installs Hugo extended 0.171.0, builds with `hugo --gc --minify --baseURL "https://askjeffp.com/"`, and deploys the `public/` artifact.

Watch the first run under the **Actions** tab. The site will first appear at the default `github.io` URL until DNS and the custom domain are in place.

### 3. Add the custom domain in GitHub

`static/CNAME` already contains:

```
askjeffp.com
```

Hugo copies that file into `public/CNAME`. If you ever publish from a branch instead of Actions, GitHub will read it. When the publishing source is a GitHub Actions workflow, GitHub may ignore the file and expects the domain to be set in the Pages settings as well.

In **Settings → Pages → Custom domain**, enter `askjeffp.com` and save. After DNS is correct (next section) and GitHub has issued a certificate, check **Enforce HTTPS**. That checkbox can stay disabled for up to 24 hours after the domain is added.

### 4. Verify the domain (recommended)

Domain verification reduces the chance that someone else on GitHub claims `askjeffp.com`.

1. In your GitHub **account** (or organization) settings, open **Pages**.
2. Add a verified domain for `askjeffp.com`.
3. GitHub will show a `TXT` host and value (often `_github-pages-challenge-<user>` or similar).
4. Create that `TXT` record at the DNS host, wait for it to resolve, and complete verification.

Do this with the same GitHub account that will own the Pages repository.

## DNS for askjeffp.com

Leave the Squarespace site online until the GitHub Pages site is serving on the domain and HTTPS is on, then you can cancel the website subscription separately. Domain billing at Squarespace is separate from the site plan; canceling the site does not automatically drop the domain. See the decision notes at the end of this README.

Point the domain at GitHub Pages with these records. They are the current documented GitHub Pages addresses:

**Apex (`askjeffp.com`, host `@`):**

| Type | Name | Value |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |

Add all four A records, not just one. Keep the A records even if you also add AAAA. Remove or replace any existing apex A / AAAA / ALIAS records that still point at Squarespace (or another host) so they do not compete.

**www:**

| Type | Name | Value |
| --- | --- | --- |
| CNAME | `www` | `<user>.github.io` |

The CNAME target is your GitHub Pages host, for example `jpicazio.github.io`, **not** an IP address and not `askjeffp.com`. Replace `<user>` with your GitHub username.

If Squarespace also uses a www forwarding record, replace it with this CNAME.

After DNS updates:

```bash
dig askjeffp.com +noall +answer -t A
dig askjeffp.com +noall +answer -t AAAA
dig www.askjeffp.com +noall +answer -t CNAME
```

The A and AAAA answers should match the GitHub addresses above. Then return to **Settings → Pages**, confirm the custom domain, and enable **Enforce HTTPS** once the certificate is ready.

Official reference: [Managing a custom domain for your GitHub Pages site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

## Squarespace: keep the domain, cancel the site

[Squarespace documents](https://support.squarespace.com/hc/en-us/articles/205845348-What-to-do-with-your-domain-if-you-cancel-your-website) that a domain registered through Squarespace does **not** expire when you cancel the website subscription. Domain renewal is a separate subscription and stays on auto-renew unless you turn that off.

Practical options:

1. **Keep `askjeffp.com` registered at Squarespace and only change DNS.** This is the smallest move. After you add the GitHub Pages records above, you can cancel the Squarespace *website* plan to stop paying for hosting. Keep paying for the domain (or confirm it is already on a paid domain term). You will still log into Squarespace to manage DNS and domain billing.
2. **Transfer the domain to another registrar** (Cloudflare, Porkbun, the registrar you already use, and so on) if you would rather not keep a Squarespace login just for DNS. Squarespace recommends starting a transfer *before* you cancel the site. Transfers can take up to about 15 days, and a domain registered or transferred in the last 60 days may be locked.
3. **Legacy free domain exception.** If this domain was a free Squarespace domain attached to an annual site plan (especially older "legacy" domains), read the cancellation screens carefully. Some free domains remain free only while an annual site plan is active, and converting them to a paid domain can change the renewal price. Check the current renewal price in the Squarespace **Domains** panel before canceling the site.

If you bought the domain somewhere else and only pointed it at Squarespace, change DNS at that original registrar and disconnect the domain from the Squarespace site before canceling.

Squarespace charges domain renewals 15 days before the renewal date and emails a reminder 30 days (and again 15 days) before the term starts. Keep the card on file current if you leave the domain there.

## Editing content later

- Copy, contact details, services, certifications, and experience: [`data/profile.yaml`](data/profile.yaml)
- Colors, spacing, and typography: [`assets/css/main.css`](assets/css/main.css)
- Favicon: [`static/favicon.svg`](static/favicon.svg) (the `.ico` and Apple touch icon are fallbacks)
- Social sharing image: replace [`static/og-image.png`](static/og-image.png) with a 1200×630 image, then keep `og_image` in `data/profile.yaml` pointed at it

A resume PDF download is not included yet. If you add one, put the file in `static/` (for example `static/Picazio-resume.pdf`) and add a link in `data/profile.yaml` plus the hero or contact section in `layouts/home.html`.
