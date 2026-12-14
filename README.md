<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.webp">
  <img src="assets/hero-light.webp" alt="Suhail Siyad, software engineer: desktop AI apps, research tools, Android and the web" width="100%">
</picture>

I build software that people actually use day to day: a desktop AI assistant used by a researcher writing a thesis in Arabic, a market scanner I trade with every morning, a pipeline that writes, voices and edits YouTube videos on its own, and close to a hundred websites for businesses and contests.

Most of my code lives in private repositories. The notes below say what each project does and how it is built. A walkthrough or a code review session is available on request.

<p align="center"><img src="assets/divider-summer.webp" width="100%" alt=""></p>

### Selected work

<table>
  <tr>
    <td width="50%"><img src="assets/card-lumen.webp" alt="Lumen, a desktop AI assistant, answering a question about a research paper"><br><b>Lumen</b> · desktop AI for academic work</td>
    <td width="50%"><img src="assets/card-pennyscan.webp" alt="PennyScan's live breakout radar for small-cap stocks"><br><b>PennyScan</b> · small-cap research and breakout radar</td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/card-orbnova.webp" alt="ORB NOVA's studio library of published space videos"><br><b>ORB NOVA</b> · automated space-science video studio</td>
    <td width="50%"><img src="assets/card-wildguard.webp" alt="WildGuard Kerala's landing page"><br><b>WildGuard Kerala</b> · wildlife intrusion detection</td>
  </tr>
</table>

**Lumen**: a desktop AI assistant for academic work, for Windows
<br><sub>Electron · plain JavaScript · Cloudflare Workers · ~57k lines · 270+ test files · 50+ releases in five weeks</sub>

Chats in Arabic (including Darija), French and English. It edits files in a sandboxed workspace, writes finished Word and PDF documents up to thesis length with real references, and answers from a personal library of papers using OCR and cited passages. The renderer never sees an API key. Keys are encrypted with Windows DPAPI and sit behind a strict CSP. Friends get the app through my own installer and update channel: a Cloudflare Worker proxy with per-user limits, updates delivered in chunks through KV, and one-command rollback.

**PennyScan**: a research tool for US small-cap stocks
<br><sub>Next.js 16 · React 19 · TypeScript · Python · GitHub Actions</sub>

Live movers, a breakout radar, SEC dilution checks and news scoring, fed by Finnhub WebSockets, Alpaca, Nasdaq and EDGAR. Its scoring model was trained in Python and ported to TypeScript, with the two matching to six decimals, then checked walk-forward on 15,000+ real flags. A GitHub Actions job records fresh data every trading day. The most useful result was a negative one: buying every flag loses money after costs, so the app tells you when to skip a trade, not just when to take one.

**ORB NOVA**: an automated studio for a space-science YouTube channel
<br><sub>Python · Flask · FFmpeg · Colab GPUs · several LLM and TTS backends</sub>

Picks topics, researches them, works the physics out in code before any script is written, writes for the ear, voices the narration, and plans footage sentence by sentence from a tagged library of ~6,000 public-domain clips. Then it mixes to broadcast loudness and renders. Scripts, voices and visuals are chosen by blind A/B tests with shuffled labels, not by taste alone.

**WildGuard Kerala**: wildlife intrusion detection (MCA capstone)
<br><sub>YOLO · Django · Hugging Face Spaces</sub>

Spots elephants, tigers, leopards, wild boars and bears in camera and video feeds near villages and farmland, and raises an alert. I handled everything from dataset curation and training through to the web app and deployment.

<p align="center"><img src="assets/divider-monsoon.webp" width="100%" alt=""></p>

### Smaller things that work well

<img src="assets/dock.webp" alt="App icons: DocPocket, Squish, Glossa, DramaShelf, VoiceType, Football TV and Control Panel" width="100%">

