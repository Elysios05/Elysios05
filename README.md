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
- 🛠️ Building **DiagBase**, an AI pipeline that turns real-estate diagnostic reports into a queryable database
- 🎯 Looking for a **4+ week internship** in **AI / data engineering / edge AI** — research lab or small team (Paris, Lille, Brussels, UK, Switzerland, Netherlands)

---

### 🚀 Featured projects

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

### 🧰 Tech stack

**Languages**<br>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white" alt="Java">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/SQL-4169E1?style=flat&logo=postgresql&logoColor=white" alt="SQL">
<img src="https://img.shields.io/badge/Rust-learning-000000?style=flat&logo=rust&logoColor=white" alt="Rust (learning)">

**AI & data**<br>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white" alt="PyTorch">
<img src="https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white" alt="NumPy">
<img src="https://img.shields.io/badge/Pydantic-E92063?style=flat&logo=pydantic&logoColor=white" alt="Pydantic">
<img src="https://img.shields.io/badge/LLM%20extraction-litellm-6E56CF?style=flat" alt="LLM extraction">
<img src="https://img.shields.io/badge/Tesseract-OCR-5A5A5A?style=flat" alt="Tesseract OCR">
<img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat" alt="Matplotlib">

**Backend, web & infra**<br>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white" alt="FastAPI">
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" alt="PostgreSQL">
<img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy">
<img src="https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB" alt="React">
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" alt="Docker">
<img src="https://img.shields.io/badge/SLURM-GPU%20cluster-0B3D91?style=flat" alt="SLURM">
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black" alt="Linux">
<img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white" alt="Git">

---

### 📊 GitHub activity

<p align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=Elysios05&show_icons=true&count_private=true&hide_border=true&hide_title=true" alt="GitHub stats">
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Elysios05&layout=compact&hide_border=true" alt="Top languages">
</p>

---

<p align="center">
  📫 <b>Let's talk:</b> <a href="mailto:alexandre.peret@telecom-sudparis.eu">alexandre.peret@telecom-sudparis.eu</a> · <a href="https://www.linkedin.com/in/alexandre-peret/">LinkedIn</a>
</p>
