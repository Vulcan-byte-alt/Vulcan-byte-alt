<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.webp">
  <img src="assets/hero-light.webp" alt="Suhail Siyad, software engineer: desktop AI apps, research tools, Android and the web" width="100%">
</picture>

Hi, I'm Suhail. Glad you found your way here. Let me show you what I've been working on.

Most of my projects started as a fix for something that bugged me or a friend. Now that anyone can build an app in an afternoon with AI tools, I care about what a prompt can't give you: a bespoke look and the small details. I'll sit with a screen for hours until it's right.

I've been freelancing since 2023 and finished my Master's in Computer Applications in 2026.

If you're here for design, websites or anything visual, my portfolio shows that side best: **[suhailsiyad.com](https://suhailsiyad.com)**

<p align="center"><img src="assets/divider-summer.webp" width="100%" alt=""></p>

### Selected work

<table>
  <tr>
    <td width="50%"><img src="assets/card-lumen-v2.webp" alt="Lumen, a desktop AI assistant, answering a question about a research paper"><br><b>Lumen</b> · desktop AI for academic work</td>
    <td width="50%"><img src="assets/card-orbnova.webp" alt="ORB NOVA's studio library of published space videos"><br><b>ORB NOVA</b> · automated space-science video studio</td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/card-pennyscan.webp" alt="PennyScan's live breakout radar for small-cap stocks"><br><b>PennyScan</b> · small-cap research and breakout radar</td>
    <td width="50%"><img src="assets/card-wildguard.webp" alt="WildGuard Kerala's landing page"><br><b>WildGuard Kerala</b> · wildlife intrusion detection</td>
  </tr>
</table>

<img src="assets/title-lumen-v2.webp" alt="Lumen" width="100%">

A desktop AI that writes full-length theses in Arabic, English and French, properly typeset and cited from real academic sources, and tested in all three languages. I built it for a friend: 57,000 lines of code, 52 releases in five weeks, and my own server and update system behind it.

`Electron` `JavaScript` `Cloudflare Workers`

<details>
<summary>What makes it special</summary>

- **It writes the finished document, not just replies.** Word and PDF files up to full thesis length, properly typeset in Arabic, with references pulled from academic sources like CORE, Zenodo and Europe PMC, so the citations exist.
- **It reads your own papers.** Even scanned PDFs go through offline OCR in Arabic, French and English, and every answer points to the passage it came from.
- **It speaks the way people actually write.** Moroccan and Algerian Darija in Arabic or Latin letters, plus French and English, with the whole interface mirrored right to left.
- **Nothing sensitive on the user's PC.** Requests go through my own Cloudflare Worker with per-user limits, API keys stay encrypted, and the app window is sandboxed.
- **Its own release system.** 52 updates in five weeks, delivered in chunks with one-command rollback. Each one chased something I wasn't happy with yet: a reply that felt slow, an Arabic PDF that wasn't typeset quite right, a screen that looked a little off. It even changes its look with the seasons.

</details>

<img src="assets/title-orbnova-v2.webp" alt="ORB NOVA" width="100%">

A YouTube channel that runs itself. One command, and it researches a space topic, works out the physics, writes the script, narrates it and edits the finished video, using models I run on my own GPU and on rented A100s.

`Python` `FFmpeg` `LLMs`

<details>
<summary>How the pipeline works</summary>

- **Facts first.** It researches the topic and works the physics out in Python before any script exists, so the numbers on screen are right.
- **Scripts compete.** Several models write competing scripts and blind-judge each other.
- **Heavy lifting on rented GPUs.** On Colab it voices the narration with IndexTTS-2, which won my blind listening tests. There I also fine-tuned a backup voice model, had a vision model on an A100 tag 6,400 clips, generated stills and AI footage, and rendered black holes and planets in Blender.
- **Checked shot by shot.** Every shot is planned sentence by sentence and checked for the wrong planet, then mixed to broadcast loudness.
- **One place to run it.** All from a glass studio dashboard I designed.

</details>

<img src="assets/title-pennyscan-v2.webp" alt="PennyScan" width="100%">

My own trading terminal for US penny stocks. It watches every mover live, gives each one its odds of running 20% before it drops 10%, and hands me an entry, a target and an exit.

`Next.js` `TypeScript` `Python`

<details>
<summary>How it works</summary>

- **Built for my hours.** I trade from India, so my market opens in the evening.
- **Live odds.** It works out the odds that a stock runs 20% before it drops 10%, using a model I trained and tested on 15,000 past breakouts.
- **A full plan per pick.** Each one comes with an entry, a target and an exit.
- **Reads the story behind the move.** News and SEC filings tell me whether a deal is driving it or a share offering is about to sink it.

</details>

<img src="assets/title-wildguard-v2.webp" alt="WildGuard Kerala" width="100%">

Elephants getting into farms is a big problem in Kerala. For my MCA project I trained a model on 11,000 images to spot elephants, tigers, leopards, boars and bears on camera. It only sends an alert when it's sure enough to be worth waking someone up.

`YOLO` `Django`

<p align="center"><img src="assets/divider-monsoon.webp" width="100%" alt=""></p>

### Smaller things

<img src="assets/dock.webp" alt="App icons: DocPocket, Squish, Glossa, DramaShelf, VoiceType, Football TV and Control Panel" width="100%">

| Project | What it does |
|---|---|
| **DocPocket** | Offline PDF editor for Android and iOS |
| **Squish** | Image and video compressor |
| **Glossa** | Subtitles for Darija videos |
| **DramaShelf** | Short-drama app for Android |
| **VoiceType** | Offline dictation for Windows |
| **Revamplio** | Website audits |
| **Discord summarizer** | Sums up busy channels |
| **Control Panel** | Starts and watches my local dev servers |

<p align="center"><img src="assets/divider-dusk.webp" width="100%" alt=""></p>

### Websites

About 90 sites for clients, pitches and contests, from houseboat stays in Alleppey to a rodeo in the US.

<img src="assets/websites.webp" alt="Twelve of the live websites" width="100%">

#### Every one is live, click through

**On their own domains:** [alleppeyhomes.com](https://alleppeyhomes.com/) · [mdicera.com](http://www.mdicera.com/) · [theprimebyte.com](https://theprimebyte.com/)

The rest, by type (tap to open):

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

### How I build

- **AI training work (2026):** I graded coding agents against detailed rubrics (correctness, honesty, scope, code quality), wrote up why one solution beat another, and built tasks to stump the models.
- **My workflow:** Claude Code, Codex and Antigravity sit next to my editor. I decide the architecture and the look, they draft and test, and I review what they write.
- **Models in my apps:** DeepSeek through OpenRouter, Gemini for vision and speech, Deepgram for transcription, Groq, Cohere and Cloudflare as backups, and Whisper or YOLO locally when it should work offline. Keys rotate and providers switch when one goes down.
- **Scheduling:** GitHub Actions' own scheduler often skips or runs late, so cron-job.org triggers my jobs, like PennyScan's daily market captures and the Discord bot's keep-alive pings, with GitHub's schedule as the backup.

<sub>JavaScript · TypeScript · Python · Kotlin · Node · Electron · Next.js · React · Django · Flask · FFmpeg · WebGL · Cloudflare Workers · GitHub Actions</sub>