| Project | What it does |
|---|---|
| **DocPocket** | PDF editor and converter that works offline on Android and iOS: MuPDF and Tesseract compiled to WebAssembly |
| **Squish** | Hardware-aware image and video compressor: website, Android and iOS |
| **Glossa** | Subtitles for Algerian, Moroccan and Tunisian Darija videos: transcribe, translate, burn in |
| **DramaShelf** | Android app for short-form drama with search and a fast catalogue |
| **VoiceType** | Offline dictation for Windows: double-tap Ctrl, a 0.6B streaming speech model running on the CPU |
| **Revamplio** | Website audit SaaS: Playwright captures, rubric-based scoring, Django |
| **Discord summarizer** | A bot that summarises busy channels and runs polls, trivia and a yearly "Wrapped" |
| **Control Panel** | One local page that starts, stops and watches every dev server I run |

<p align="center"><img src="assets/divider-dusk.webp" width="100%" alt=""></p>

### Websites

Static and lightly interactive sites built for clients, redesign proposals and contest entries. All of them are live on GitHub Pages or their own domain.

<img src="assets/websites.webp" alt="Twelve of the live websites" width="100%">

**On their own domains:** [alleppeyhomes.com](https://alleppeyhomes.com/) · [mdicera.com](http://www.mdicera.com/) · [theprimebyte.com](https://theprimebyte.com/)

<details>
<summary><b>Health and wellness</b> (8)</summary>

| Site | |
|---|---|
| [Klinika Dentystyczna](https://vulcan-byte-alt.github.io/dental/) | Dental clinic, Poland |
| [uśmiech](https://vulcan-byte-alt.github.io/usmiech/) | Family dentistry, Poland |
| [ORTOPECTUS](https://vulcan-byte-alt.github.io/ORTOPECTUS/) · [v2](https://vulcan-byte-alt.github.io/ORTOPECTUS-2/) | Thoracic surgery clinic, Spanish |
| [Oxycure Technologies](https://vulcan-byte-alt.github.io/OxyCure/) | Medical devices |
| [CREST.PET](https://vulcan-byte-alt.github.io/Pet/) | Pet care |
| [Echange de Massage](https://vulcan-byte-alt.github.io/echangedemassage/) | Massage exchange, French |
| [Sweet Indulgence](https://vulcan-byte-alt.github.io/Keto/) | Keto bakery |
</details>

<details>
<summary><b>Hospitality, travel and food</b> (11)</summary>

| Site | |
|---|---|
| [The Valorian](https://vulcan-byte-alt.github.io/valorian/) | Luxury hotel, West Hollywood |
| [SixStar Cruises](https://vulcan-byte-alt.github.io/sixstar/) | Luxury cruise specialist |
| [Five Star World Agency Network](https://vulcan-byte-alt.github.io/fivestar/) | Freight forwarding network |
| [RISE Program](https://vulcan-byte-alt.github.io/inflight_flix/) | In-flight passenger programme |
| [SkyHolidays audit](https://vulcan-byte-alt.github.io/sky-holidays/) | Performance audit report |
| [Swiss Railway Timetable](https://vulcan-byte-alt.github.io/train/) | Timetable lookup |
| [DataCaboose](https://vulcan-byte-alt.github.io/train-data-project/) | Rail data project |
| [Food Strategy Dubai](https://vulcan-byte-alt.github.io/food_strategy/) | Foodservice design consultancy |
| [Zentucky Fried Chicken](https://vulcan-byte-alt.github.io/ZentuckyFried/) | Restaurant |
| [Horecagemak](https://vulcan-byte-alt.github.io/HorecaGemak/) | Refrigerated counters, Dutch |
| [QRMenuHub](https://vulcan-byte-alt.github.io/QR_Menu/) | Digital menus |
</details>

<details>
<summary><b>Property and construction</b> (10)</summary>

| Site | |
|---|---|
| [Roca Group](https://vulcan-byte-alt.github.io/construction2/) | Construction |
| [BHocking Constructions](https://vulcan-byte-alt.github.io/BHocking/) | Building services |
| [HIG Companies](https://vulcan-byte-alt.github.io/HIG/) | Construction group |
| [Home Futures](https://vulcan-byte-alt.github.io/orishiuri/) | Residential development |
| [Elite Immobiliare](https://vulcan-byte-alt.github.io/Immobiliare/) | Real estate, Italian |
| [Tala Properties](https://vulcan-byte-alt.github.io/Tala_Properties/) | Real estate |
| [CRE Holdings](https://vulcan-byte-alt.github.io/CRE-Holdings/) | Commercial real estate |
| [Heritage Partners](https://vulcan-byte-alt.github.io/HeritagePartners/) | Investment partners |
| [Self-Storage Awards](https://vulcan-byte-alt.github.io/Best_Local_Storage/) | Industry awards |
| [Industrial Welding](https://vulcan-byte-alt.github.io/Borucular/) | Welding services |
</details>

<details>
<summary><b>Finance, trading and tech</b> (17)</summary>

| Site | |
|---|---|
| [StockWire X](https://vulcan-byte-alt.github.io/stockwirex/) | ASX financial news |
| [FirmCompare](https://vulcan-byte-alt.github.io/Prop-Firm/) | Prop firm and broker comparison |
| [KAPITAL](https://vulcan-byte-alt.github.io/kapital/) · [Kapital LLC](https://vulcan-byte-alt.github.io/kapital1/) | Investment management |
| [Quantumcona](https://vulcan-byte-alt.github.io/QuantumCona/) | Trading solutions |
| [Sueno VC](https://vulcan-byte-alt.github.io/Sueno-Venture/) | Venture capital |
| [Corefinity](https://vulcan-byte-alt.github.io/Corefinity_/) · [setup wizard](https://vulcan-byte-alt.github.io/corefinity/) | Managed cloud and Magento hosting |
| [NUBEX Cloud](https://vulcan-byte-alt.github.io/NUBEX/) | Cloud services |
| [S3A Technologies](https://vulcan-byte-alt.github.io/S3A_technologies/) | IT services |
| [Effective AI](https://vulcan-byte-alt.github.io/effective_ai/) | AI for small businesses |
| [DomainScout](https://vulcan-byte-alt.github.io/DomainScout/) | Domain search |
| [Quizify](https://vulcan-byte-alt.github.io/SaaS/) | Assessment platform |
| [PIET Energy](https://vulcan-byte-alt.github.io/piet/) | Energy platform |
| [WatchDog](https://vulcan-byte-alt.github.io/WtachDog/) | Home battery backup |
| [BRIGHTSTAR](https://vulcan-byte-alt.github.io/BRiGHTSTAR/) | Solar and electronics |
| [Winlandia.io](https://vulcan-byte-alt.github.io/Winlandio/) | iGaming news, Finnish |
</details>

<details>
<summary><b>Agencies, brands and services</b> (30)</summary>

| Site | |
|---|---|
| [Digital Agency](https://vulcan-byte-alt.github.io/Agency/) | Agency |
| [SuperHub](https://vulcan-byte-alt.github.io/SuperHub/) | Digital marketing |
| [Jitware](https://vulcan-byte-alt.github.io/jitware/) | Online growth, Dutch |
| [Aetherius Solutions](https://vulcan-byte-alt.github.io/simple/) | Web studio |
| [DWA & More](https://vulcan-byte-alt.github.io/wow/) | Digital studio |
| [Real Talk Results](https://vulcan-byte-alt.github.io/RealTalk/) | Business coaching |
| [100 Clients Challenge](https://vulcan-byte-alt.github.io/onehundred/) | Campaign landing page |
| [Affiliate Warehouse](https://vulcan-byte-alt.github.io/Affiliate-Warehouse/) · [v1](https://vulcan-byte-alt.github.io/affliate_warehouse/) | Trade pricing accounts |
| [A1 Approved](https://vulcan-byte-alt.github.io/A1/) | Warranty services |
| [contact heroes](https://vulcan-byte-alt.github.io/Corporate/) | Call centre, Hamburg |
| [NonProfit.xyz](https://vulcan-byte-alt.github.io/NonProfit/) | Non-profit |
| [Seemy](https://vulcan-byte-alt.github.io/seemy-luxury/) | Eyewear |
| [CORSA](https://vulcan-byte-alt.github.io/Corsa/) | Automotive care |
| [Sikhest Performance](https://vulcan-byte-alt.github.io/sikhest/) | Tyres, wheels and lift kits |
| [Tirebase](https://vulcan-byte-alt.github.io/TireBase/) | Tyre shop |
| [XL Coatings](https://vulcan-byte-alt.github.io/xl_paints/) | Nano coatings |
| [Kustom Signs](https://vulcan-byte-alt.github.io/Kustom/) · [OK](https://vulcan-byte-alt.github.io/Kustom_Designs/) | Sign making |
| [Hotrod Fades](https://vulcan-byte-alt.github.io/hotrod/) | Barbershop |
| [Packed With Goodness](https://vulcan-byte-alt.github.io/pixel_perfect/) | Food brand |
| [Western States Productions](https://vulcan-byte-alt.github.io/cowboy/) | Team sorting events |
| [Anthony Duran](https://vulcan-byte-alt.github.io/AnthonyDuran/) | Golf consultancy |
| [Dan Chan](https://vulcan-byte-alt.github.io/Dan_Chan/) | Mentalist |
| [Derrick Kwa](https://vulcan-byte-alt.github.io/Derrick-Kwa/) | Creator |
| [Dynamo FC](https://vulcan-byte-alt.github.io/football/) · [FC Coins](https://vulcan-byte-alt.github.io/fut/) | Football club and store |
| [Aurora](https://vulcan-byte-alt.github.io/aurora/) | Event page |
| [QREW System](https://vulcan-byte-alt.github.io/Backend_Inspired/) | Access portal concept |
</details>

<details>
<summary><b>Dashboards and data</b> (13)</summary>

A set of redesigns for a project portfolio tool, plus analytics and graph work.

| Site | |
|---|---|
| [Portfolio](https://vulcan-byte-alt.github.io/Modern-PPM-Dashboard-Redesign/) · [Project](https://vulcan-byte-alt.github.io/Modern-Project-Dashboard-Redesign/) · [Tasks](https://vulcan-byte-alt.github.io/Modern-PPM-Dashboard-Redesign1/) | PPM dashboards |
| [Key dates](https://vulcan-byte-alt.github.io/Modern-Power-BI-Dashboard-Redesign2/) · [Overview](https://vulcan-byte-alt.github.io/Modern-Power-BI-Dashboard-Redesign/) · [Modern](https://vulcan-byte-alt.github.io/power_bi/) | PPM reporting |
| [Risk report](https://vulcan-byte-alt.github.io/PPM-Online-Risk-Report-Redesign/) · [Month behind](https://vulcan-byte-alt.github.io/PPM-Online---Month-Behind-Redesign-/) | PPM reports |
| [Resource assignments](https://vulcan-byte-alt.github.io/Modern-Resource-Assignments-Dashboard/) · [Resource overview](https://vulcan-byte-alt.github.io/Modern-Resource-Overview-Dashboard/) | Resourcing |
| [Gantt chart](https://vulcan-byte-alt.github.io/Modern-Gantt-Chart-with-Light-Green-Theme/) | Scheduling |
| [SalesIQ](https://vulcan-byte-alt.github.io/DashBoard/) | Sales analytics |
| [Planar graph visualizer](https://vulcan-byte-alt.github.io/Planar/) | Triangulated planar graphs |
</details>

<p align="center"><img src="assets/divider-mist.webp" width="100%" alt=""></p>

### How I work

- **Measure before deciding.** Model choices, voices and trading rules are settled with held-out data and blind comparisons, and I write down the results that didn't work too.
- **Security from the start.** Keys stay out of renderers and repositories, local servers check their Host header and use per-run tokens, and anything uploaded is treated as untrusted.
- **Ship to real users.** Lumen went through 50+ releases driven by a real user's bug reports, each traced back to what they saw on screen.
- **Spend little on compute.** Free tiers with key rotation and health checks, prompt caching that cut cost per conversation by more than half, and rented GPUs only when a job needs one.

<sub>JavaScript · TypeScript · Python · Kotlin · Node · Electron · Next.js · React · Django · Flask · FFmpeg · WebGL · Cloudflare Workers · GitHub Actions</sub>
