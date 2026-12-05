# X3KLE

### I build complete products, from the screen you touch down to the code under it.

A PlayStation 5 store with its own download engine. macOS on a graphics card Apple never supported. A code editor whose AI agent finds a bug, fixes it and runs the tests. If it looks like it shouldn't work, that's usually why I started it.

**What I do**

- **Full-stack web:** React, Next.js and TypeScript in front, with Node.js, PostgreSQL, MongoDB and SQLite behind.
- **Desktop and TV apps:** Electron on Windows, Kotlin on Android TV, and C on a PlayStation 5.
- **Low-level work:** virtual machines, Vulkan graphics, video pipelines, and downloads that survive a power cut.
- **AI that does a job:** coding agents, kill detection in gameplay, and tutors that guide instead of giving answers.

**Ten projects, all shown below.** Each has its own page with screenshots, how it works, the hard parts, and an honest list of what isn't finished. The project code stays private — three pieces of it ship as MIT packages on npm, under the table.

| Project | What it is | What's inside |
|---|---|---|
| **[PS5 Store](https://github.com/X3KLE/PS5-Store)** | A homebrew store for the PlayStation 5 | C download engine, React storefront, Node.js and SQLite server |
| **[macOS on an RTX 5060](https://github.com/X3KLE/macOS-on-RTX-5060)** | macOS on a graphics card Apple never supported | QEMU, Vulkan, a Rust port from Linux to Windows |
| **[Orbit IDE](https://github.com/X3KLE/Orbit-IDE)** | A code editor with its own AI agent | Electron, React, TypeScript, agent engine, terminal, git |
| **[ClipForge AI](https://github.com/X3KLE/ClipForge-AI)** | Turns gameplay into an edited montage | Audio analysis, beat detection, AI check, FFmpeg renderer |
| **[OrbitTV](https://github.com/X3KLE/OrbitTV)** | A cable box rebuilt for Android TV | Kotlin, Jetpack Compose, video engine, SQLite |
| **[Cairn](https://github.com/X3KLE/Cairn-Showcase)** | An outdoor map built on open data | Next.js, PostgreSQL and PostGIS, accounts, 26 API routes |
| **[BruinLab](https://github.com/X3KLE/BruinLab)** | A hands-on course about AI | React, eight interactive labs, Hono API |
| **[BruinQuest](https://github.com/X3KLE/BruinQuest)** | A cybersecurity course with an AI tutor | React, Express, MongoDB, 40 API routes |
| **[Outlook Team Manager](https://github.com/X3KLE/Outlook-Team-Manager)** | Many Outlook mailboxes in one window | Electron, Node.js, Microsoft Graph, encrypted tokens |
| **[SynapseLearning](https://github.com/X3KLE/SynapseLearning)** | An AI course for high school students | Astro, TypeScript, hand-built design system |

**Open source.** Three pieces of these projects are published, MIT, with the source and tests in the open:

| Package | What it does | Tests |
|---|---|---|
| **[electron-hardening](https://github.com/X3KLE/electron-hardening)** | `npm i electron-hardening` — locked-down Electron defaults, an origin-checked IPC router, and a static audit CLI with SARIF output. Zero dependencies | 119 unit, 34 inside real Electron |
| **[orbit-agent-core](https://github.com/X3KLE/orbit-agent-core)** | `npm i orbit-agent-core` — the agent loop from Orbit IDE, headless: permission policies, per-turn undo, parallel sub-agents with file locks, MCP wiring | 49 |
| **[clipforge-audio](https://github.com/X3KLE/clipforge-audio)** | `npm i clipforge-audio` — gunshot detection against each recording's own noise floor, beat and drop tracking, beat-synced FFmpeg cuts | 45 |

---

# [PS5 Store](https://github.com/X3KLE/PS5-Store)

**A full storefront for the PlayStation 5, built from scratch.** Browse from the console, a laptop or a phone, press Download, and the PS5 fetches and installs the app itself.

[![PS5 Store on a computer and a phone](images/ps5-store-browse-anywhere.png)](https://github.com/X3KLE/PS5-Store)

![Browsing the store, searching, and opening a homebrew app](images/ps5-store-walkthrough.gif)

*A real recording, sped up 2.5×.*

### Three programs working together

1. **An engine that runs on the PS5.** Written in C, with no framework to lean on. It downloads, checks, unpacks and installs, and keeps going in the background while you do something else.
2. **The storefront.** A React and TypeScript web app that fits a TV, a laptop or a phone. It has a home page with rows and trailers, product pages, search, live downloads, patches and settings.
3. **The server.** Node.js and SQLite, holding about 16,000 store listings, 26 homebrew apps and 376 community patches. Search puts the closest match first and understands initials.

That's about 36,000 lines of code across the three parts.

| One click to install | Search everything |
|---|---|
| ![RetroArch's page with a Download button](images/ps5-store-one-click-install.png) | ![Search results for doom](images/ps5-store-search.png) |
| **376 community patches** | **Media apps and streaming** |
| ![A grid of community game patches](images/ps5-store-community-patches.png) | ![Media and streaming apps](images/ps5-store-media-apps.png) |

### The hard parts

- **Downloads that survive anything.** Every step is written to a journal before it happens, so a crash or power cut picks up where it stopped. A new version only replaces the old one once it's fully downloaded and checked, so you never end up with half an install.
- **60 fps with no graphics acceleration.** The first version drew its whole interface on the PS5 in software. I measured what each kind of drawing cost on the real console, then designed the screens to stay inside that budget.
- **A console that thought it was 2012.** The PS5's clock was wrong, so every secure connection failed. The app now corrects its own clock before it connects.

![The store on three phone screens](images/ps5-store-phone.png)

> Unofficial fan project, not connected to Sony. It runs on my own homebrew-enabled PS5 and isn't released.

**C · SDL2 · React · TypeScript · Node.js · Express · SQLite** · **[See the full project →](https://github.com/X3KLE/PS5-Store)**

---

## [macOS on an RTX 5060](https://github.com/X3KLE/macOS-on-RTX-5060)

**macOS Tahoe running inside Windows 11, with an NVIDIA RTX 5060 drawing the whole desktop.** Apple has never supported this card. The App Store, Safari and Xcode all run, and Xcode has built a sample iPhone app.

[![The macOS desktop running on a Windows PC](images/macos-on-rtx-5060-macos-clean-desktop.png)](https://github.com/X3KLE/macOS-on-RTX-5060)

Getting here took work at two levels:

- **Making macOS boot.** It crashed too early to show an error, so I dumped the virtual machine's memory and read the crash message straight out of it. The cause was two processor answers that disagreed, which led macOS to divide by zero.
- **Making the graphics work on Windows.** The open-source library that turns Apple's graphics commands into Vulkan didn't run there. I added a layer that recreates the Linux memory features it needs, so thousands of lines of Linux code could build on Windows with their logic intact.

Dragging windows still runs at about 30 fps, so speed is the next job. One fix so far cut the data sent to the card from 20–34 GB/s to about 8 GB/s.

**QEMU · Windows Hypervisor Platform · Vulkan · Rust · C**, built on open-source work credited on its page · **[See the full project →](https://github.com/X3KLE/macOS-on-RTX-5060)**

---

## [Orbit IDE](https://github.com/X3KLE/Orbit-IDE)

**A code editor with an AI agent that does real work.** Point it at a project and it reads the code, fixes bugs, asks before each edit and runs the tests.

[![Orbit's agent finding and fixing two bugs](images/orbit-ide-orbit-agent-12x.gif)](https://github.com/X3KLE/Orbit-IDE)

*A real run on a free AI model running on my own PC, sped up 12×.*

It's a complete Windows app of about 19,000 lines:

- **The editor:** files, search, git, a real terminal, tabs, themes, and extensions from the Open VSX store.
- **The agent:** it edits files, runs commands, uses a real browser and connects to outside tools through MCP. It can split a job between helpers that work at the same time, with locks so two never edit one file at once.
- **The controls:** four permission levels, one-click undo for any turn, and a dashboard of tokens and estimated cost.
- **The models:** more than 25 AI providers plus local ones, with an Auto mode that picks a model for each question. Keys are encrypted by Windows.

**Electron · React · TypeScript · Monaco · MCP** · **[See the full project →](https://github.com/X3KLE/Orbit-IDE)**

---

## [ClipForge AI](https://github.com/X3KLE/ClipForge-AI)

**Drop in hours of gameplay and get back a finished kill montage, cut to the beat.**

[![ClipForge AI's editor](images/clipforge-ai-editor.png)](https://github.com/X3KLE/ClipForge-AI)

Behind one button is a full video pipeline:

1. **Find the fights.** It studies the sound 16 thousandths of a second at a time and picks out gunshots by comparing them with that recording's own background noise.
2. **Check the kills.** The best 20 to 30 moments go to Google's Gemini as one short video, so a whole montage takes a single AI request. This step is optional.
3. **Read the music.** It works out each song's tempo, beats and drop.
4. **Plan and render.** Every cut lands on a beat and the best play goes last. It exports 1080p at 60 fps with zooms, slow motion and balanced sound.

All 75 automated tests pass. Some build fake footage with gunshots at known times, then check that ClipForge finds them.

**Electron · JavaScript · FFmpeg · Gemini** · **[See the full project →](https://github.com/X3KLE/ClipForge-AI)**

---

## [OrbitTV](https://github.com/X3KLE/OrbitTV)

**A cable box, rebuilt as an Android TV app and run entirely from a TV remote.** It has a full channel guide, live TV, picture-in-picture, multi-view, on demand, search, sports and favorites.

[![OrbitTV's channel guide](images/orbittv-guide.png)](https://github.com/X3KLE/OrbitTV)

| Live TV | Picture-in-picture |
|---|---|
| ![Live TV with an info banner](images/orbittv-live-tv-banner.png) | ![A second channel in the corner](images/orbittv-picture-in-picture.png) |

Cheap TV sticks are slow, so most of the work is in what you don't see:

- **A guide reader built for huge files.** One public guide unpacks to over 500 MB with 1.1 million listings. Mine scans the raw bytes and skips everything you don't need, so the picture doesn't stutter.
- **One picture that never restarts.** The same video view moves and resizes under every screen, so opening the guide doesn't black out the channel.
- **Streams that fix themselves.** If a channel drops or stalls, the app reconnects, tries another feed, or slows playback by 2% to build up a cushion.

About 22,000 lines of Kotlin, including 109 tests. The channels shown are made up, and DVR is only designed so far.

**Kotlin · Jetpack Compose · Media3 · SQLite · Coroutines** · **[See the full project →](https://github.com/X3KLE/OrbitTV)**

---

## [Cairn](https://github.com/X3KLE/Cairn-Showcase)

**An outdoor map for hikers and explorers, built entirely on open data.** [Try the live site →](https://cairn-gold-seven.vercel.app)

[![Topographic map of Yosemite Valley with the layers panel](images/cairn-showcase-map-layers.png)](https://github.com/X3KLE/Cairn-Showcase)

Seven map styles, 3D terrain, trails, public land, weather, elevation and route planning, from sources such as the USGS, the Forest Service and NOAA. Behind the map is a full web platform:

- **Accounts:** email and Google sign-in, email verification, password reset, session management and account deletion.
- **Data:** a PostgreSQL database with PostGIS for places, routes, collections and sharing, plus GPX import and export.
- **Security:** every outside request goes through one guarded client that blocks attempts to reach private networks.
- **A cost circuit breaker:** it cuts off any paid map service before it can run up a bill.
- **430 automated tests**, 136 of which need a live database to run. One walks through every API route and fails if any is missing its login check or rate limit.

**Next.js · React · TypeScript · Prisma · PostgreSQL and PostGIS · MapLibre** · **[See the full project →](https://github.com/X3KLE/Cairn-Showcase)**

---

## [BruinLab](https://github.com/X3KLE/BruinLab)

**A free course that teaches high school students how AI works and when to trust it.**

[![BruinLab's Training-Data Lab](images/bruinlab-training-data-lab.png)](https://github.com/X3KLE/BruinLab)

You learn by breaking things. One lab trains a model that scores 75% until you find the farm it always gets wrong. In another, you draw Xs and Os to teach a model, then try to fool it.

- **The course:** twelve lessons, eight labs, a final challenge, XP, ranks and thirteen badges, with cited sources.
- **The server:** a small API for live AI, with rate limits, a check for personal information, and no raw IP addresses kept. Live AI is built but switched off.
- **The quality checks:** 92 unit tests, plus browser and accessibility tests and a scan that stops the build if a secret key slips in.

**React · TypeScript · Tailwind CSS · Hono · Playwright · nginx on AWS** · **[See the full project →](https://github.com/X3KLE/BruinLab)**

---

## [BruinQuest](https://github.com/X3KLE/BruinQuest)

**A cybersecurity course that feels like a game, with an AI tutor built in.**

[![BruinQuest's dashboard](images/bruinquest-dashboard.png)](https://github.com/X3KLE/BruinQuest)

- **For students:** five units, quizzes, streaks, levels, a leaderboard, and a study schedule that exports to your calendar.
- **Behind it:** an Express API with 40 routes and a MongoDB database covering users, lessons, quizzes, progress, friends and study groups.
- **Security to match the subject:** email verification, two-step sign-in with trusted devices, hashed passwords, rate limits, and protection against database injection.
- **An admin panel** for managing users and roles.

**React · TypeScript · Tailwind CSS · Express · MongoDB · Gemini** · **[See the full project →](https://github.com/X3KLE/BruinQuest)**

---

## [Outlook Team Manager](https://github.com/X3KLE/Outlook-Team-Manager)

**One window for a whole list of Outlook mailboxes.** See which accounts are healthy, open any inbox and read the mail, without signing in and out.

[![An account list, an inbox and an open email side by side](images/outlook-team-manager-inbox.png)](https://github.com/X3KLE/Outlook-Team-Manager)

*The accounts and messages are made up.*

- **Always up to date:** a background checker visits every account every five minutes and marks it green, yellow or red.
- **Stays signed in:** it renews access quietly, and can tell "Microsoft asked us to slow down" from "this sign-in expired".
- **Careful with mail:** access is read-only, saved tokens are encrypted, and each email opens in a sealed frame with its scripts blocked.

It's a personal tool. Accounts are added by an automated sign-in that uses a saved list of logins, which its page explains.

**Electron · Node.js · Express · Microsoft Graph** · **[See the full project →](https://github.com/X3KLE/Outlook-Team-Manager)**

---

## [SynapseLearning](https://github.com/X3KLE/SynapseLearning)

**An AI course designed to feel like a good magazine instead of a textbook.**

[![The temperature slider changing how likely each word is](images/synapselearning-temperature.gif)](https://github.com/X3KLE/SynapseLearning)

The Next-Token Explorer lets you move the "temperature" and watch an AI's word choices go from predictable to random, using the same kind of math real models use.

- **Designed by hand:** separate light and dark themes, with no templates or website builders.
- **Private by design:** there are no accounts, and progress stays in your browser. A backup code moves it to another device.
- **Checked automatically:** lessons are validated when the site builds, every internal link is tested, and 42 automated tests pass.

This one is early. The design, the progress system, the first lesson and the first lab are done, out of sixteen planned lessons.

**Astro · TypeScript · MDX · Vercel** · **[See the full project →](https://github.com/X3KLE/SynapseLearning)**

---

## How I work

I pick the problems, design the products, and test them on real hardware. I make the architecture and design calls, debug what breaks, and decide what ships. I use AI tools the way most engineers use an IDE — they speed up the work, but the decisions and the final product are mine.

## Get in touch

Have a question or an idea? [Open an issue here](https://github.com/X3KLE/X3KLE/issues/new) and I'll see it.
