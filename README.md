<a href="https://portfolio-ram-sharma.netlify.app">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <img src="assets/hero-light.svg" width="100%" alt="Ram Sharma, Software Engineer. Full-stack breadth. Systems depth.">
  </picture>
</a>

<p align="center">
  <br>
  <a href="https://portfolio-ram-sharma.netlify.app"><b>Portfolio</b></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://drive.google.com/uc?export=download&id=1eqQsJ0T6aGdLDH_W2ls8vCMuofftte2c"><b>Résumé</b></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://www.linkedin.com/in/ram-sharma-20rs02/"><b>LinkedIn</b></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="mailto:sharmaram2504@gmail.com"><b>Email</b></a>
  <br><br>
</p>

I build software across the whole stack and go deepest on the systems underneath it. I learn those systems by writing them: a stock exchange, a chess engine, an arcade runtime, an encrypted desktop that lives in a browser tab.

I spend the most care on the decisions that are **expensive to undo**: data models, API boundaries, where state lives, and what happens when something fails.

Right now I'm a **Forward Deployed Engineer at Indira Securities**, building the automation behind capital-markets operations.

## Selected work

<a href="https://github.com/sharmaram25/Stock-Exchange">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/exchange-dark.svg">
    <img align="right" width="380" src="assets/exchange-light.svg" alt="Three machines keep the same log. The leader is killed and another takes over with every order">
  </picture>
</a>

### Replay Exchange

A simulated stock exchange that keeps every order it has answered, even when the machine running it dies. I wrote the matching engine, the write-ahead log, the Raft consensus and the FIX 4.4 gateway without a library for any of them. Its failure simulator crashed 8,000 random clusters more than 120,000 times in one run and lost no answered order.

`Java` `Spring Boot` `PostgreSQL` `React` `TypeScript`

