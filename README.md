<div align="center">

<!-- Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=190&section=header&text=Nandan%20Kumar%20Sharma&fontSize=42&fontColor=ffffff" width="100%" alt="Nandan Kumar Sharma Banner" />

<!-- Dynamic Typing Tagline -->
<a href="https://github.com/nandan91531">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=38BDF8&center=true&vCenter=true&width=720&lines=AI+Engineer+%7C+Python%2C+RAG+%26+Agentic+AI+%7C+Backend+Development;Merged+Open-Source+Contributor+%40+deepset-ai%2Fhaystack;LangGraph+%7C+MCP+%7C+FastAPI+%7C+LLM+Evaluations+%7C+Docker;Data+Analyst+Intern+%40+Bluestock+Fintech+%7C+250%2B+DSA+Solved" alt="Typing SVG" />
</a>

<br />

<!-- Social & Profile Links (Replace placeholder URLs with your exact links) -->
<p>
  <a href="[REPLACE_WITH_LINKEDIN_URL]">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="[REPLACE_WITH_PORTFOLIO_URL]">
    <img src="https://img.shields.io/badge/Portfolio-0F172A?style=for-the-badge&logo=vercel&logoColor=38BDF8" alt="Portfolio" />
  </a>
  <a href="https://huggingface.co/Nandan91531">
    <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=000000" alt="Hugging Face" />
  </a>
  <a href="[REPLACE_WITH_LEETCODE_URL]">
    <img src="https://img.shields.io/badge/LeetCode_250%2B_DSA-FFA116?style=for-the-badge&logo=leetcode&logoColor=000000" alt="LeetCode" />
  </a>
  <a href="mailto:[REPLACE_WITH_YOUR_EMAIL]">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

<img src="https://hits.sh/github.com/nandan91531.svg?style=for-the-badge&label=Profile%20Views" alt="Profile Views" />

</div>

---

## `whoami.py` — Engineer Profile

```python
from dataclasses import dataclass, field


@dataclass(frozen=True)
class AIEngineer:
    name: str = "Nandan Kumar Sharma"
    location: str = "Bengaluru, Karnataka, India"
    education: str = "B.E. in ECE @ Bangalore Institute of Technology (CGPA: 8.25/10)"
    experience: str = "Data Analyst Intern @ Bluestock Fintech (Nov 2026 – Jan 2027)"
    core_focus: tuple[str, ...] = (
        "Agentic AI & Multi-Agent Orchestration (LangGraph, MCP, HITL)",
        "Grounded RAG Pipelines, Vector Search & LLM Evaluation",
        "Scalable Async Python Backends (FastAPI, Pydantic, PostgreSQL, Docker)",
    )
    open_source: dict[str, str] = field(
        default_factory=lambda: {
            "repo": "deepset-ai/haystack",
            "merged_pr": "#13755",
            "impact": "Fixed InMemoryDocumentStore metadata mutation via dataclasses.replace() + regression tests (421 passed, 8 skipped)",
        }
    )
    beyond_code: tuple[str, ...] = (
        "Engineering Team Lead (ECG Project)",
        "Technical Peer Mentor (Python, DSA, ML)",
        "Chess Player & School-Level Cricket/Racing Winner",
    )

    def mission(self) -> str:
        return (
            "Build observable, evaluated, and fault-tolerant AI systems—"
            "with guardrails, human-in-the-loop control, and clean backend architecture."
        )


nandan = AIEngineer()
```

---

