<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/kevinpostal/kevinpostal@1dff68d25e35ca408cfc370f7d1b10aaa94a3e3c/screenshots/header-dark.webp">
  <img alt="Kevin Postal, senior software engineer: Python and Django, full stack, native iPhone and Android. Beside the name are screens from IRC Fiber, VANLYFE and Restroom." src="https://cdn.jsdelivr.net/gh/kevinpostal/kevinpostal@1dff68d25e35ca408cfc370f7d1b10aaa94a3e3c/screenshots/header-light.webp">
</picture>
</p>

I'm a senior software engineer in Los Angeles with 12+ years in Python and Django. At Walmart I built Django services for product listings and transactions used by millions of Sam's Club customers. On my own I've shipped a chat service to the App Store and Microsoft Store, and built an offline map with over two million locations.

**Open to senior and lead roles:** [Read my résumé](https://cdn.jsdelivr.net/gh/kevinpostal/kevinpostal@main/Kevin-Postal-Resume.pdf) · [Email me](mailto:kevindpostal@gmail.com) · [LinkedIn](https://www.linkedin.com/in/kevinpostal/)

**On this page:** [IRC Fiber](#user-content-irc-fiber) · [VANLYFE](#user-content-vanlyfe) · [Restroom](#user-content-restroom) · [dl-video](#user-content-dl-video) · [Experience](#user-content-experience) · [Skills](#user-content-skills)

## What I've built

### [IRC Fiber](https://ircfiber.com/)

Chat that stays connected while you're away. IRC, the chat network many open-source projects use, drops you when you close your laptop. IRC Fiber holds your place and has the messages waiting when you come back.

Live on the [web](https://ircfiber.com/#demo), the [App Store](https://apps.apple.com/us/app/irc-fiber/id6821302366) and the [Microsoft Store](https://apps.microsoft.com/detail/9NS9CSS1GCSN), with [downloads for Mac, Linux and Android](https://ircfiber.com/downloads).

![IRC Fiber on the web, with a channel, its member list and unread counts, beside the same service on iPhone](https://cdn.jsdelivr.net/gh/kevinpostal/kevinpostal@1dff68d25e35ca408cfc370f7d1b10aaa94a3e3c/screenshots/irc-fiber.webp)

| What I built | Stack |
|:--|:--|
| **Connection engine** that keeps chat sessions open, reconnects after an outage and asks for missed messages where the network supports it | D (Dlang) |
| **Web app** that draws only the messages on screen and keeps your place while older ones load | Svelte 5, TypeScript |
| **Live delivery and history** over WebSockets, with duplicates removed when a session catches up | D, vibe.d, Redis, MongoDB |
| **iPhone and Android apps** that open to the same account, channels and history | Swift, Kotlin |

![IRC Fiber on iPhone: the channel list with unread counts, message search, text art in a channel, and the channel menu](https://cdn.jsdelivr.net/gh/kevinpostal/kevinpostal@1dff68d25e35ca408cfc370f7d1b10aaa94a3e3c/screenshots/irc-fiber-iphone.webp)

[Try the live demo](https://ircfiber.com/#demo) · [Connection engine source](https://github.com/ircfiber/engine) · [Android source](https://github.com/ircfiber/android)

### [VANLYFE](https://kevinpostal.github.io/vanlife-site/)

A map for people living in a van, in a car or without housing. Tap what you need, such as a restroom, drinking water or a free campsite, and it lists the closest places, even without a signal. It's in beta on iPhone and Android.

![VANLYFE on iPhone: choosing a need, the map of downtown Los Angeles, a place with directions, and local weather and air quality](https://cdn.jsdelivr.net/gh/kevinpostal/kevinpostal@1dff68d25e35ca408cfc370f7d1b10aaa94a3e3c/screenshots/vanlyfe.webp)

| What I built | Stack |
|:--|:--|
| **iPhone and Android apps**, both native, in five languages | SwiftUI, Jetpack Compose, MapLibre |
| **Offline search** over compressed databases, one per state, each verified before use | SQLite, R-tree, SHA-256 |
| **Data pipeline** that merges 35+ public sources into over two million locations, matching duplicates by distance and name | Python |
| **Scheduling and admin** for the pipeline, with a live dashboard | Elixir, Oban, Phoenix LiveView |

![VANLYFE on Android in dark mode: choosing a need, the nearest restrooms and water, a place on the Santa Monica pier, and a beach hazard alert](https://cdn.jsdelivr.net/gh/kevinpostal/kevinpostal@1dff68d25e35ca408cfc370f7d1b10aaa94a3e3c/screenshots/vanlyfe-android.webp)

[Tour the app](https://kevinpostal.github.io/vanlife-site/) · [Get the beta](https://kevinpostal.github.io/vanlife-site/#download) · [Published map data](https://github.com/kevinpostal/vanlife-data/blob/gh-pages/manifest.json)

### Restroom

Finds the nearest public restroom, and the door code when someone has shared it. The iPhone app is written in SwiftUI. The Android app is Kotlin on a C++ core that ranks and caches results, so panning across an area you've already loaded is instant.

![Restroom on iPhone, showing nearby results and a place's accessibility details, then on Android near Times Square and Huntington Beach](https://cdn.jsdelivr.net/gh/kevinpostal/kevinpostal@1dff68d25e35ca408cfc370f7d1b10aaa94a3e3c/screenshots/restroom.webp)

[iPhone source](https://github.com/kevinpostal/restroom-ios) · [Android source](https://github.com/kevinpostal/restroom-android) · [C++ cache](https://github.com/kevinpostal/restroom-android/blob/main/core/src/tilecache.cpp)

### dl-video

A Python terminal app that downloads, converts and uploads video. It also runs as an HTTP API. Both use [one async pipeline](https://github.com/kevinpostal/dl-video/blob/main/src/dl_video/pipeline.py), and [its tests](https://github.com/kevinpostal/dl-video/blob/main/tests/test_pipeline.py) cover failed conversions, file cleanup and declined overwrites.

![dl-video in a terminal, downloading the open film Big Buck Bunny with a live speed graph and progress log](https://cdn.jsdelivr.net/gh/kevinpostal/kevinpostal@1dff68d25e35ca408cfc370f7d1b10aaa94a3e3c/screenshots/dl-video.webp)

## Experience

**Independent consulting** · Senior full-stack engineer · 2025 to now<br>Django applications and Python APIs for client projects, from requirements to integrations.

**National Services Group** · Full-stack and senior Python engineer · 2024–2025<br>Led the move from a legacy Zope platform to Django and Flask for six brands and **50,000+ users**. Fixed the memory leaks behind repeated out-of-memory restarts, automated AWS deployments and mentored two junior engineers.

**Walmart / Sam's Club** · Senior Python engineer · 2022–2023<br>Built Django services for product listings and transactions used by **millions of customers**. Wrote the search, filtering and inventory APIs, and tuned their database queries with indexing and caching.

**Rabl** · Lead developer · 2020–2021<br>Ran **10,000+ background jobs a day** for an expert-consultation platform with Celery, RabbitMQ and Google Cloud. Connected its React Native app to secured Python APIs.

**AMP Agency** · Senior software engineer · 2018–2019<br>Cleared a **six-month ticket backlog in eight weeks**. Managed AWS deployments for the Hollywood Bowl and LA Philharmonic.

**Cielo24** · Senior software engineer, contract · 2018<br>Built Python caption-processing services, a Go RPC service and autoscaling Kubernetes deployments.

**Earlier work** · 2014–2018<br>Python APIs and data pipelines for ConsumerTrack, hintbox.ai, Blitz Agency and Keypr. At Woven and ZehnerGroup, JavaScript analytics for a network reaching **85M+ monthly users**, and apps for Metro.net and Tennis.com.

## Skills

| Area | Tools |
|:--|:--|
| **Languages** | Python, JavaScript, TypeScript, Swift, Kotlin, Elixir, D, Go |
| **Backend** | Django, Django REST Framework, Flask, FastAPI, Celery, Phoenix LiveView, Oban, vibe.d |
| **Web and mobile** | Svelte, React, SwiftUI, Jetpack Compose, MapLibre |
| **Data and messaging** | PostgreSQL, SQLite, Redis, MongoDB, Elasticsearch, RabbitMQ, Snowflake |
| **Cloud and delivery** | AWS, Google Cloud, Docker, Kubernetes, Terraform, CI/CD, pytest |
| **AI-assisted development** | Claude Code, with Claude, MiniMax, Kimi and DeepSeek models |

**Hiring for a senior Python or full-stack role?** [Email me](mailto:kevindpostal@gmail.com) or [read my résumé](https://cdn.jsdelivr.net/gh/kevinpostal/kevinpostal@main/Kevin-Postal-Resume.pdf).
