<p align="center"><a href="README-fa.md">📖 نسخه فارسی</a></p>

<p align="center">
  <img src="logo.svg" alt="seo-serp-preview logo" width="200" height="200">
</p>

<h1 align="center">seo-serp-preview</h1>

<p align="center">See your page before Google does.</p>

<p align="center">
  <a href="https://d1yak0.github.io/seo-serp-preview/"><strong>Explore the live demo »</strong></a>
</p>

<p align="center">
  <a href="https://github.com/D1YAK0/seo-serp-preview/releases"><img src="https://img.shields.io/badge/version-0.1.0-blue" alt="version 0.1.0"></a>
  <a href="https://d1yak0.github.io/seo-serp-preview/"><img src="https://img.shields.io/badge/demo-live-brightgreen" alt="live demo"></a>
  <img src="https://img.shields.io/badge/dependencies-zero-blueviolet" alt="zero dependencies">
  <img src="https://img.shields.io/badge/browser-only-green" alt="runs in the browser">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT license"></a>
</p>

<p align="center">
  <img src="banner.jpg" alt="seo-serp-preview banner — glass magnifier on light gray" width="100%">
</p>

You write a title and a description, then publish — and only afterwards find out Google cut your title in half and your social card shows the wrong image. seo-serp-preview shows you first. It is a tiny zero-dependency web tool that previews your page the way Google, X, Facebook and LinkedIn will show it. One file, no server, no uploads. Type and watch the previews update live.

## Table of contents

- [Quick start](#quick-start)
- [Status](#status)
- [Features](#features)
- [What's included](#whats-included)
- [How it works](#how-it-works)
- [Limits](#limits)
- [Safety rules](#safety-rules)
- [Bugs and feature requests](#bugs-and-feature-requests)
- [Contact](#contact)
- [Versioning](#versioning)
- [Copyright and license](#copyright-and-license)

## Quick start

No install, no build step, no server. Open `index.html` in any browser, or use the [live demo](https://d1yak0.github.io/seo-serp-preview/).

1. Type your page title and meta description.
2. Paste the page URL and your site name.
3. Add an OG image by URL or upload one from your device.
4. Watch the Google, X, Facebook and LinkedIn previews update as you type.

## Status

**v0.1.0 — stable.** Verified with 55 automated checks in real headless Chrome, all passing: pixel-based title truncation on desktop and mobile, character counters and over-limit warnings, OG image dimension detection (correct and wrong sizes), Persian/RTL text, empty and 600-character inputs, HTML-injection safety, sample and clear buttons, card-type switching, and the theme toggle.

## Features

Everything the tool does, in plain language:

- **Google preview, desktop and mobile** — the search result the way Google shows it, with real pixel-width truncation: titles wider than about 600px on desktop get cut with an ellipsis, just like Google does.
- **X (Twitter) card preview** — the large image card, plus the small `summary` card with a square thumbnail.
- **Facebook link preview** — the image, domain, title and description exactly as a shared link appears.
- **LinkedIn link preview** — the article card as it appears in the feed.
- **Character counters** — live counts for title (60) and description (160), with a clear warning when you go over.
- **OG image check** — reads the image's real dimensions and tells you whether it is the recommended 1200 × 630 (1.91:1), the right shape but too small, or the wrong shape.
- **Image upload** — paste an image URL or upload a file from your device; the image never leaves your browser.
- **Load sample / Clear** — one click fills realistic sample data, one click resets everything.
- **Dark and light mode** — the glassy design follows your choice and remembers it.

## What's included

Within the download you'll find the following files:

```
seo-serp-preview/
├── index.html          # the whole tool (28 KB, 583 lines)
├── test/               # 55 automated checks + test server + fixtures
│   ├── runner.html     # the test page (drives index.html in an iframe)
│   ├── cdp-run.js      # real-time CDP test driver
│   ├── server.js       # local test server (port 8124)
│   └── og-*.png        # OG test images (1200x630, 800x600, 600x600, 400x209)
├── logo.svg            # logo
├── icon.svg            # icon
├── icon.png            # icon (1024x1024)
├── banner.jpg          # banner (1200x630)
├── banner.html         # banner render source
├── icon.html           # icon render source
├── shot.js             # CDP screenshot helper
├── README.md           # English docs
├── README-fa.md        # Persian docs (فارسی)
└── LICENSE             # MIT
```

## How it works

Everything runs in your browser. There is no server and nothing is uploaded: the title, description, URL and any image you add stay on your device.

Google truncates titles by pixel width, not by character count, so the tool measures your title with a canvas at Google's own title font and cuts it with an ellipsis at 600px on desktop and 340px on mobile. The description is shown on two lines, the way Google shows it. For the OG image, the tool loads it and reads its real `naturalWidth` and `naturalHeight`, then compares the size and the 1.91:1 aspect ratio against the recommended 1200 × 630. All text you type is inserted with `textContent`, never as HTML, so markup in your input is shown as plain text and can never break the preview.

## Limits

| Limit | Value | What happens past it |
| --- | --- | --- |
| Title | ~60 characters / 600px | Google cuts it with an ellipsis; the counter turns red |
| Meta description | ~160 characters | Google cuts it after about two lines; the counter turns red |
| OG image | 1200 × 630 (1.91:1) | Wrong shapes get cropped by the platforms; smaller images look soft |
| Title pixel width (mobile) | ~340px | Mobile results cut the title even earlier than desktop |

These are the limits Google and the social platforms use in practice. They change their layouts over time, so treat the numbers as the current best guide, not a law.

## Safety rules

What v0.1.0 guarantees — and what it cannot:

- **Previews are approximations.** Google and each social platform render results their own way and change their layouts over time. What you see here is a close guide, not a guarantee of exactly what they will show.
- **Nothing is uploaded.** Everything you type — and any image you upload — stays in your browser. There is no account, no tracking, no server log.
- **The tool cannot fetch your live page.** It previews what you type. If you want it to read a published page's real title and description, fetch that page yourself and paste the values in.
- **OG images from other sites need a reachable URL.** If the image URL is private, blocked, or offline, the tool can only tell you it could not load it.

The honest limit: this tool shows you what your page will probably look like before you publish — it cannot force Google or a social platform to show it that way.

## Bugs and feature requests

Have a bug or a feature request? Please first search for existing and closed issues. If your problem or idea is not addressed yet, [please open a new issue](https://github.com/D1YAK0/seo-serp-preview/issues/new).

## Contact

Questions, ideas, or commercial use — email me: **diyako1968@gmail.com**

## Versioning

For transparency into the release cycle and in striving to maintain backward compatibility, seo-serp-preview is maintained under [the Semantic Versioning guidelines](https://semver.org/). See [the Releases section](https://github.com/D1YAK0/seo-serp-preview/releases) for changelogs.

## Copyright and license

Code and documentation copyright 2026 D1YAK0. Code released under the [MIT License](LICENSE).
