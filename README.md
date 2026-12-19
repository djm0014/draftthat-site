# draftthat.app

The DraftThat waitlist site: one page plus privacy and support pages, served by GitHub Pages at
https://draftthat.app. Plain HTML and CSS, nothing to build.

| File | What it is |
| --- | --- |
| `index.html` | The waitlist page. Settings at the top of its script (`CONFIG`). |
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

Until a sign-up service is set, the page says "Sign-ups open soon" and keeps nothing. Then, in `index.html`'s
`CONFIG`, set one:

- `formspree: 'https://formspree.io/f/…'`: the page's own form posts the email and trade there, or
- `tally: 'https://tally.so/r/…'`: the Join button opens the Tally form.

## The demo video

Put the recording in `media/` (an `.mp4`, a few MB at most) and a still from it, then set `video` and `poster`
in `CONFIG`. It plays silent, looping, in place of the drawn phone.
