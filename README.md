# Samran Asif

**Full-stack engineer. I design, build and test complete web products. Open to full-time roles, contracts and projects.**

PHP and Laravel, WordPress, Shopify, TypeScript and React, Python. In Pakistan (UTC+5), working remotely.<br>[Portfolio](https://samran.samranthemes.com/) · [CV (PDF)](https://samran.samranthemes.com/assets/Samran-Asif-CV.pdf) · [Email](mailto:samranwebdev2000@gmail.com) · [LinkedIn](https://www.linkedin.com/in/samran-php-wordpress-mern-website-developer/)

**Hiring?** Start with [this fix in Jest](https://github.com/jestjs/jest/pull/16359) to see how I work in code I didn't write, and with [devrepro-doctor](https://github.com/webdevsamran/devrepro-doctor) for a tool of my own. [Write to me](mailto:samranwebdev2000@gmail.com?subject=Role).

**Need something built?** Tell me what you have, what should change and by when. Before any work starts you get a plan in writing: what will be built, for how much and by when. You can open [Vetzora](https://vetzora.com/), my own online veterinary pharmacy in Laravel, and two client sites in PHP: [Elite Vanguard Group](https://elite-vanguard-group.vercel.app/) (security and logistics) and [ShipmentAgency](https://shipmentagency.vercel.app/) (truck transport with price calculator and booking). [Write to me](mailto:samranwebdev2000@gmail.com?subject=Project).

## What I'm building

<picture><source media="(max-width: 600px)" srcset="assets/demo-sites-phone.webp"><img src="assets/demo-sites.webp" width="752" alt="The first screens of eight of the 90 demo sites: an outdoor shop, a children's clothes shop, a wood-fire restaurant, a graphic designer, a skin care shop, a software company, an accountant and a design studio. Each has its own colours, type and layout."></picture><br><sub>Demo sites of NovaCraft. They are examples, not clients.</sub>

- **NovaCraft**: a WordPress theme with 39 plugins and 90 demo sites, and the Laravel shop that will sell it. In final testing, not on sale yet. The same 90 designs will also come as plain HTML templates.
- **90 Shopify themes** for 21 kinds of business. The designs are done on paper, the code has begun. None is in the Shopify Theme Store yet.
- **Web apps**: AdPilot for sellers on Amazon, Walmart, eBay and TikTok Shop, a demo with sample data. LedgerFlow for accounting and OrderOps Shield for Shopify orders are built but not released.

The code of my products is private. In a call I'll open the code of the shop, you pick a part, and I explain it.

## Open-source tools

- **[devrepro-doctor](https://github.com/webdevsamran/devrepro-doctor)** finds out why a project builds on one computer and not on another. [![CI of devrepro-doctor](https://github.com/webdevsamran/devrepro-doctor/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/webdevsamran/devrepro-doctor/actions/workflows/ci.yml)
- **[api-verity-lab](https://github.com/webdevsamran/api-verity-lab)** tells you whether an API change will break the people who use it. [![CI of api-verity-lab](https://github.com/webdevsamran/api-verity-lab/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/webdevsamran/api-verity-lab/actions/workflows/ci.yml)
- **[tooltrace-bench](https://github.com/webdevsamran/tooltrace-bench)** tests AI agents on real tasks and records every step. [![CI of tooltrace-bench](https://github.com/webdevsamran/tooltrace-bench/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/webdevsamran/tooltrace-bench/actions/workflows/ci.yml)
- **[local-ai-hardware-bench](https://github.com/webdevsamran/local-ai-hardware-bench)** shows how fast a language model runs on your computer. [![CI of local-ai-hardware-bench](https://github.com/webdevsamran/local-ai-hardware-bench/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/webdevsamran/local-ai-hardware-bench/actions/workflows/ci.yml)

## Work in other people's projects

Between August and December 2026, [127 of my pull requests](https://github.com/search?q=author%3Awebdevsamran+is%3Apr+is%3Amerged+-user%3Awebdevsamran+merged%3A2026-08-01..2026-12-31&type=pullrequests) were merged into 102 projects: 95 change code, 15 only tests or build setup, 17 only documentation. Six of them, and what was wrong:

- **[Jest](https://github.com/jestjs/jest/pull/16359)**: coverage reports missed untested files in projects with several packages.
- **[SQLx](https://github.com/transact-rs/sqlx/pull/4473)**: after SQLite rolled back by itself, the next transaction failed.
- **[React Router](https://github.com/remix-run/react-router/pull/15668)**: projects that run only in the browser got a package they never use.
- **[Composer](https://github.com/composer/composer/pull/13081)**: the login name was removed from SSH addresses without a password, so Git signed in as the wrong user.
- **[Storybook](https://github.com/storybookjs/storybook/pull/36061)**: code examples on docs pages were transformed twice.
- **[Velero](https://github.com/velero-io/velero/pull/10493)**: one temporary snapshot error was treated as final, so the backup ended only partly done.

## How I work

I design the architecture, write the plan and decide what has to be checked. AI tools do much of the writing under my direction. Nothing goes in until the checks and my own review accept it. On 1 January 2027, 181 automated checks had to pass before the newest version of NovaCraft went in. Others checked my work too: in SQLx, a user who had the fault tested my fix; in Jest, a reviewer found a weakness and I changed the code. I answer for what I hand in. Some open-source projects don't accept work made with AI, and a few closed pull requests of mine for that reason. I now read their rule first and say in the pull request how it was made.
