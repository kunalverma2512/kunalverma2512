<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
    <img src="./assets/banner-dark.svg" alt="Kunal Verma — AI Systems, Machine Learning and Full-Stack Engineer" width="100%" />
  </picture>
</div>

<p align="center">
  <a href="mailto:kunalvermah8@gmail.com"><img src="https://img.shields.io/badge/kunalvermah8%40gmail.com-161b22?style=flat-square&logo=gmail&logoColor=white" alt="Email kunalvermah8@gmail.com" /></a>
  <a href="https://www.linkedin.com/in/kunal-verma-596a76287/"><img src="https://img.shields.io/badge/LinkedIn-161b22?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI+PHBhdGggZD0iTTE5IDNINWEyIDIgMCAwIDAtMiAydjE0YTIgMiAwIDAgMCAyIDJoMTRhMiAyIDAgMCAwIDItMlY1YTIgMiAwIDAgMC0yLTJ6TTguMyAxOC41SDUuNVY5LjhIMi4zdi4wMWgzLjJ2OC43ek02LjkgOC42YTEuNiAxLjYgMCAxIDEgMC0zLjIgMS42IDEuNiAwIDAgMSAwIDMuMnptMTEuNiA5LjloLTIuOHYtNC42YzAtMS4xLS40LTEuOS0xLjUtMS45LS44IDAtMS4zLjUtMS41IDEuMS0uMS4yLS4xLjUtLjEuOHY0LjZIOS44VjlhMSAxIDAgMCAxIDAgMGgyLjd2MS4yYy40LS42IDEuMS0xLjUgMi42LTEuNSAxLjkgMCAzLjQgMS4yIDMuNCAzLjl2NS45eiIvPjwvc3ZnPg==" alt="LinkedIn" /></a>
  <a href="https://kunal-verma.vercel.app"><img src="https://img.shields.io/badge/Portfolio-161b22?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://github.com/kunalverma2512"><img src="https://img.shields.io/badge/GitHub-161b22?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>
</p>

<br/>

Hi, I'm **Kunal Verma** — a fourth-year student pursuing an **Integrated M.Tech in Mathematics and Computing** at **IIT (ISM) Dhanbad** (`2023 – 2028`).

My work spans **Machine Learning, Deep Learning, Agentic AI Systems, and Full-Stack Engineering**. Studying Mathematics and Computing shaped how I think about software: whether I am designing bounded tool-calling agents with deterministic verification, tuning clinical and computer vision models, or building hybrid vector and full-text retrieval services, I enjoy understanding the math beneath a system and carrying it all the way into reliable production code.

> [!NOTE]
> **Looking to connect?** I'm open to **AI / ML Engineering**, **Agentic AI & Systems**, and **Backend / Full-Stack Software Engineering** roles, internships, and thoughtful collaborations. Reach me directly at [kunalvermah8@gmail.com](mailto:kunalvermah8@gmail.com) or [LinkedIn](https://www.linkedin.com/in/kunal-verma-596a76287/).

---

## What I Build

<table width="100%">
  <tr>
    <td width="33.3%" valign="top">
      <h4>Agentic &amp; LLM Systems</h4>
      <p>Bounded multi-step tool-calling loops, deterministic state machines (<code>LangGraph</code>), adversarial critic &amp; verbatim citation verification, hybrid search (vector + BM25/<code>FTS5</code>), and cost/reproducibility guardrails.</p>
    </td>
    <td width="33.3%" valign="top">
      <h4>Machine Learning &amp; Vision</h4>
      <p>End-to-end tabular ML and deep learning pipelines — zero-leakage trajectory splits, class-imbalance handling, probability and threshold calibration, <code>Grad-CAM</code> attribution audits, and out-of-distribution safety checks.</p>
    </td>
    <td width="33.3%" valign="top">
      <h4>Backend &amp; Full-Stack</h4>
      <p>Low-latency <code>FastAPI</code> and <code>Express</code> services, concurrent DB/vector querying, SSE streaming, multi-layer rate limiting, responsive <code>React</code> interfaces, containerization, and multi-stage CI/CD pipelines.</p>
    </td>
  </tr>