**[Crash it yourself](https://sharmaram25.github.io/Stock-Exchange/)** &nbsp;·&nbsp; [Source](https://github.com/sharmaram25/Stock-Exchange)

<br clear="both">

<a href="https://github.com/sharmaram25/Chess-App-Android">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/chess-dark.svg">
    <img align="right" width="380" src="assets/chess-light.svg" alt="An alpha-beta search tree with the best line highlighted and pruned branches cut">
  </picture>
</a>

### Ivory Chess

An Android chess app with an engine I wrote from scratch: alpha-beta search, static exchange evaluation, late move reductions and a bitboard evaluation. The latest engine took 66.7% of the points in 60 games against its predecessor, a gain of about 120 Elo. It works entirely offline.

`Kotlin` `Jetpack Compose` `Coroutines`

**[Download](https://github.com/sharmaram25/Chess-App-Android/releases/latest)** &nbsp;·&nbsp; [Source](https://github.com/sharmaram25/Chess-App-Android)

<br clear="both">

<a href="https://gitfront.io/r/sharmaram25/3kQ2vYqbHaDP/Major-Project/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/student-success-dark.svg">
    <img align="right" width="380" src="assets/student-success-light.svg" alt="94.78% accuracy struck out, replaced by 0.941 ROC-AUC on students the model never trained on">
  </picture>
</a>

### Student Success Intelligence

Flags students at risk of dropping out, and shows why, while there is still time to help. An early version scored 94.78% accuracy. I traced that to label leakage, withdrew the number and rebuilt the evaluation. The rebuilt model reaches 0.941 ROC-AUC by the end of semester two.

`Python` `XGBoost` `TreeSHAP` `FastAPI` `React`

**[Source and model card](https://gitfront.io/r/sharmaram25/3kQ2vYqbHaDP/Major-Project/)**

<br clear="both">

<a href="https://github.com/sharmaram25/MySecurePass">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mysecurepass-dark.svg">
    <img align="right" width="380" src="assets/mysecurepass-light.svg" alt="A vault sealed in turn by Argon2id, AES-256-GCM and the Android Keystore">
  </picture>
</a>

### MySecurePass

A password manager and passkey provider for Android that can't go online. It never asks for the internet permission, and CI rejects any build that adds it. A key held in the Android Keystore ties the vault to one phone, so a copied file is useless anywhere else.

`Kotlin` `Jetpack Compose` `Argon2id` `AES-256-GCM` `WebAuthn`

**[Download](https://github.com/sharmaram25/MySecurePass/raw/main/MySecurePass.apk)** &nbsp;·&nbsp; [Source](https://github.com/sharmaram25/MySecurePass)

<br clear="both">

<a href="https://github.com/sharmaram25/AetherOS">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/aetheros-dark.svg">
    <img align="right" width="380" src="assets/aetheros-light.svg" alt="A desktop window whose contents turn into ciphertext at the storage boundary">
  </picture>
</a>

### AetherOS

A private desktop that runs in a browser tab. Every file and note is encrypted on your device before it reaches storage, and its assistant can run a language model on your own GPU, so prompts never leave the browser. Beneath the 19 built-in apps sit a window manager, a copy-on-write file system with version history, and a sandbox that checks permissions on every call.

`TypeScript` `React` `Zustand` `WebCrypto` `WebGPU` `IndexedDB`

**[Open it](https://aether-webos.netlify.app/)** &nbsp;·&nbsp; [Source](https://github.com/sharmaram25/AetherOS)

<br clear="both">

<a href="https://github.com/sharmaram25/Arcadia">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/arcadia-dark.svg">
    <img align="right" width="380" src="assets/arcadia-light.svg" alt="A pixel spaceship drawn in code above a synthesised square wave">
  </picture>
</a>

### Arcadia

29 original arcade games on a runtime of about 1,300 lines, with no game engine or library behind it. The simulation runs at a fixed 60 Hz. There are no sprite sheets and no audio files: every image is drawn, and every sound synthesised, in code.

`TypeScript` `Canvas 2D` `Web Audio` `Next.js`

**[Play it](https://arcadia-web-arcade.netlify.app/)** &nbsp;·&nbsp; [Source](https://github.com/sharmaram25/Arcadia)

<br clear="both">

<a href="https://github.com/sharmaram25/BuildIt-Portfolio-Builder">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/buildit-dark.svg">
    <img align="right" width="380" src="assets/buildit-light.svg" alt="One structured document feeding both a website and a résumé">
  </picture>
</a>

### BuildIt

Write your career once and get a website and a résumé that stay in sync. There is no backend, it works offline, and each site exports as a single HTML file. Pick any accent colour you like: 24,480 automated checks confirm the text stays readable at WCAG AA.

`React` `Vite` `IndexedDB` `Service Worker`

**[Open it](https://buildit-portfolio-builder.netlify.app/)** &nbsp;·&nbsp; [Source](https://github.com/sharmaram25/BuildIt-Portfolio-Builder)

<br clear="both">

### Also built

- **[Vault](https://github.com/sharmaram25/Vault--Secure-Storage)**: Windows password vault that encrypts every save with two ciphers and can bind the file to one PC's TPM. `C#` `.NET` `libsodium`
- **[The Writer's Archive](https://writers-archive.netlify.app/)**: publishing platform for Hindi and Urdu poetry, with an editor's studio behind it and access enforced by Postgres row-level security. `React` `Supabase` `Postgres`
- **[Classic Snake](https://github.com/sharmaram25/Snake-Game-C-language-)**: native Windows game with a batched renderer that needs about 20 draw calls a frame. `C++17` `SDL2`
- **[JobFit](https://ml-jobfit.streamlit.app/)**: matches a résumé against 2,942 roles learned from 1.3 million job postings, and shows the skill gaps. The right role is in its top five for 68.5% of held-out postings. `Python` `SciPy` `Streamlit`
- **[The Multiverse](https://the-multiverse.netlify.app/)**: website-planning workspace with a brief, sitemap, page builder and design tokens. `Next.js` `Three.js`
- **[Note-Craft](https://github.com/sharmaram25/Note-Craft)**: offline Markdown notes with full-text search and plain-language reminders, in a 3.4 MB APK. `Kotlin` `Room + FTS4`
- **[EduBuddy](https://github.com/sharmaram25/Edu-Buddy)**: offline student planner for classes, attendance, deadlines and money. `Kotlin` `Room`
- **[The Watchlist](https://project-watchlist.netlify.app/)**: film discovery by mood, with a charades game for the evening. `React` `TMDB`
- **[BrightSide](https://bright-side.netlify.app/)**: installable weather app that opens offline, under a sky drawn in code. `React` `TypeScript` `Canvas 2D`
- **[DataViz](https://github.com/sharmaram25/DataViz)**: cleans, tests and charts a dataset without code, then exports the steps as a pandas script. `Python` `DuckDB` `Plotly`

## Experience

**Indira Securities** · Forward Deployed Engineer · *Sep 2026 – present*<br>
Took exchange-file uploads and data backups from manual work to production pipelines in Python and Apache Airflow. I map how departments run, build the automation that follows, and train the people who use it.

**Quickdoot** · Junior Developer · *Jan – Apr 2026*<br>
Shipped React Native apps for the customers and riders of a two-sided delivery platform.

**Posterity** · Operations Automation Intern · *Jun – Sep 2025*<br>
Built and shipped AlumniPulse, the company's alumni portal, in Next.js and MySQL. Its CI/CD pipeline on DigitalOcean cut deploy time by 60%. Also automated client meeting scheduling in the company's Ruby on Rails system, from the first message and NLP-read replies to the booked meeting.

## Recognition

- **Winner, Internal Smart India Hackathon 2024**, leading a team of six.
- **Published:** *Generative AI for Healthcare: Applications, Challenges, and Ethical Considerations*, IJSREM, December 2024.
- **President, CODICIAN Tech Club** (2024–26): more than 15 events for over 200 members.

## How I work

- **Data model first.** The schema decides what the system can do later.
- **Own it to production.** Package it, automate the release, and keep it running.
- **Design security in.** The safest permission is the one never requested.
- **Keep the interface responsive.** Heavy work stays off the main thread.

## Tools

<table>
  <tr><td><b>Interface</b></td><td>TypeScript, React, Next.js, React Native, Kotlin, Jetpack Compose, Tailwind CSS, Three.js, PWAs</td></tr>
  <tr><td><b>Services</b></td><td>Python, FastAPI, Django, Node.js, Express, Ruby on Rails, C#, .NET, Java, Spring Boot, WebSockets, FIX</td></tr>
  <tr><td><b>Data</b></td><td>PostgreSQL, MySQL, MongoDB, SQLite, IndexedDB, Supabase, Firebase</td></tr>
  <tr><td><b>Automation</b></td><td>Apache Airflow, Power Automate, Copilot Studio, pandas</td></tr>
  <tr><td><b>Infrastructure</b></td><td>Docker, GitHub Actions, Nginx, Prometheus, Grafana, AWS, DigitalOcean, Linux</td></tr>
  <tr><td><b>Testing</b></td><td>Vitest, Playwright, JUnit, jqwik, Robolectric, xUnit, pytest</td></tr>
  <tr><td><b>Systems and security</b></td><td>C++, SDL2, Raft, write-ahead logging, Argon2id, AES-256-GCM, libsodium, TPM 2.0, passkeys (WebAuthn), OAuth2, row-level security</td></tr>
  <tr><td><b>Machine learning</b></td><td>XGBoost, TreeSHAP, scikit-learn, TensorFlow, CUDA, on-device LLMs</td></tr>
</table>

## Have something hard to build?

Write to me at **[sharmaram2504@gmail.com](mailto:sharmaram2504@gmail.com)**.

Away from the keyboard I write and take photographs. Both are practice in paying attention to people, and good software needs the same.
