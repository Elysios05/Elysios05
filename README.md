<h1 align="center">Alexandre Peret</h1>

<p align="center">
  <b>Engineering student · AI, data engineering & signal processing</b><br>
  2nd year at <a href="https://www.telecom-sudparis.eu/">Télécom SudParis</a> (Institut Polytechnique de Paris) ·
  Exchange semester at the <a href="https://fri.uni-lj.si/en">University of Ljubljana (FRI)</a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/alexandre-peret/"><img src="https://img.shields.io/badge/LinkedIn-alexandre--peret-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:alexandre.peret@telecom-sudparis.eu"><img src="https://img.shields.io/badge/Email-alexandre.peret%40telecom--sudparis.eu-0A66C2?style=flat&logo=maildotru&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Based%20in-Paris%20%C2%B7%20Ljubljana-444?style=flat&logo=googlemaps&logoColor=white" alt="Location">
  <img src="https://img.shields.io/badge/Open%20to-internship%20(summer%202027)-2EA043?style=flat" alt="Open to internship">
</p>

---

### 👋 About me

I'm a French engineering student who likes building things end to end: from the raw data (PDFs, audio, images, simulations)
to a model, a measurable result and a tool people can actually use.

- 🎓 **Télécom SudParis**, 2nd year — currently on exchange at **FRI, University of Ljubljana** (2026/27)
- 🔬 Working on **model quantization** for face verification, **room acoustics** from a single hand clap, and **collective behaviour** simulation
- 🎄 Shipped **Chrismas Calendar**, a free online advent-calendar game for long-distance couples, built by directing a team of AI coding agents
- 🛠️ Building **DiagBase**, an AI pipeline that turns real-estate diagnostic reports into a queryable database
- 🎯 Looking for a **4+ week internship** in **AI / data engineering / edge AI** — research lab or small team (Paris, Lille, Brussels, UK, Switzerland, Netherlands)

---

### ⭐ Flagship project

<table>
<tr>
<td width="62%" valign="top">

#### 🎄 [Chrismas Calendar](https://github.com/Elysios05/chrismas-calendar)
<sub>🌐 public · React 19 · TypeScript · PixiJS 8 · GSAP · Tone.js · Supabase</sub>

**The advent calendar for long-distance couples, played like a mobile game.** Free, no ads, nothing to install: you create a calendar, send one link, and open a door every day together, each on your own side.

- A continuous **isometric world** (mountains, Saint Nicholas village, frozen lake, Christmas market, ice cave, North Pole) with weather and day/night
- **24 doors, 18 mini-games**, several played **live by two players at once** (quiz, sledding, pictionary, snowball fight, synchronised Christmas movie…)
- Personal doors each partner prepares for the other (notes and photos), Pingou the penguin as a guide
- Built as an **AI-agent engineering experiment**: I act as project lead and direct a team of AI agents (world, UI, games, backend, audio, QA) through issues, branches and pull requests

<p>
  <a href="https://elysios05.github.io/chrismas-calendar/demo/"><img src="https://img.shields.io/badge/%E2%96%B6%20Try%20the%20demo-no%20account%20needed-C0392B?style=for-the-badge" alt="Try the demo"></a>
</p>

</td>
<td width="38%" valign="top" align="center">
<img src="https://raw.githubusercontent.com/Elysios05/chrismas-calendar/main/docs/marketing/captures/demo.gif" width="100%" alt="Chrismas Calendar demo: the living world from the village to the North Pole">
</td>
</tr>
</table>

### 🚀 Other projects

<table>
<tr>
<td width="50%" valign="top">

#### 🏠 DiagBase
<sub>🔒 private · Python · FastAPI · PostgreSQL · React · Docker</sub>

AI extraction of **French real-estate diagnostics** (energy, asbestos, lead, electricity…) from PDF, scanned and Word reports into a queryable base.

- State-machine pipeline with idempotent DB workers (`FOR UPDATE SKIP LOCKED`), watchdog and retries
- Per-type Pydantic schemas, OCR fallback, **never invents a value** absent from the document
- Quality engine + guided human review that **learns** from each decision
- Questions in French → **read-only SQL** (sqlglot guard, read-only role)

</td>
<td width="50%" valign="top">

#### 🧠 Evaluation-oriented quantization
<sub>🔒 private · PyTorch · MobileFaceNet · SLURM GPU cluster</sub>

Research track (*Image Based Biometry*, FRI): does protecting **hard verification pairs** during QAT keep face-verification accuracy better than standard QAT?

- FP32, PTQ (W8A8 → W4A4) and QAT baselines on LFW / CPLFW / XQLFW
- New **"tail" loss** on low-score genuine / high-score impostor pairs
- Metrics: accuracy, EER, TAR@FAR 1 %; full runs on the FRIDA GPU cluster
- W8A8 PTQ keeps LFW at **99.43 %** vs 99.45 % FP32

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🐟 [Fish school predator dynamics](https://github.com/mathieusharp/fish-school-predator-dynamics)
<sub>🌐 public · Python · NumPy · team project</sub>

*Collective Behaviour* course (FRI). Is a fish school at the **order–disorder transition** still the hardest to catch when the predator gets smarter?

- Python rewrite of Klamser & Romanczuk (2021), validated against the original C++ code
- Reproduced the paper's group optimum (transition found at 0.8 vs ~0.9 in the paper)
- **Confused predator**, attack direction and surface, in **2D and 3D**

<img src="https://raw.githubusercontent.com/mathieusharp/fish-school-predator-dynamics/main/docs/run.gif" width="100%" alt="Predator attacking a school of 400 fish">

</td>
<td width="50%" valign="top">

#### 👏 Identifying a room by its reverberation
<sub>🔒 private · Java 21 (no library) · Python · PANNs</sub>

*Computer Based Sound Production* lab (FRI): can you recognise a room from **one hand clap** with very little training data?

- DSP from scratch in Java: Schroeder integration, noise-floor truncation (Lundeby), EDT / T20 / T30
- Octave-band biquad filters, **T60 per band** + reliability flag
- k-NN on physical features vs a frozen pretrained audio model (**PANNs**), evaluated on a held-out recording day

</td>
</tr>
</table>

<sub>🔒 Private repositories: code available on request.</sub>

---

### 🧰 Technologies used in my projects

| Project | Stack |
|---|---|
| Chrismas Calendar | TypeScript · React · PixiJS · GSAP · Tone.js · Supabase · Playwright |
| DiagBase | Python · FastAPI · SQLAlchemy · PostgreSQL · React · Docker |
| Face-verification quantization | Python · PyTorch · SLURM (GPU cluster) |
| Room identification | Java · Python · Matplotlib |
| Fish school dynamics | Python · NumPy |

---

<p align="center">
  📫 <b>Let's talk:</b> <a href="mailto:alexandre.peret@telecom-sudparis.eu">alexandre.peret@telecom-sudparis.eu</a> · <a href="https://www.linkedin.com/in/alexandre-peret/">LinkedIn</a>
</p>