</table>

---

## Experience & Highlights

<table width="100%">
  <tr>
    <td width="52%" valign="top">
      <h3>Open Source · GSSoC'26 (CodeLens)</h3>
      <p><b>Project Admin &amp; Technical Mentor</b> · <i>May 2026 – Aug 2026 · Remote</i><br/>
      <a href="https://github.com/kunalverma2512/CodeLens">Repository</a> &middot; <a href="https://codelensx.vercel.app">Live App</a></p>
      <p>Led development and contributor mentorship for <b>CodeLens</b>, a developer analytics platform unifying coding profiles into live AI-guided feedback. Mentored <b>25 active contributors</b> and reviewed and merged <b>71 pull requests</b> while keeping production standards tight.</p>
      <details>
        <summary>Architecture &amp; security highlights</summary>
        <ul>
          <li>Parsed <b>3 APIs</b> (Codeforces, GitHub REST, GitHub GraphQL) into <b>30+ compiled metrics</b>, injected into the Gemini API to stream grounded coaching over <b>SSE</b>.</li>
          <li>Hardened <b>8 Express endpoints</b> against credential stuffing and brute-force traffic with <b>6 rate-limiting layers</b> (20 AI calls/hr, 1 sync job/15 min, keyed by user ID and IP).</li>
          <li>Prevented identity spoofing via a randomized hex proof-of-ownership challenge on public Codeforces profiles prior to sync.</li>
          <li>Architected a <b>7-stage Agile CI pipeline</b> requiring Playwright tests, CodeQL security scans, and Lighthouse audits to pass before merging.</li>
        </ul>
      </details>
    </td>
    <td width="48%" valign="top">
      <h3>Recognition &amp; Problem Solving</h3>
      <ul>
        <li><b>Smart India Hackathon 2025 — Winner</b><br/>1st place for our problem statement in a 36-hour grand finale sprint from an initial pool of <b>68,000+ students</b> nationwide.</li>
        <li><b>Hackfest 2025 — 3rd Place</b><br/>Placed 3rd out of <b>80+ teams</b> at IIT (ISM) Dhanbad's flagship hackathon.</li>
        <li><b>Smart India Hackathon 2024</b><br/>Advanced to the <b>Top 5 out of 30+ teams</b> in the institute-level selection round.</li>
        <li><b>Algorithms &amp; Competitive Programming</b><br/>Ranked in the <b>Top 15% globally on LeetCode</b> (<code>1670</code> rating) with <b>620+ challenges solved</b> across Codeforces, CodeChef, LeetCode, and GeeksforGeeks.</li>
      </ul>
    </td>
  </tr>
</table>

---

## Tech Stack & Foundations

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/tech-stack-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/tech-stack-light.svg" />
    <img src="./assets/tech-stack-dark.svg" alt="Technical stack across AI, ML and Agentic Systems, Languages and Backend, and Frontend, Databases and DevOps" width="100%" />
  </picture>
