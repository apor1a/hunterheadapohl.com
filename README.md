# hunterheadapohl.com

My portfolio site. Plain HTML and CSS: no framework, no build step, no server-side
code, no database, no cookies. The only JavaScript is Cloudflare's cookie-free Web
Analytics beacon, which Cloudflare adds itself; the site's own files contain none.

## Why it's built this way (the security argument)

A WordPress site is a PHP application, a database, a login page and a pile of
third-party plugins, all running on a server that has to be patched forever.
This site is a handful of static files. Cloudflare Pages copies them to its CDN and
hands them to visitors exactly as written. There is nothing to log into, nothing
to inject into and no plugin to go stale, so most of the web attack surface
simply doesn't exist.

What's left to protect is:

| Risk | How it's handled |
|---|---|
| Someone changes the site | Only a push to this repo's `main` branch changes it. Protect the GitHub and Cloudflare accounts with a passkey or 2FA app. |
| Someone hijacks the domain | Registrar lock on at Hostinger; DNS on Cloudflare behind the same 2FA. |
| Browser-side tricks (clickjacking, injected scripts, sniffing) | The `_headers` file (see below). |
| Leaking personal details or free recon | Nothing here names home IPs, hostnames, remote-access details, the products or versions the home network runs, an address, a phone number or a personal email. The lab page sticks to design principles on purpose. |

## The files

Each page is a folder with an `index.html` inside, so `/lab/` works the same on
Cloudflare and in local preview.

**The header and footer are copied into every page.** With no build step there's
no way to "include" one shared header, so if you add a menu item, add it to all
three pages. (A static site generator would fix this; it's not worth the extra
moving parts at three pages.)

| File | What it does |
|---|---|
| `index.html` | The homepage (`/`): intro, projects, a link to the lab, contact. Sections are marked with `<!-- comments -->`; `TODO` comments mark the spots to fill in. |
| `lab/index.html` | The Lab page (`/lab/`). |
| `resume/index.html` | The Résumé page (`/resume/`). Deliberately has **no email, phone or home city**; contact goes through LinkedIn. |
| `styles.css` | All of the look. The colors and sizes are variables at the top (`--accent`, `--bg`...), so changing the theme means editing a few lines. Light mode is automatic for visitors whose device is set to light. |
| `_headers` | Read by Cloudflare Pages only. Adds security headers to every response. Explained below. |
| `404.html` | Shown for any URL that doesn't exist. Cloudflare Pages picks it up automatically. |
| `favicon.svg` | The little icon in the browser tab. |
| `wrangler.jsonc` | Cloudflare's deploy settings: serve this folder, and use `404.html` for missing pages. |
| `.assetsignore` | Repo files Cloudflare must **not** publish (this README, the deploy config, git files). Add any new non-website file here. |

### The security headers in `_headers`

| Header | Plain-English meaning |
|---|---|
| `Content-Security-Policy` | The big one. "Only load styles and images from this site; run no scripts except Cloudflare's analytics beacon; this page can't be put in a frame or submit forms anywhere." Even if someone injected HTML, the browser would refuse to run any script of theirs. |
| `Strict-Transport-Security` | "Always use HTTPS for this domain for the next year, even if someone types `http://`." |
| `X-Content-Type-Options: nosniff` | "Don't guess what a file is; trust the type the server says." |
| `X-Frame-Options: DENY` | Older version of the frame rule, for older browsers. Stops clickjacking. |
| `Referrer-Policy` | When a visitor clicks a link out of this site, only send the domain name, not the full URL. |
| `Permissions-Policy` | This page never gets camera, microphone, location, payment or USB access. |
| `Cross-Origin-*-Policy` | Keeps other sites from embedding or poking at this one. |

After the site is live, check it at <https://securityheaders.com> (aim for A+)
and <https://observatory.mozilla.org>.

**If you add something later, the CSP may block it.** That's working as intended: open the browser's developer tools (F12 → Console), read the error, and
widen the policy for just that one thing. (That's how the analytics beacon was allowed:
`script-src https://static.cloudflareinsights.com` and `connect-src 'self' https://cloudflareinsights.com`.)

## Editing and previewing locally

1. Edit `index.html` or `styles.css` in VS Code.
2. Preview with a tiny local web server, from this folder:

   ```powershell
   python -m http.server 8765 --bind 127.0.0.1
   ```

   then open <http://127.0.0.1:8765>. (Opening the file directly works too,
   but the `/styles.css` links need a server to resolve.) Local preview
   doesn't apply `_headers`; only Cloudflare does.
3. Commit and push. Cloudflare rebuilds and the change is live in about a minute.

## Deploying

The site runs as a Cloudflare **Worker with static assets** (Cloudflare's newer
version of Pages), connected to this repo. Every push to `main` deploys
automatically; other branches get a preview URL. `wrangler.jsonc` holds the
settings, and `_headers` works the same way it did on Pages.

## To do

- [x] LinkedIn URL
- [ ] Contact-free `resume.pdf` in the top folder, then uncomment its button in `resume/index.html`. Before adding it, check its metadata (File → Properties in a PDF reader) for your name/email in the author field.
- [ ] When the résumé changes, update `resume/index.html` too
- [ ] ActorAlmanac repo link once it's public
- [x] Cloudflare Web Analytics (cookie-free), CSP widened for it
- [ ] Contact form (Pages Function + Turnstile) so no email address is published
