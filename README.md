<!-- grassclaw/grassclaw profile README -->

<div align="center">

# Aaron E

### AI Security Strategist · Systems Thinker · Founder of [0xSpectra](#)

<p>
  <img src="https://img.shields.io/badge/Agentic_AI-0A0A0A?style=for-the-badge&logo=openai&logoColor=white" alt="Agentic AI"/>
  <img src="https://img.shields.io/badge/Threat_Intelligence-1f6feb?style=for-the-badge&logo=hackthebox&logoColor=white" alt="Threat Intelligence"/>
  <img src="https://img.shields.io/badge/AI_Governance-3fb950?style=for-the-badge&logo=protocolsdotio&logoColor=white" alt="AI Governance"/>
</p>

<p>
  <a href="https://grassclaw.github.io"><img src="https://img.shields.io/badge/Portfolio-111827?style=flat-square&logo=githubpages&logoColor=white" alt="Portfolio"/></a>
  <a href="https://github.com/grassclaw/oss-reviews"><img src="https://img.shields.io/badge/OSS_Reviews-B91C1C?style=flat-square&logo=github&logoColor=white" alt="OSS Reviews"/></a>
  <a href="https://github.com/grassclaw/readings"><img src="https://img.shields.io/badge/Readings-0F766E?style=flat-square&logo=bookstack&logoColor=white" alt="Readings"/></a>
  <a href="https://www.linkedin.com/in/cyberaaron"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://repository.arizona.edu/handle/10150/680932"><img src="https://img.shields.io/badge/M.S._Thesis-AB0520?style=flat-square&logo=googlescholar&logoColor=white" alt="Thesis"/></a>
  <a href="https://openssl-conference.org/speaker?p=VII"><img src="https://img.shields.io/badge/OpenSSL_Speaker-721412?style=flat-square&logo=openssl&logoColor=white" alt="OpenSSL Speaker"/></a>
  <a href="https://iscap.us/proceedings/2025/pdf/6443.pdf"><img src="https://img.shields.io/badge/Peer--Reviewed-005571?style=flat-square&logo=ieee&logoColor=white" alt="ISCAP 2025"/></a>
</p>

</div>

---

I work on security as a **systems** problem. Give me a messy real-world substrate — certificates, malware, domains, threat feeds, models — and the job is the same: **decompose it, build the system that makes sense of it, and reason about how it behaves under an adversary.**

Right now that lens is pointed at an intersection few people occupy — **agentic AI architecture, threat intelligence, and enterprise AI governance** — designing the AI security systems large organizations trust to run in production, and deriving the strategy and frameworks from building them.

---

## 🎓 Education & Research

**M.S., Cyber, Information & Operations** *(thesis track)* — **University of Arizona**, conferred 2026

> ### "AI Minimalism: Necessity-First Security Design for Intelligent Systems"
> The next phase of AI security isn't bigger models — it's **better systems**: *justified, minimal, and accountable.*
> 📄 **[Read the thesis →](https://repository.arizona.edu/handle/10150/680932)**

Four ideas it introduces:

| Principle | The idea |
|---|---|
| **Necessity-First design** | Every guardrail must justify its cost against the risk it removes. |
| **Challenge Gates** | Human-centric checkpoints where intervention actually matters. |
| **Governance-as-Code** | Controls expressed as machine-checkable artifacts, not PDFs. |
| **Policy-as-Code** | Continuously detect *policy drift* between stated policy and running behavior. |

AI Minimalism is **one framework** under the [**0xSpectra**](#) umbrella — my independent research lab & publication. Its publication, **Spectral Analysis**, decomposes hard security systems into the parts that actually matter, one issue at a time.

---

## 🧰 Toolbox

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white"/>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white"/>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white"/>
  <img src="https://img.shields.io/badge/AWS_Bedrock-FF9900?style=flat&logo=amazonaws&logoColor=white"/>
  <img src="https://img.shields.io/badge/MCP-0A0A0A?style=flat&logo=anthropic&logoColor=white"/>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langchain&logoColor=white"/>
  <img src="https://img.shields.io/badge/MITRE_ATT%26CK-C8102E?style=flat&logo=mitre&logoColor=white"/>
  <img src="https://img.shields.io/badge/YARA-3C3C3C?style=flat&logo=virustotal&logoColor=white"/>
  <img src="https://img.shields.io/badge/Temporal-000000?style=flat&logo=temporal&logoColor=white"/>
  <img src="https://img.shields.io/badge/OSCAL-005571?style=flat&logoColor=white"/>
  <img src="https://img.shields.io/badge/Graph_Neural_Nets-EE4C2C?style=flat&logo=pytorch&logoColor=white"/>
</p>

---

## 🔬 Selected public work

> **Currently exploring (2026-12):** Agentic Offensive Frameworks — code-level trust boundaries, sandbox posture, and behavioral detection for [PentAGI](https://github.com/grassclaw/oss-reviews/blob/main/agentic-offense/pentagi.md) and [ARTEX](https://github.com/grassclaw/oss-reviews/blob/main/agentic-offense/artex.md).

<table>
<tr>
<td width="50%" valign="top">

#### [oss-reviews](https://github.com/grassclaw/oss-reviews) `Security Reviews`
*Read the harness, not the README.* Dated, commit-pinned four-axis boundary audits of open-source AI and security tools.

</td>
<td width="50%" valign="top">

#### [readings](https://github.com/grassclaw/readings) `Curated Canon`
What **grassclaw** reads and returns to: *code is law*, security principles, humans and automation, adversarial ML, and governance frameworks.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [Ja4-experimentation](https://github.com/grassclaw/Ja4-experimentation) `Python`
JA4 + ML to fingerprint operating systems in **encrypted traffic** — a systems lens on what TLS metadata still reveals.

</td>
<td width="50%" valign="top">

#### [abac-ml-sim](https://github.com/grassclaw/abac-ml-sim) `Python`
**ABAC-driven ML policy** simulating governed, attribute-based access control over automated traffic.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [RetrographyRust](https://github.com/grassclaw/RetrographyRust) · [RetrographyPy](https://github.com/grassclaw/RetrographyPy) `Rust` · `Python`
**Steganography detection** — *retego*, Latin for "uncover." Surfacing covert channels hidden inside other media.

</td>
<td width="50%" valign="top">

#### [Bedrock-AWS-PDF-Agent](https://github.com/grassclaw/Bedrock-AWS-PDF-Agent) `AWS`
**RAG pipeline on AWS Bedrock** for document analysis — applied LLM systems on managed infra.

</td>
</tr>
</table>

> 🚧 **In progress — AI Minimalism tooling:** a guardrail **cost analyzer** (is this control's overhead justified by the risk it removes?), a **policy-drift detector**, and **governance-as-code** references — turning the thesis into things you can run.

---

## 📊 GitHub

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=grassclaw&show_icons=true&hide_border=true&theme=tokyonight&count_private=true" alt="GitHub stats"/>
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=grassclaw&layout=compact&hide_border=true&theme=tokyonight&langs_count=8" alt="Top languages"/>

</div>

---

<div align="center">

🎤 **Two-time OpenSSL Conference speaker** — 2025 · [Prague 2026 →](https://openssl-conference.org/speaker?p=VII)
📰 **Peer-reviewed** — [ISCAP 2025 proceedings →](https://iscap.us/proceedings/2025/pdf/6443.pdf)

*Open to advisory conversations on secure agentic architecture, AI evaluation, and AI governance.*

</div>
