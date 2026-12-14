<div align="center">

# Harshit Jain

**AI engineer building LLM systems that have to show their work.**

MSc Computer Science (Agentic AI/ML), University College Dublin · Based in Ireland · Eligible to work in Ireland without sponsorship

[![LinkedIn](https://img.shields.io/badge/LinkedIn-harshitjain01-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/harshitjain01)
[![Portfolio](https://img.shields.io/badge/Portfolio-portfolio--harshit--two.vercel.app-000000?style=flat-square&logo=vercel&logoColor=white)](https://portfolio-harshit-two.vercel.app)
[![Email](https://img.shields.io/badge/Email-harshitjain25@outlook.com-0078D4?style=flat-square&logo=microsoftoutlook&logoColor=white)](mailto:harshitjain25@outlook.com)

</div>

---

## What I do

I build AI systems where **deterministic code decides the facts and the LLM only does the interpreting**. Every answer traces back to a source, uncertainty is a real result instead of a guess, and bad output fails closed instead of reaching a user.

## Featured projects

### [EU AI Act Compliance Platform](https://github.com/harshitonhub/eu-ai-act-compliance)
`Python` `FastAPI` `SQLAlchemy` `Pydantic` `Anthropic API` · MIT · self-hostable

Describe an AI system and it classifies it against the EU AI Act, maps the obligations that apply, checks your evidence against them, and produces a cited report with gaps and human-review flags.

- **Citations are enforced by code, not by prompt.** A classification cannot be constructed without a cited legal requirement (Pydantic validator), and every citation is checked against the retrieved text. If it can't be verified, the answer fails closed.
- **Tenant isolation lives in the ORM.** A SQLAlchemy event listener injects the tenant filter into every query and refuses cross-tenant writes, so a query that forgets to scope raises instead of leaking.
- **Mutation-tested.** Disabling the read filter fails 11 of 17 isolation tests; disabling the write guard errors 15. The tests catch real leaks.
- **229 tests**, including 25 adversarial cross-tenant cases and prompt-injection and citation-bypass suites, all running offline against a fake LLM provider.
- Built because the commercial tools in this space are closed-source enterprise sales, out of reach for the smaller companies the Act hits hardest.

### [GRID ORACLE: F1 Race Engineer Agent](https://github.com/harshitonhub/grid-oracle-f1-agent)
`Python` `OpenAI Responses API` `RAG` `Function calling` `Code interpreter`

You play team principal, the agent plays race engineer: live strategy calls, radio-style replies with a confidence score, and pushback when you make a bad call.

- **Every recommendation must cite** the knowledge-file section behind it (RAG over a vector store, enforced as a hard requirement).
- **7 function tools** wired to live OpenF1 data (lap times, tyre age, gaps) and OpenWeatherMap. Rain probability above 40% at Spa flips the call from a one-stop to a two-stop.
- **No mental arithmetic.** Undercut windows and Monte Carlo championship scenarios run through the code interpreter, not the model's head.

### More work

| Project | What it is | Stack |
|---|---|---|
| [Cloud Healthcare Analytics](https://github.com/harshitonhub/cloud-healthcare-analytics) | Serverless data warehouse for health-insurance risk and premium analysis, with a Streamlit dashboard | AWS S3, Glue, Glue Crawler, Athena, SQL |
| [VacuumWorld](https://github.com/harshitonhub/Vaccummworld) | Multi-agent vacuum-robot environment on a 2D grid world | Java |

## Experience

| | |
|---|---|
| **AI/ML Engineering Intern**<br>Cavalloré (equine health-tech) | Computer vision for on-device injury detection. |
| **Data Science / Data Engineering Intern**<br>Celebal Technologies | Cut ETL integration time by **30%**. Improved a forecasting model's accuracy by **15%**. |

## Toolbox

<table>
<tr><td><b>Languages</b></td><td>Python · SQL · Java · JavaScript</td></tr>
<tr><td><b>AI / LLM</b></td><td>RAG · tool and function calling · agent design · structured output and schema validation · adversarial testing · OpenAI and Anthropic APIs</td></tr>
<tr><td><b>Data and cloud</b></td><td>AWS (S3, Glue, Athena) · ETL pipelines · forecasting · Streamlit</td></tr>
<tr><td><b>Engineering</b></td><td>FastAPI · SQLAlchemy · Pydantic · multi-tenant design · pytest · Git</td></tr>
</table>

## Education

- **MSc Computer Science (Agentic AI/ML)**, University College Dublin, 2025 to 2026
- **BCA Computer Applications**, Amity University Rajasthan, 2022 to 2025

---

<div align="center">

**Open to AI/ML engineering and data roles in Ireland.** Fastest way to reach me: [LinkedIn](https://linkedin.com/in/harshitjain01) or [email](mailto:harshitjain25@outlook.com).

</div>
