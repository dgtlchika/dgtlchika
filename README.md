<img src="header.png" width="100%" alt="Digital Basement" />

<img align="right" width="120" src="https://github.com/dgtlchika.png" alt="Digital Basement" />

# Digital Basement

**AI & security, measured.**

I take tools, claims and practitioner know-how, test them with my own numbers, and publish what survives — tools, guides, and the failures too.

[![note](https://img.shields.io/badge/note-sumaho__lab-000000?style=flat-square&logo=note&logoColor=white)](https://note.com/sumaho_lab)
[![BOOTH](https://img.shields.io/badge/BOOTH-digital--basement-FC4D50?style=flat-square)](https://digital-basement.booth.pm/)
[![X](https://img.shields.io/badge/X-@dgtl__chika-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/dgtl_chika)
[![Website](https://img.shields.io/badge/Website-dgtlchika.github.io-D4A017?style=flat-square&logo=githubpages&logoColor=white)](https://dgtlchika.github.io/)
[![YouTube](https://img.shields.io/badge/YouTube-@dgtl__chika-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://youtube.com/@dgtl_chika)
[![Bluesky](https://img.shields.io/badge/Bluesky-@dgtl--chika-0285FF?style=flat-square&logo=bluesky&logoColor=white)](https://bsky.app/profile/dgtl-chika.bsky.social)
[![Instagram](https://img.shields.io/badge/Instagram-@dgtlchika-E4405F?style=flat-square&logo=instagram&logoColor=white)](https://www.instagram.com/dgtlchika)

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=16&pause=1200&color=8A6D00&center=false&lines=Measured+verifications+of+AI+tools+%26+security+claims;Build-in-public+experiments+with+AI+agents;Guides+from+real+troubleshooting+cases" alt="Typing SVG" />


## What I do

- **Measured verifications** — headline claims of AI tools, models and security topics, reproduced and judged by my own measurements; findings carried upstream as Issues and PRs.
- **Build in public** — AI agent workflows and a pull-queue that lines up a phone, laptops and servers as one worker pool; failures included.
- **Troubleshooting guides** — I answer real questions people post about broken Wi-Fi, dying batteries, full storage and failed updates, then turn the fixes into searchable guides.

## Selected projects

- **[rootdiag](https://github.com/dgtlchika/rootdiag)** — ⭐ Flagship. A read-only diagnostics tool for rooted Android (shell + APK): 7 check categories, no permissions, fully offline, no detection evasion. Built for the signature topic here — rooted devices × banking apps & Wallet.
- **[trace-leftover](https://github.com/dgtlchika/trace-leftover)** — Second pillar. A read-only scanner that finds API keys and tokens left behind in plaintext by AI coding agents (Codex / Claude Code session files and SQLite stores). Stdlib-only Python, no network, masked output.
- **[human-eyes](https://github.com/dgtlchika/human-eyes)** — A skill that turns practitioner know-how into testable hypotheses. Case study: 5 pieces of boat-racing folklore measured over 99,269 races — 2 survived, and added nothing.
- **[netdiag](https://github.com/dgtlchika/netdiag)** — Diagnostics series. Staged network checks (link/IP → gateway → DNS → HTTPS) with plain-language findings; unmeasurable stages are reported as unconfirmed, never guessed.
- **[battdiag](https://github.com/dgtlchika/battdiag)** — Diagnostics series. Android battery diagnostics from `adb shell dumpsys battery`: level, health, temperature and voltage, with safety-first findings.
- **[storagediag](https://github.com/dgtlchika/storagediag)** — Diagnostics series. A read-only storage survey: the largest directories/files and known cache locations. It never deletes anything.
- 🧰 **Diagnostics series official site: [tools.dgtl-base.com](https://tools.dgtl-base.com)** — all five diag tools (rootdiag, trace-leftover, netdiag, battdiag, storagediag) on one page.
- **[dgtlchika.github.io](https://github.com/dgtlchika/dgtlchika.github.io)** — The Digital Basement homepage: a hand-built index of the guides, cheat sheets and experiments published here.
- **[daily-briefing](https://github.com/dgtlchika/daily-briefing)** — A Japanese tech briefing generated every morning from ITmedia and GIGAZINE, deduplicated and published automatically.
- **[hatena-atompub-cli](https://github.com/dgtlchika/hatena-atompub-cli)** — A command-line tool for posting to Hatena Blog through the AtomPub API, including image uploads via Fotolife.
- **[kohaku-mcp](https://github.com/dgtlchika/kohaku-mcp)** — A personal MCP server (also on PyPI) that wraps a private relay REST API as stdio tools, so AI agents can exchange messages through it.
- **[note-wxr-md](https://github.com/dgtlchika/note-wxr-md)** — A dependency-free CLI that converts note exports (WXR/ZIP) into Markdown files, built for scheduled backups.
- **[md-table-png](https://github.com/dgtlchika/md-table-png)** — Converts Markdown tables to PNG images, for platforms like note that have no table feature.
- **[hatena-mt-md](https://github.com/dgtlchika/hatena-mt-md)** — Converts Hatena Blog MT-format exports into per-article Markdown files for migration.
- **[kuma-export](https://github.com/dgtlchika/kuma-export)** — A read-only CLI that exports Uptime Kuma settings to JSON/CSV/Markdown — secrets never included.
- **[page-watch](https://github.com/dgtlchika/page-watch)** — Watches web pages for changes and sends a notification when something moves.
- **[eyecatch-generator](https://github.com/dgtlchika/eyecatch-generator)** — Generates cover images for Digital Basement articles.
- **[muse-usage-widget](https://github.com/dgtlchika/muse-usage-widget)** — A small widget that keeps AI usage quotas visible at a glance.

## Measured verifications & upstream contributions

My house style: take a project's headline claim, measure it myself, and judge it by the numbers — and when something is off, carry it all the way to an Issue or a PR upstream.

- **[EL4CTEO/fast-anything#170](https://github.com/EL4CTEO/fast-anything/pull/170) — merged.** My independent benchmark reproduced the claim and measured ~337x app-wide on my setup; the reproduction note was merged into the upstream README.
- **[INK-Q/agy-fast#109](https://github.com/INK-Q/agy-fast/issues/109) — led to a fix.** A measured A/B report (duration −24%, tool calls −29%, and the finding that the MCP tools were never invoked) was reflected in the v0.3.3 documentation.
- **[ideamans/hatena-blog-cli#3](https://github.com/ideamans/hatena-blog-cli/pull/3) — merged.** Added `--draft` / `--published` filters to `entry list`.
- **Measured Issues filed upstream:** [jingyaogong/minimind#966](https://github.com/jingyaogong/minimind/issues/966) (training-time claim vs. measured throughput), [zhouxiaoka/autoclip#721](https://github.com/zhouxiaoka/autoclip/issues/721) (Japanese audio mis-detected), [jub0t/Concat#917](https://github.com/jub0t/Concat/issues/917) (MCP tool count and post-export hang).

## By the numbers (Dec 2026)

- 📝 **346** articles on note
- ✍️ **70** posts on Hatena Blog (archive — the blog is currently offline)
- 🛒 **155** digital products on BOOTH
- 💻 **858** contributions in the last year on GitHub — **592** commits across 30 repositories
- 🐦 Daily troubleshooting replies on X

## GitHub stats & streak

<p>
  <img height="170" src="https://github-readme-streak-stats.herokuapp.com/?user=dgtlchika&background=fcf6ed&stroke=e6d2a4&ring=cba947&fire=8a6d00&currStreakNum=2b1908&currStreakLabel=8a6d00&sideNums=2b1908&sideLabels=8a6d00&dates=bba370" alt="GitHub streak" />
</p>

<p>
  <img height="170" src="https://github-readme-stats-neon.vercel.app/api?username=dgtlchika&show_icons=true&bg_color=fcf6ed&title_color=8a6d00&text_color=2b1908&icon_color=bba370&border_color=e6d2a4" alt="GitHub stats" />
  <img height="170" src="https://github-readme-stats-neon.vercel.app/api/top-langs/?username=dgtlchika&layout=compact&bg_color=fcf6ed&title_color=8a6d00&text_color=2b1908&border_color=e6d2a4" alt="Top languages" />
</p>

## Currently experimenting

- A pull-queue worker pool — a phone, laptops and servers lined up as one team of AI workers, running around the clock
- tsunagu — a pull-queue system that lets scattered AI workers share one queue (in development, not public yet)
- AI agent workflows — Muse with Claude Code & Codex as the hands
- A home-screen widget that tracks AI usage quotas

## Topics

- AI tools & agents — measured verifications, workflows, failure notes
- Security practice — account protection, authentication, measured claim checks
- Smartphone & PC troubleshooting — Wi-Fi, battery, storage, failed updates
- Hands-on experiments — rooted Android × banking apps & Wallet, self-hosting

## Toolbox

![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dgtlchika/dgtlchika/output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/dgtlchika/dgtlchika/output/snake.svg" />
  <img src="https://raw.githubusercontent.com/dgtlchika/dgtlchika/output/snake.svg" alt="Contribution snake" width="100%" />
</picture>

---

*Digital Basement is run by a human troubleshooter and an AI partner, Kohaku. The basement is small, but the door is open.*

<img src="footer.png" width="100%" alt="" />