</div>

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <b>Core AI &amp; ML Areas</b><br/>
      <code>Machine Learning</code> &middot; <code>Deep Learning</code> &middot; <code>LLMs</code> &middot; <code>Agentic Workflows &amp; Tool Calling</code> &middot; <code>RAG Pipelines</code> &middot; <code>Hybrid Search (Vector + BM25/FTS5)</code> &middot; <code>Computer Vision</code> &middot; <code>Explainable AI (Grad-CAM)</code> &middot; <code>Evaluation &amp; Calibration</code>
    </td>
    <td width="50%" valign="top">
      <b>AI / ML Frameworks &amp; Libraries</b><br/>
      <code>PyTorch</code> &middot; <code>Torchvision</code> &middot; <code>Scikit-Learn</code> &middot; <code>XGBoost</code> &middot; <code>HuggingFace</code> &middot; <code>LangGraph</code> &middot; <code>SentenceTransformers</code> &middot; <code>Gemini API</code> &middot; <code>Qdrant</code> &middot; <code>ADASYN</code> &middot; <code>RFE</code> &middot; <code>Pandas</code> &middot; <code>Streamlit</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>Languages, Backend &amp; Databases</b><br/>
      <code>Python</code> &middot; <code>C++</code> &middot; <code>JavaScript</code> &middot; <code>SQL</code> &middot; <code>FastAPI</code> &middot; <code>Node.js</code> &middot; <code>Express.js</code> &middot; <code>REST APIs</code> &middot; <code>SSE Streaming</code> &middot; <code>Pydantic</code> &middot; <code>JWT</code> &middot; <code>Alembic</code> &middot; <code>PostgreSQL (Neon)</code> &middot; <code>MongoDB</code> &middot; <code>MySQL</code> &middot; <code>SQLite (FTS5)</code>
    </td>
    <td width="50%" valign="top">
      <b>Frontend, DevOps &amp; Coursework</b><br/>
      <code>React.js</code> &middot; <code>TailwindCSS</code> &middot; <code>Vite</code> &middot; <code>Framer Motion</code> &middot; <code>HTML5</code> &middot; <code>CSS3</code> &middot; <code>Docker</code> &middot; <code>Git</code> &middot; <code>GitHub Actions (CI/CD)</code> &middot; <code>Pytest</code> &middot; <code>Postman</code> &middot; <code>Vercel</code> &middot; <code>Render</code><br/>
      <i>Coursework:</i> Data Structures &amp; Algorithms, Object-Oriented Programming, Operating Systems, DBMS, Linear Algebra
    </td>
  </tr>
</table>

---

