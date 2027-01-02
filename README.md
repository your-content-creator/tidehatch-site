# tidehatch.com

Landing page for Tidehatch, early access waitlist. One static page on GitHub Pages.

- `index.html` the page (all CSS and JS inline). Waitlist posts to a Google Form (MJC Workspace), responses land in the sheet "Tidehatch Early Access Waitlist (Responses)". Form IDs live in the `WAITLIST` object at the bottom of the page.
- `logo.svg` Tidehatch mark: a wave (tide) cresting out of a hatch line, with a dot for the new idea.
- `media/` proof screenshots and the AP reel (copied from mjcreativellc-site).
- DNS (Porkbun): root ALIAS + www CNAME to your-content-creator.github.io. Never touch MX, SPF, DKIM, DMARC. Subdomains sfc. and lfc. stay as they are.
- Edit: change files, commit, push. Pages rebuilds in about a minute.
- `demo/` the app demo in the frame under the headline. Built from the app, never edited by hand: see docs/landing-demo.md in the app repo. Refreshed after every app release.

## The landing video (switched off until a file is set)

The player sits right under the headline and the lead. Nothing shows while `data-mp4` is empty.

1. Export the video as MP4 (H.264, AAC sound, 16:9, 1920x1080 or 1280x720), with "fast start" on. Keep it under about 20 MB; GitHub refuses files over 100 MB.
2. Put it in `media/`, for example `media/landing.mp4`, with a still picture `media/landing.jpg` (same shape, under 200 KB) and, if you have them, captions `media/landing.vtt`.
3. In `index.html`, search for `THE LANDING VIDEO` and fill the one line below it: `data-mp4="media/landing.mp4" data-poster="media/landing.jpg" data-captions="media/landing.vtt"`.
4. Open the page on a computer and a phone, press play, then commit and push. To switch it off again, empty `data-mp4`.

It never plays by itself. The first play on a page view counts as `video-play`.

## The tideAgent loop

`media/tideagent/`: `loop-wide` (16:9) above 760 px, `loop-tall` (3:4) on phones, each as WebM, MP4 and a JPG picture. Made in code with sample data; the pictures inside are CC0. The source and how to render it again live outside this repo, in `anim-src` (MJC Mac, `JarvisBridge/home/work/tideagent-page-2027-01-02/anim-src/README.md`).

## What we count

GoatCounter, no cookies, no personal data. Each name counts once per page view, except trial clicks, which all count.

| Event | When |
|---|---|
| `trial-click-<place>` | a button to the app is clicked. Places: nav, hero, proof, tideagent, persona, price-free, price-creator, price-pro, price-team, price-studio, final |
| `video-play` | the landing video starts |
| `tideagent-video-play` | a person presses Play on the tideAgent loop (never when it starts by itself) |
| `demo-open` | at least half of the demo frame is on screen for 1 second |
| `demo-start`, `demo-why`, `demo-script`, `demo-trial`, `demo-explore` | the demo frame reports that step (contract: `docs/landing-demo.md` in the app repo) |

Until 2 Jan 2027 the trial buttons were called `v5-cta-<place>` (same places). Testing: GoatCounter skips localhost by itself. On the live site, open `https://tidehatch.com/#toggle-goatcounter` once in your own browser to leave your visits out.
