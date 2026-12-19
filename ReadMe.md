<div align="center">

<img src="assets/starfield.gif" width="100%" alt="Rida Tayyab — space banner"/>

<a href="https://www.linkedin.com/in/rida-tayyab-40168728b/">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=600&size=20&duration=3000&pause=900&color=00A0E9&background=00000000&center=true&vCenter=true&width=700&lines=%F0%9F%9A%80+Launching+ERIS+into+orbit...;%F0%9F%9B%B0%EF%B8%8F+Navigating+FastAPI+%2B+RAG+%2B+Agentic+LLM+workflows;%F0%9F%8C%8C+Mapping+speech+%26+NLP+signals+into+models;%E2%9C%A8+Always+exploring+a+new+part+of+the+stack" alt="Typing SVG" />
</a>

<br/><br/>

<a href="https://www.linkedin.com/in/rida-tayyab-40168728b/"><img src="https://img.shields.io/badge/LinkedIn-0d1117?style=for-the-badge&logo=linkedin&logoColor=00A0E9"/></a>
<a href="mailto:ridatayyab186@gmail.com"><img src="https://img.shields.io/badge/Gmail-0d1117?style=for-the-badge&logo=gmail&logoColor=FF5050"/></a>
<a href="https://github.com/Rida-Tayyab"><img src="https://img.shields.io/badge/GitHub-0d1117?style=for-the-badge&logo=github&logoColor=FFD400"/></a>

<img src="https://komarev.com/ghpvc/?username=rida-tayyab&style=for-the-badge&color=0d1117&label=TRANSMISSIONS+RECEIVED" />

</div>

<br/>

## 🛰️ Mission Manifest

```yaml
mission_manifest:
  callsign: Rida Tayyab
  role: Software Engineer · AI & LLM Systems · Speech & NLP
  base: NUST, Islamabad, Pakistan
  status: AI Intern @ Ascend Resolve
  currently_building: ERIS — adaptive reading assistant for children with dyslexia
  currently_exploring: parameter-efficient fine-tuning (SoRA, RRQR, Recycle LoRA)
  license: open-to-opportunities
```

<br/>

## 🪐 Flight History

**AI Intern** · Ascend Resolve — *Islamabad* · `Aug 2026 – Present`
Researching parameter-efficient fine-tuning of LLMs — SoRA, RRQR, and Recycle LoRA low-rank adaptation.

**Full Stack Developer (Internship)** · Thinksoft — *Remote, USA* · `Jul 2025 – Oct 2025`
Built high-throughput REST endpoints for model inference; cut API latency **20%** via optimized queries and async processing.

<br/>

## 🧰 Tech Constellation

<div align="center">

<img src="https://skillicons.dev/icons?i=py,ts,js,java,fastapi,nodejs,react,nextjs,tailwind,mongodb,mysql,pytorch,sklearn,azure,vercel,git,linux&theme=dark" />

<br/><br/>

