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

### About me

I'm a French engineering student who likes building things end to end: from the raw data (PDFs, audio, images, simulations)
to a model, a measurable result and a tool people can actually use.

- **Télécom SudParis**, 2nd year, currently on exchange at **FRI, University of Ljubljana** (2026/27)
- Building **DiagBase**, an AI pipeline that turns real-estate diagnostic reports into a queryable database
- Researching **low-bit quantization** for face verification (*Image Based Biometry*, FRI)
- Also working on **room acoustics** from a single hand clap and **collective behaviour** simulation
- Looking for a **4+ week internship** in **AI / data engineering / edge AI**, in a research lab or a small team (Paris, Lille, Brussels, UK, Switzerland, Netherlands)

---

### Main projects

<table>
<tr>
<td width="50%" valign="top">

#### [DiagBase](https://github.com/Elysios05/diagbase)
<sub>public · Python · FastAPI · PostgreSQL · React · Docker</sub>

**AI extraction of French real-estate diagnostics** (energy, asbestos, lead, electricity…) from PDF, scanned and Word reports into a queryable PostgreSQL base.

- State-machine pipeline with idempotent DB workers (`FOR UPDATE SKIP LOCKED`), watchdog and retries
- Folder splitting, OCR fallback, per-type Pydantic schemas: **never invents a value** absent from the document
- Quality engine and guided human review that **learns** from each decision
- Questions in French translated to **read-only SQL** (sqlglot guard, read-only role)
- Benchmark on 200 documents: **0 wrong verdicts**, **78 %** filed with no human intervention

</td>
<td width="50%" valign="top">

#### Low-bit quantization for face verification
<sub>private · research · Python · PyTorch · MobileFaceNet · Slurm</sub>

Research track (*Image Based Biometry*, FRI): going from 6 to 4 bits, does protecting **hard verification pairs** during training keep face-verification accuracy better than standard quantization-aware training (QAT)?

- FP32, PTQ (W8A8 down to W4A4) and QAT baselines on LFW / CPLFW / XQLFW
- New **"tail" loss** targeting low-score genuine and high-score impostor pairs
- Metrics: accuracy, EER, TAR@FAR 1 %; training on **A100 GPUs** (FRIDA Slurm cluster)
- At **6 bits**, the quantized model matches the original on LFW: **99.44 %** vs 99.45 % FP32
- In progress: **4 bits**

</td>
</tr>
</table>

### Other projects

<table>
<tr>
<td width="50%" valign="top">

#### [Fish school predator dynamics](https://github.com/mathieusharp/fish-school-predator-dynamics)
<sub>public · Python · NumPy · team of 3</sub>

*Collective Behaviour* course (FRI). Is a fish school at the **order–disorder transition** still the hardest to catch when the predator gets smarter?

- Python rewrite of Klamser & Romanczuk (2021), validated against the original C++ code
- Reproduced the paper's group optimum (transition found at 0.8 vs ~0.9 in the paper)
- **Confused predator**, attack direction and surface, in **2D and 3D**

<img src="https://raw.githubusercontent.com/mathieusharp/fish-school-predator-dynamics/main/docs/run.gif" width="100%" alt="Predator attacking a school of 400 fish">

</td>
<td width="50%" valign="top">

#### Identifying a room by its reverberation
<sub>private · Java 21 (no library) · Python · PANNs</sub>

*Computer Based Sound Production* lab (FRI): can you recognise a room from **one hand clap** with very little training data?

- DSP from scratch in Java: Schroeder integration, noise-floor truncation (Lundeby), EDT / T20 / T30
- Octave-band biquad filters, **T60 per band** with a reliability flag
- k-NN on physical features vs a frozen pretrained audio model (**PANNs**), evaluated on a held-out recording day

</td>
</tr>
<tr>
<td colspan="2" valign="top">

#### [Chrismas Calendar](https://github.com/Elysios05/chrismas-calendar)
<sub>public · React · TypeScript · PixiJS · Supabase · <a href="https://elysios05.github.io/chrismas-calendar/demo/">try the demo</a></sub>

A free online advent calendar for long-distance couples: an animated isometric world, 24 doors and 18 mini-games, several played live by two players. Built as an AI-agent engineering experiment, directing a team of coding agents through issues, branches and pull requests.

</td>
</tr>
</table>

<sub>Private repositories: code available on request.</sub>

---

### Technologies used in my projects

| Project | Stack |
|---|---|
| [DiagBase](https://github.com/Elysios05/diagbase) | Python · FastAPI · SQLAlchemy · PostgreSQL · React · Docker |
| Face-verification quantization | Python · PyTorch · Slurm (GPU cluster) |
| Room identification | Java · Python · Matplotlib |
| Fish school dynamics | Python · NumPy |
| Chrismas Calendar | TypeScript · React · PixiJS · GSAP · Tone.js · Supabase · Playwright |

---

<p align="center">
  <b>Contact:</b> <a href="mailto:alexandre.peret@telecom-sudparis.eu">alexandre.peret@telecom-sudparis.eu</a> · <a href="https://www.linkedin.com/in/alexandre-peret/">LinkedIn</a>
</p>