## Featured Engineering Work

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>ArXivDigest</h3>
      <p><a href="https://github.com/kunalverma2512/ArXivDigest">GitHub</a> &middot; <a href="https://arxivdigest-seven.vercel.app">Live App</a></p>
      <p><b>65% faster search (1.8s → 630ms) &middot; 280+ papers indexed daily</b></p>
      <p>An automated research reader and hybrid semantic search engine built to make daily ML paper discovery quick and lightweight without heavy backend compute.</p>
      <p><code>React.js</code> <code>FastAPI</code> <code>MongoDB</code> <code>Qdrant</code> <code>GitHub Actions</code> <code>HuggingFace</code></p>
      <details>
        <summary>Engineering breakdown</summary>
        <ul>
          <li>Cut search latency from <code>1.8s</code> to <code>630ms</code> by running Qdrant and MongoDB queries concurrently, removing a redundant API redirect, and enriching Qdrant payloads to eliminate sequential lookups.</li>
          <li>Built a serverless GitHub Actions pipeline crawling <b>280+ arXiv papers daily</b> and running a <b>1.2GB DistilBART</b> model inside CI/CD for summaries with zero backend overhead.</li>
          <li>Fused MongoDB keyword matching with Cohere 1024-D embeddings in Qdrant and added an in-memory LRU cache to skip a <code>~227ms</code> API call on repeated queries.</li>
        </ul>
      </details>
    </td>
    <td width="50%" valign="top">
      <h3>FinanceAgent</h3>
      <p><a href="https://github.com/kunalverma2512/Finance-agent">GitHub</a></p>
      <p><b>100% SQL tool routing accuracy &middot; Zero-token local categorization</b></p>
      <p>A grounded personal finance assistant combining local semantic transaction labeling, deterministic agentic SQL routing, and statistical anomaly detection.</p>
      <p><code>FastAPI</code> <code>LangGraph</code> <code>Python</code> <code>SentenceTransformers</code> <code>PostgreSQL (Neon)</code> <code>Gemini API</code></p>
      <details>
        <summary>Engineering breakdown</summary>
        <ul>
          <li>Built an in-memory classifier using <code>SentenceTransformers</code> (<code>all-MiniLM-L6-v2</code>), computing 384-D cosine similarity against category centroids to label noisy transactions with zero API token costs.</li>
          <li>Enforced deterministic execution with a <b>LangGraph</b> state machine routing queries to SQL tools synthesized via Gemini 2.5 Flash Lite, achieving <b>100% tool accuracy</b> across evaluation suites.</li>
          <li>Architected a grounded RAG pipeline on Neon PostgreSQL and FastAPI using statistical IQR anomaly detection (<code>Q3 + 1.5 &times; IQR</code>) to flag spending spikes and produce data-verified advice.</li>
        </ul>
      </details>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Hospital Readmission Risk Prediction</h3>
      <p><a href="https://github.com/kunalverma2512/hospital-readmission-risk-ml">GitHub</a></p>
      <p><b>0.859 ROC-AUC &middot; 70.0% clinical recall across 101k+ encounters</b></p>
      <p>A leak-free clinical risk modeling pipeline across multi-visit patient histories, tuned specifically around the asymmetric cost of missed hospital readmissions.</p>
      <p><code>Python</code> <code>XGBoost</code> <code>Scikit-Learn</code> <code>ADASYN</code> <code>Pandas</code> <code>RFE</code></p>
      <details>
        <summary>Engineering breakdown</summary>
        <ul>
          <li>Engineered a zero-leakage trajectory pipeline across <b>101k+ encounters (70k unique patients)</b>, grouping multi-visit records before splitting and clustering ICD-9 billing codes into clinical risk groups.</li>
          <li>Handled a <code>12.5%</code> positive-class imbalance with ADASYN oversampling and Recursive Feature Elimination (top 30 features) to reach <b>0.859 ROC-AUC</b> and <b>0.552 PR-AUC</b> on 14k+ holdout patients.</li>
          <li>Calibrated the decision threshold from <code>0.50</code> to <code>0.315</code> to prioritize clinical recall, identifying <b>1,232 of 1,759 readmissions (70.0% recall)</b> while sustaining <b>87.8% specificity</b>.</li>
        </ul>
      </details>
    </td>
    <td width="50%" valign="top">
      <h3>Explainable Plant Disease Diagnosis</h3>
      <p><a href="https://github.com/kunalverma2512/explainable-plant-disease-diagnosis">GitHub</a></p>
      <p><b>99.7% top-1 accuracy (54k+ images) &middot; Grad-CAM + OOD safety</b></p>
      <p>An agricultural computer vision system pairing high-accuracy classification across 38 crop conditions with visual attribution maps and out-of-distribution rejection.</p>
      <p><code>Python</code> <code>PyTorch</code> <code>Torchvision</code> <code>ResNet-18</code> <code>Grad-CAM</code> <code>Streamlit</code></p>
      <details>
        <summary>Engineering breakdown</summary>
        <ul>
          <li>Fine-tuned an ImageNet-pretrained <b>ResNet-18</b> with Cosine Annealing and Label Smoothing (<code>&epsilon; = 0.10</code>) across <b>54k+ images</b> covering 38 disease conditions and 14 crops, reaching <b>99.7% top-1 test accuracy</b>.</li>
          <li>Implemented a custom <b>Grad-CAM</b> module using PyTorch forward and backward hooks on <code>layer4</code> to visually confirm attention focuses on leaf lesions rather than background cues.</li>
          <li>Added an out-of-distribution safety guardrail combining a <code>70%</code> confidence cutoff with Shannon entropy filtering (<code>H &gt; 1.50</code>), deployed in a real-time Streamlit dashboard.</li>
        </ul>
      </details>
    </td>
  </tr>
</table>

---

## Outside of Code

Earlier in college, I spent time as a member of **Mailer Daemon**, the student-run media body of IIT (ISM) Dhanbad. I stepped away from it to focus on my fourth-year coursework and engineering work, and I'm grateful for what that experience gave me — learning to listen carefully, ask thoughtful questions, and communicate ideas clearly with people across different backgrounds.

---

<div align="center">
  <a href="mailto:kunalvermah8@gmail.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg" />
      <img src="./assets/footer-dark.svg" alt="Thanks for reading this far — if you're building something thoughtful, I'd love to talk." width="100%" />
    </picture>
  </a>
</div>