![Claude API](https://img.shields.io/badge/Claude_API-0d1117?style=flat-square&logo=anthropic&logoColor=00A0E9)
![OpenAI](https://img.shields.io/badge/GPT--4o-0d1117?style=flat-square&logo=openai&logoColor=FFD400)
![LangChain](https://img.shields.io/badge/LangChain-0d1117?style=flat-square&logo=langchain&logoColor=7F5AF0)
![FAISS](https://img.shields.io/badge/FAISS-0d1117?style=flat-square&logo=meta&logoColor=00A0E9)
![Whisper](https://img.shields.io/badge/Whisper-0d1117?style=flat-square&logo=openai&logoColor=FF5050)
![XGBoost](https://img.shields.io/badge/XGBoost-0d1117?style=flat-square&logoColor=FFD400)
![Pandas](https://img.shields.io/badge/Pandas-0d1117?style=flat-square&logo=pandas&logoColor=7F5AF0)

</div>

<br/>

## 🚀 Featured Launches

### 🗣️ ERIS — Adaptive Reading Assistant for Children with Dyslexia
> Catching phonological slips a plain transcript would miss.

```
  child's recording ──▶ [Whisper: word-level transcription]
                                     │
                                     ▼
                     [Phoneme prediction + forced alignment]
                                     │
                                     ▼
                [Reliability-weighted evidence fusion]
                                     │
                                     ▼
          error report → substitutions · omissions · hesitations
```

**Highlights**
- Speech-analysis pipeline fusing word-level transcription with phoneme-level evidence
- Reliability-based fusion separates genuine pronunciation errors from ASR/alignment noise

**Stack**: `Python` `FastAPI` `Whisper` `Forced Alignment` `Phoneme Prediction`
**Code**: [GitHub →](https://github.com/Rida-Tayyab/Eris-AI-Assisted-Adaptive-Reading-Support-System-for-Children-with-Dyslexia)

<br/>

### 🤖 Agentic Meeting Intelligence Platform
> Grounding action items in what was *said* and what was *on screen*.

```
   audio ─┐                                                 ┌─▶ cross-meeting
          ├─▶ [Whisper transcription] ─┐                    │   memory (hybrid
  screen  ┘                            ├─▶ [unified         │   retrieval +
  share ──▶ [OpenCV scene-change]      │   timestamped      ├─▶ GPT-4o
            + [Azure AI Vision OCR] ───┘   timeline]        │   classification)
                                                             └─▶ FastAPI + SQLAlchemy
                                                                 → grounded Q&A, citations
```

**Highlights**
- Visual grounding layer merges de-duplicated screen-share frames with OCR + transcription into one timeline
- Hybrid retrieval (embeddings + GPT-4o classification) tracks evolving threads across meetings
- Query endpoint validates citations to prevent hallucinated evidence

**Stack**: `Python` `Whisper` `OpenCV` `Azure AI Vision` `Azure OpenAI` `FastAPI` `SQLAlchemy`
**Code**: [GitHub →](https://github.com/Rida-Tayyab/AncoraAI-Meeting-Intelligence-Agent)

<br/>

### 🛡️ Phishing Kit DNA Fingerprinter
> Fingerprinting criminal toolkits down to the family.

```
 kit behavior ──▶ [55 engineered features] ───┐
                                                ├─▶ [439-dim hybrid fingerprint] ─▶ [FAISS ANN index] ─▶ toolkit family
 kit source ────▶ [sentence-transformer embed] ┘
```

**Highlights**
- **88.0%** top-1 accuracy across 6,831 kits (2,714 families); high-confidence predictions hit **86.2%**
- Fixed an L2-normalization bug (raw vectors ~17,000 vs. text embeddings ~1.0) for a **+5pt** accuracy gain
- Surfaced 421 kit families / 1,955 exact clones via zero-distance FAISS matches
- Shipped end to end: FastAPI on Railway + React/UMAP dashboard on Vercel

**Stack**: `Python` `FastAPI` `React` `FAISS` `sentence-transformers` `UMAP`
**Code**: [GitHub →](https://github.com/Rida-Tayyab/DNA-phishing-Kit)

<br/>

### 🚔 London Crime Predictive Intelligence
> Turning 10M+ incident records into a risk map.

```
  10M+ records ─▶ [Dask preprocessing] ─▶ [group-based train/val/test split]
                                                       │
                                                       ▼
                                  [XGBoost · Random Forest]
                                                       │
                                                       ▼
                                   risk map → Streamlit (live)
```

**Highlights**
- **91%** classification accuracy (XGBoost), **R² ≈ 0.89** (Random Forest regression)
- Group-based splits prevent spatial data leakage across 10M+ records

**Stack**: `Python` `scikit-learn` `XGBoost` `Random Forest` `Dask` `Pandas` `Streamlit`

<br/>

## 🧭 Core Expertise vs. 🔭 Currently Exploring

| 🧭 Core Expertise | 🔭 Currently Exploring |
|---|---|
| FastAPI backends & REST APIs | Parameter-efficient fine-tuning (SoRA, RRQR, Recycle LoRA) |
| RAG pipelines & agentic LLM workflows | Cross-meeting memory / long-horizon agent state |
| Speech recognition & phoneme-level analysis | Reliability-calibrated evidence fusion |
| Vector search (FAISS, sentence-transformers) | Production-grade hallucination guardrails |

<br/>

## 📡 Signal Readout

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=rida-tayyab&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=00A0E9&icon_color=FFD400&text_color=c9d1d9&count_private=true" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=rida-tayyab&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=00A0E9&text_color=c9d1d9" />

<img src="https://github-readme-streak-stats.herokuapp.com/?user=rida-tayyab&theme=tokyonight&hide_border=true&background=0d1117&ring=00A0E9&fire=FF5050&currStreakLabel=00A0E9" />

</div>

<div align="center">

<img src="https://github-profile-trophy.vercel.app/?username=rida-tayyab&theme=dracula&no-frame=true&no-bg=false&row=1&column=7&margin-w=8" />

</div>

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0221,50:1b1035,100:241b4a&height=120&section=footer" width="100%"/>
