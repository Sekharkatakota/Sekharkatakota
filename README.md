<!-- ============ HEADER BANNER ============ -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=220&section=header&text=Soma%20Sekhar&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=AI%20Engineer%20%7C%20Generative%20AI%20%7C%20RAG%20%26%20Agentic%20Systems&descSize=18&descAlignY=60" alt="Banner" />

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1100&color=00C2FF&center=true&vCenter=true&width=760&lines=Building+LLM+apps+with+RAG+%26+LangGraph;Agentic+RAG+%7C+Self-Correcting+Retrieval;AI+apps+that+work+end+to+end;Open+to+AI+Engineer+roles+%F0%9F%9A%80" alt="Typing SVG" />
</a>

<br/>

![Profile Views](https://komarev.com/ghpvc/?username=Sekharkatakota&label=Profile%20views&color=0e75b6&style=flat)
![Status](https://img.shields.io/badge/Status-Open%20to%20Work-2ea44f?style=flat)
![Location](https://img.shields.io/badge/Hyderabad-Open%20to%20Relocation-blue?style=flat)

<a href="https://www.linkedin.com/in/sekhar-katakota-b703992a5"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:sekharkatakota2@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
<a href="https://github.com/Sekharkatakota"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" /></a>

</div>

---

## 👋 Hi, I'm Soma Sekhar

**AI Engineer** focused on **Generative AI, LLM applications, RAG and Agentic AI**. I build AI apps that actually *work end to end*: ingestion, retrieval, reasoning, citations, auth and a UI on top.

- 🧠 Built an **Enterprise Multimodal RAG Assistant** (FastAPI + React + ChromaDB + Gemini)
- 🤖 Built an **Agentic RAG Assistant** with a **9-node LangGraph** workflow, query routing and **Corrective RAG (CRAG)**
- 🔬 Built a **plant leaf disease detection** system with deep learning (PlantVillage + MobileNetV2)
- 🎓 B.Tech in Computer Science & Engineering (**GPA 7.5 / 10**) + 6-month AI/ML & Data Science training at **VCube Software Solutions**
- 📜 Certified: **NVIDIA** (AI for All: From Basics to GenAI Practice), **Datavalley** (Python Full Stack Development)
- 🌱 Currently exploring: **MCP servers, LoRA / QLoRA fine-tuning, multimodal RAG**
- 💬 Ask me about: **RAG, LangGraph, AI agents, FastAPI, NLP, Deep Learning**
- 🗣️ Languages: English, Hindi, Telugu

---

## 🚀 Featured Projects

| Project | What it does | Stack |
|---|---|---|
| 🌿 **[Plant Disease Detection](https://github.com/Sekharkatakota/plant-disease-ai)** | Detects plant leaf diseases from a photo using a MobileNetV2 baseline trained on PlantVillage. *(Add YOLO / ViT / FastAPI / Streamlit / multilingual if those are done.)* | `TensorFlow` `Keras` `OpenCV` `Streamlit` |
| 📄 **[Resume-to-Job Matching](https://github.com/Sekharkatakota/Resume_Matcher)** | NLP system that extracts skills from resumes (NER), embeds them and ranks the best-matching jobs. | `Python` `NLP` `Embeddings` `FastAPI` `Streamlit` |
| 💬 **[Hybrid RAG Chatbot](https://github.com/Sekharkatakota/Hybrid-RAG-Chatbot)** | Chatbot that uses RAG when documents are uploaded and answers directly with the LLM when they are not. | `LangChain` `LangGraph` `ChromaDB` `Gemini` `FastAPI` `Streamlit` |

### 🧭 How the Agentic RAG flow works (simplified)

> Edit this diagram so it matches your real 9 nodes before publishing.

```mermaid
flowchart LR
    Q([User Query]) --> R{Router}
    R -->|Document question| RET["Retrieve chunks"]
    R -->|Direct answer| D["Answer directly"]
    RET --> G{Grader}
    G -->|Relevant| A["Generate answer"]
    G -->|Insufficient| F["Corrective fallback"]
    F --> A
    D --> A
    A --> C["Answer with source citations"]
```

---

## 🧠 AI & Generative AI

![Generative AI](https://img.shields.io/badge/GENERATIVE%20AI-5B2EE5?style=for-the-badge)
![LLMs](https://img.shields.io/badge/LLMS-000000?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-FF6F00?style=for-the-badge)
![Agentic RAG](https://img.shields.io/badge/AGENTIC%20RAG-7C4DFF?style=for-the-badge)
![CRAG](https://img.shields.io/badge/CORRECTIVE%20RAG-E91E63?style=for-the-badge)
![LangChain](https://img.shields.io/badge/LANGCHAIN-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LANGGRAPH-0B6E4F?style=for-the-badge)
![Prompt Engineering](https://img.shields.io/badge/PROMPT%20ENGINEERING-1565C0?style=for-the-badge)
![Embeddings](https://img.shields.io/badge/EMBEDDINGS-6A5ACD?style=for-the-badge)
![ChromaDB](https://img.shields.io/badge/CHROMADB-FF5A5F?style=for-the-badge)
![Gemini](https://img.shields.io/badge/GEMINI-4285F4?style=for-the-badge)
![MCP](https://img.shields.io/badge/MCP%20SERVERS-00897B?style=for-the-badge)
![LoRA](https://img.shields.io/badge/LORA%20%2F%20QLORA-8E24AA?style=for-the-badge)

## 🛠️ Tech Stack

**💻 Languages & Data**

![Python](https://img.shields.io/badge/PYTHON-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/PANDAS-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NUMPY-013243?style=for-the-badge&logo=numpy&logoColor=white)

**🤖 ML / Deep Learning / NLP**

![TensorFlow](https://img.shields.io/badge/TENSORFLOW-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/KERAS-D00000?style=for-the-badge&logo=keras&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/SCIKIT--LEARN-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OPENCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)

**⚙️ Backend, Frontend & Deployment**

![FastAPI](https://img.shields.io/badge/FASTAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/REACT-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Streamlit](https://img.shields.io/badge/STREAMLIT-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Git](https://img.shields.io/badge/GIT-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GITHUB-181717?style=for-the-badge&logo=github&logoColor=white)

---

## 🗺️ AI Engineering Focus

```text
AI Engineering
 │
 ├── LLM Applications
 │     ├── Prompt Engineering
 │     └── Tool / Function Calling
 │
 ├── RAG Systems
 │     ├── Document Ingestion
 │     ├── Embeddings
 │     ├── Vector Search (ChromaDB)
 │     ├── Corrective RAG (CRAG)
 │     └── Source Citations
 │
 ├── Agentic AI
 │     ├── LangGraph Workflows
 │     └── LLM Routing
 │
 ├── Deep Learning & Computer Vision
 │     └── Plant Disease Detection (MobileNetV2)
 │
 └── Production AI
       ├── FastAPI + React / Streamlit
       └── Git
```

---

## 💼 Experience & Training

| Role | Company | Period |
|---|---|---|
| 🤖 **AI/ML & Data Science Trainee** | VCube Software Solutions | YOUR-START – YOUR-END |
| 🐍 **Full Stack Development (Python) Intern** | Datavalley India Pvt. Ltd., Vijayawada | May 2025 – Jul 2025 |
| 🏭 **Full Stack Development (J2EE & Web 2.0) Intern** | Rashtriya Ispat Nigam Limited (RINL), Visakhapatnam Steel Plant | May 2025 – Jun 2025 |

**At VCube:** *(1 to 2 lines on what you built: ML models, NLP, LLM apps with RAG, LangChain, LangGraph, FastAPI, Streamlit.)*

## 🎓 Education & Certifications

| | |
|---|---|
| 🎓 **B.Tech in Computer Science & Engineering** | Krishna University College of Engineering and Technology · Sep 2022 – May 2026 · **GPA 7.5 / 10** |
| 🏅 **AI for All: From Basics to GenAI Practice** | NVIDIA · Dec 2026 |
| 🏅 **Python: Full Stack Development** | Datavalley |

---

## 🌐 Live Portfolio

<div align="center">

**Portfolio / live demo:** [YOUR-USERNAME.github.io](https://YOUR-USERNAME.github.io)

</div>

<!-- Delete this section if you don't have a portfolio or demo site yet. -->

---

## 📊 GitHub Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=Sekharkatakota&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Sekharkatakota&layout=compact&theme=tokyonight&hide_border=true" />

<img src="https://streak-stats.demolab.com?user=Sekharkatakota&theme=tokyonight&hide_border=true" />

</div>

---

## 🚀 Current Focus

<div align="center">

**Building production-ready AI applications with LLMs, RAG, LangGraph and FastAPI.**

*Open to AI Engineer roles (Generative AI / LLM applications) · Hyderabad, open to relocation*

📫 **Let's connect:** [sekharkatakota2@gmail.com](mailto:sekharkatakota2@gmail.com) · [LinkedIn](https://www.linkedin.com/in/sekhar-katakota-b703992a5)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" />

</div>
