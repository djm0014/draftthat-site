# draftthat.app

The DraftThat waitlist site: one page plus privacy and support pages, served by GitHub Pages at
https://draftthat.app. Plain HTML and CSS, nothing to build.

| File | What it is |
| --- | --- |
| `index.html` | The waitlist page (Dec 20 redesign: drafting-sheet look, the plan that draws itself, the Try it slider, How it works with three app screens). Its `CONFIG` holds the Tally form. |
| `media/*-screen.*`, `media/sheet-e2.*` | The three app screens in How it works (JPG and WebP, 600 px wide). |
| `privacy.html`, `support.html` | Pages the App Store asks for later. |
| `site.css` | The look, light and dark. |
| `media/share.png` | The picture shown when the link is texted or posted. |
| `CNAME` | Tells GitHub Pages the domain. |

## Turning it on

1. **GitHub Pages:** repository Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
2. **The domain** (at the registrar, in its DNS records for draftthat.app):
   - Four `A` records for `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Four `AAAA` records for `@`: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
   - One `CNAME` record for `www`: `djm0014.github.io`
3. Back in Settings → Pages: the custom domain should read `draftthat.app`; once the check passes, tick
   **Enforce HTTPS**. (.app domains only open over https; the site won't load until this is on. It can take up
   to an hour after the DNS records.)
4. **Email:** set up forwarding for `hello@draftthat.app` at the registrar (most include it free) so the
   privacy and support pages' address reaches you.

## Sign-ups

Every "Get on the list" button opens the Tally form (`CONFIG.tally` in `index.html`) over the page; if Tally's
script can't load, the bottom button opens the form on Tally's own page. Sign-ups are kept in Tally.

## Still to add

- **Who built it** (in the design, left out until there's real copy): a job-site photo, two or three sentences
  in the owner's words, name and trade.
- **A demo video** in place of a step's screen: an `.mp4` in `media/` (a few MB), as `<video muted loop autoplay
  playsinline poster=…>`.
