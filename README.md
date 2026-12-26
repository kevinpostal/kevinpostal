# Kevin Postal

**Senior full-stack engineer** · Los Angeles, CA · Open to senior and lead roles

[**Résumé (PDF)**](https://github.com/kevinpostal/kevinpostal/blob/main/Resume-Bauhaus.pdf) · [Email me](mailto:kevindpostal@gmail.com) · [LinkedIn](https://www.linkedin.com/in/kevinpostal/)

I build Python APIs and React apps on AWS and Google Cloud. My consulting work ranges from modernizing legacy systems to building retrieval pipelines for AI applications.

- **National Services Group** — Led the migration from Zope to Django and Flask for six brands serving **50,000+ users**.
- **Walmart / Sam’s Club** — Built search and inventory APIs for OPUS, the Django service behind product listings.
- **Rabl** — Used Celery and RabbitMQ to process **10,000+ background jobs a day**.

## IRC Fiber · Always-on chat

I wrote the connection engine in D so you can close your laptop and pick up the same conversation on your phone. It keeps IRC sessions open, rejoins channels after outages and requests missed messages from servers that support replay.

[Live demo](https://ircfiber.com/#demo) · [Engine source](https://github.com/ircfiber/engine) · [Android source](https://github.com/ircfiber/android)

![IRC Fiber’s web client showing a channel, member list and unread messages alongside the iPhone chat view](https://cdn.jsdelivr.net/gh/kevinpostal/kevinpostal@b921c5f12a74d404fe694002f7ccb740b326d73f/screenshots/irc-fiber.webp)

## VANLYFE · Offline maps

I built VANLYFE to help people living in vehicles find water, food pantries and free campsites without a signal. My Python pipeline turns 35+ public data sources into **over two million location records** across 50 states. The iOS and Android apps search SQLite databases on the phone.

[App tour](https://kevinpostal.github.io/vanlife-site/) · [Android release](https://github.com/kevinpostal/vanlife-site/releases/latest) · [Map data](https://github.com/kevinpostal/vanlife-data/blob/gh-pages/manifest.json)

![VANLYFE’s category picker, Los Angeles map, place details with directions, and local weather and air quality](https://cdn.jsdelivr.net/gh/kevinpostal/kevinpostal@b921c5f12a74d404fe694002f7ccb740b326d73f/screenshots/vanlyfe.webp)

## Code samples

**Python · Media processing.** The terminal app and HTTP API in dl-video share [one asynchronous pipeline](https://github.com/kevinpostal/dl-video/blob/main/src/dl_video/pipeline.py) for downloads, FFmpeg conversion and uploads. The [pipeline tests](https://github.com/kevinpostal/dl-video/blob/main/tests/test_pipeline.py) cover failed conversions, file cleanup and declined overwrites.

**C++ · Map caching.** In Restroom for Android, the [tile cache](https://github.com/kevinpostal/restroom-android/blob/main/core/src/tilecache.cpp) lets people pan the map without waiting for a fresh search. The app ranks nearby results locally while it refreshes stale data. Compare the [Android app in Kotlin](https://github.com/kevinpostal/restroom-android) with the [iOS app in SwiftUI](https://github.com/kevinpostal/restroom-ios).

<details>
<summary>Restroom screenshots on iOS and Android</summary>

![Restroom’s iPhone map and accessibility details, followed by Android search results near Times Square and after panning](https://cdn.jsdelivr.net/gh/kevinpostal/kevinpostal@b921c5f12a74d404fe694002f7ccb740b326d73f/screenshots/restroom.webp)

</details>