## Featured Engineering & Open Source Impact

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/deepset-ai/haystack/issues/13754">Haystack Open Source — Merged PR #13755</a></h3>
      <p><b><code>deepset-ai/haystack</code> · <code>Python</code> · <code>Pytest</code> · <code>dataclasses</code></b></p>
      <ul>
        <li>Fixed unintended metadata mutation in <code>InMemoryDocumentStore.update_by_filter()</code> using <code>dataclasses.replace()</code>, preventing updates from leaking into original Document objects and shared document stores.</li>
        <li>Added regression tests verifying document isolation and metadata consistency; validated with <b>421 tests passed</b>, 8 skipped, and formatting checks.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3><a href="[REPLACE_WITH_TRIPMATE_REPO_URL]">TripMate AI — MCP Multi-Agent Travel Planner</a></h3>
      <p><b><code>LangGraph</code> · <code>MCP</code> · <code>Groq</code> · <code>FastAPI</code> · <code>PostgreSQL</code> · <code>Docker</code></b></p>
      <ul>
        <li>Built a supervisor-driven multi-agent system using LangGraph and MCP to orchestrate flight, hotel, weather, and budget tools.</li>
        <li>Implemented dynamic agent routing, input guardrails, <b>Human-in-the-Loop (HITL)</b> approval via LangGraph interrupts, and <b>PostgreSQL checkpointing</b> for resumable workflows.</li>
        <li>Evaluated responses using <b>LLM-as-a-Judge</b> (correctness, relevance, coherence), task completion rate, and workflow latency.</li>
      </ul>
      <p><a href="[REPLACE_WITH_TRIPMATE_LIVE_URL]">Live Demo</a> · <a href="[REPLACE_WITH_TRIPMATE_REPO_URL]">Source Code</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="[REPLACE_WITH_LECTURA_REPO_URL]">Lectura AI — YouTube & Lecture Study Assistant</a></h3>
      <p><b><code>Python</code> · <code>FastAPI</code> · <code>Whisper</code> · <code>ChromaDB</code> · <code>Mistral AI</code> · <code>Docker</code></b></p>
      <ul>
        <li>Built an end-to-end audio-to-RAG pipeline using <code>Whisper</code>, <code>FFmpeg</code>, and <code>yt-dlp</code> to generate timestamped lecture transcripts indexed with Hugging Face embeddings and ChromaDB.</li>
        <li>Developed grounded Q&A using Mistral with semantic retrieval, linking answers to lecture timestamps for source traceability.</li>
        <li>Evaluated RAG quality using <b>Contextual Precision, Contextual Recall, Faithfulness, and Answer Relevancy</b> across lectures of varying lengths.</li>
      </ul>
      <p><a href="https://huggingface.co/spaces/Nandan91531/lectura-ai">Hugging Face Space</a> · <a href="[REPLACE_WITH_LECTURA_LIVE_URL]">Live Demo</a> · <a href="[REPLACE_WITH_LECTURA_REPO_URL]">Source Code</a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="[REPLACE_WITH_REGRESSION_GUARD_REPO_URL]">Regression Guard — AI Regression Testing Agent</a></h3>
      <p><b><code>Python</code> · <code>Ollama</code> · <code>Llama 3.2</code> · <code>Git</code> · <code>Pytest</code></b></p>
      <ul>
        <li>Developed an LLM-powered test generation pipeline analyzing Git source-code diffs to generate boundary and regression test cases with Ollama and Llama 3.2.</li>
        <li>Enforced a <b>FAIL-to-PASS invariant</b> across isolated dual workspaces (buggy vs. fixed commits) to validate generated tests against real code changes.</li>
        <li>Built a self-healing refinement loop using Pytest traceback feedback (up to 3 retries), evaluated on real-world commits from the <code>Humanize</code> library.</li>
      </ul>
      <p><a href="[REPLACE_WITH_REGRESSION_GUARD_REPO_URL]">Source Code</a></p>
    </td>
  </tr>
</table>

---

## Technical Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,fastapi,flask,postgres,mysql,docker,linux,git,github,vscode&theme=dark" alt="Core Tech Stack" />

<br /><br />

| Domain | Technologies & Engineering Practices |
| :--- | :--- |
| **Agentic AI & LLMs** | `LangGraph` · `MCP` · `LangChain` · `Human-in-the-Loop (HITL)` · `Guardrails` · `Prompt Engineering` · `Groq` · `OpenAI` · `Gemini` · `Hugging Face` · `Ollama` |
| **RAG & Evaluation** | `ChromaDB` · `Text Embeddings` · `Vector Search` · `OpenAI Whisper` · `Mistral AI` · `RAG Evals (Contextual Precision/Recall, Faithfulness, Relevancy)` · `LLM-as-a-Judge` |
| **Backend & Data** | `FastAPI` · `Flask` · `REST APIs` · `Async Python` · `Pydantic` · `I/O Validation` · `PostgreSQL` · `MySQL` · `SQLite` · `Pandas` · `NumPy` · `Scikit-learn` |
| **CS Core & DevOps** | `DSA (250+ Solved)` · `OOP` · `DBMS` · `Operating Systems` · `SQL (LeetCode SQL 50)` · `Pytest` · `Docker` · `Cloud Deployment` · `Git` · `Linux` |

</div>

---

## Experience, Credentials & Leadership

| Area | Highlights |
| :--- | :--- |
| **Experience** | **Data Analyst Intern @ Bluestock Fintech** *(Bengaluru · Nov 2026 – Jan 2027 · Offer Letter)* — Financial and stock market dataset analysis, data cleaning/preprocessing, EDA with Python & Pandas, SQL querying, data visualization, and analytical reporting. |
| **Education** | **B.E. in Electronics & Communication Engineering** — Bangalore Institute of Technology *(2023 – Present · CGPA: 8.25/10)*. |
| **Certifications** | **IBM** (Develop Generative AI Applications, RAG & Agentic AI, Docker Essentials) · **Google** (Google AI Fundamentals, AI for Data Analysis) · **Oracle** (Agentic AI Certified Foundations Associate) · **Tata Group** (GenAI Powered Data Analytics Job Simulation) · **CodeWithHarry** (Ultimate Job Ready Data Science Course). |
| **Leadership & Extras** | **Engineering Team Lead** (ECG project architecture and end-to-end development) · **Technical Peer Mentor** (Python, DSA, Machine Learning) · **Chess Player** & school-level cricket/racing winner. |

---

## GitHub Activity & Contribution Metrics

<div align="center">

  <a href="https://github.com/nandan91531">
    <img height="175" src="https://github-stats-extended.vercel.app/api?username=nandan91531&show_icons=true&theme=transparent&hide_border=true&include_all_commits=true" alt="Nandan's GitHub Stats" />
  </a>
  <a href="https://github.com/nandan91531">
    <img height="175" src="https://github-stats-extended.vercel.app/api/top-langs/?username=nandan91531&layout=compact&theme=transparent&hide_border=true" alt="Nandan's Top Languages" />
  </a>

  <br />

  <a href="https://github.com/nandan91531">
    <img src="https://streak-stats.demolab.com?user=nandan91531&theme=dark" alt="Nandan's GitHub Streak" />
  </a>

</div>

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=110&section=footer" width="100%" alt="Footer Banner" />
</div>
