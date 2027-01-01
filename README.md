<img src="assets/header.svg" alt="Digvijay Singh Chauhan: food technologist who builds data and AI systems for businesses" width="100%"/>

### Hi, I'm Digvijay.

I have a B.Tech in Food Technology from Aligarh Muslim University (2022–2026). These days I build data and AI systems for businesses, and the food science hasn't gone anywhere: four of my projects deal with shelf life, spice adulteration, kitchen waste and nutrition.

What I care about most is whether a number holds up. Every repo here reports its first honest run, not just the best one. My CCTV door counter, for example, found 20 of 31 people with 15 false counts on its first held-out test. I fixed it, counted a fresh 40 minutes of footage by hand, and it now finds 32 of 40 with 4 false. Both runs are in the README.

I take freelance work, and I'm open to full-time roles in data science and ML engineering.

**[digvijaychauhan219@gmail.com](mailto:digvijaychauhan219@gmail.com)** · [LinkedIn](https://linkedin.com/in/digvijaychauhan219) · [Portfolio site](https://github.com/digvijay-data/personal-website-)

---

## Selected work

The six I would show first. Most of them use real public data or run on real systems: Kafka, Odoo, Airflow, Kubernetes.

<table>
<tr>
<td width="50%" valign="top">

**[Real-time fraud detection](https://github.com/digvijay-data/realtime-fraud-detection-)**<br/>
Checks every card payment on Kafka in milliseconds and explains each block. On real card data it stopped **88.6% of fraud** (blocked, or held for a one-time code) and disturbed 1.06% of genuine payments. I killed the workers 6 times during a run of 517,457 payments, and not one was lost or counted twice.<br/>
<sub>Kafka · LightGBM · FastAPI · Docker</sub>

</td>
<td width="50%" valign="top">

**[ERP data migration agent](https://github.com/digvijay-data/erp-data-migration-agent)**<br/>
Moves a company from an old ERP into Odoo and proves that every record arrived. It moved **57,021 records into a real Odoo 20 with 0 differences**, and it caught all 98 planted faults (30 kinds). Checking row counts alone caught 20.<br/>
<sub>Python · Odoo 20 JSON-2 API · FastAPI · React + TypeScript</sub>

</td>
</tr>
<tr>
<td><a href="https://github.com/digvijay-data/realtime-fraud-detection-"><img src="assets/fraud.png" alt="Fraud detection live dashboard"/></a></td>
<td><a href="https://github.com/digvijay-data/erp-data-migration-agent"><img src="assets/erp.png" alt="Migration proof: totals in the old system and Odoo agree"/></a></td>
</tr>
<tr>
<td width="50%" valign="top">

**[MLOps platform](https://github.com/digvijay-data/mlops-platform)**<br/>
Retrains, tests and rolls out a power-demand forecasting model on Kubernetes, using real US grid data. Out of **77 deliberately broken releases, 0 were missed**: 74 were stopped in shadow mode and 3 were rolled back. A 10,680-request drill on the cluster had 0 failures.<br/>
<sub>Kubernetes (kind) · MLflow · LightGBM · Terraform · Grafana</sub>

</td>
<td width="50%" valign="top">

**[Data engineering pipeline](https://github.com/digvijay-data/data-engineering-pipeline)**<br/>
Loads **26.4 million real bike trips** from three US cities, with weather, through Airflow and dbt, and refuses bad files before they reach a dashboard. The quality gate caught 154 of 165 deliberately broken copies of real files. It also found that Chicago had quietly replaced every station id in June 2025.<br/>
<sub>Airflow · dbt · BigQuery / DuckDB · Streamlit</sub>

</td>
</tr>
<tr>
<td><a href="https://github.com/digvijay-data/mlops-platform"><img src="assets/mlops.png" alt="Release dashboard with versions and rollbacks"/></a></td>
<td><a href="https://github.com/digvijay-data/data-engineering-pipeline"><img src="assets/pipeline.png" alt="What a direct load would get wrong"/></a></td>
</tr>
<tr>
<td width="50%" valign="top">

**[Hinglish LLM fine-tuning](https://github.com/digvijay-data/hinglish-llm-finetuning)**<br/>
A small open model (Qwen3 0.6B) fine-tuned with LoRA on 4 CPU cores, with no GPU, to handle Hinglish support messages like *"size chhota hai, badal do"*. It picks the right action **89%** of the time on messages it never saw. That ties a 4B model given the full rulebook (88%), and it runs about 10x faster.<br/>
<sub>Qwen3 · PyTorch · LoRA · Streamlit</sub>

</td>
<td width="50%" valign="top">

**[Retail video analytics](https://github.com/digvijay-data/retail-video-analytics)**<br/>
Turns a shop's existing cameras into footfall, queue and empty-shelf numbers, without identifying anyone. On hand-counted public CCTV it found **32 of 40 door crossings with 4 false**. A plain line counter on the same footage had 82 false. It runs at 92 ms per frame on one CPU core.<br/>
<sub>D-FINE (ONNX) · OpenCV · FastAPI · Docker</sub>

</td>
</tr>
<tr>
<td><a href="https://github.com/digvijay-data/hinglish-llm-finetuning"><img src="assets/hinglish.png" alt="Results on 209 unseen messages"/></a></td>
<td><a href="https://github.com/digvijay-data/retail-video-analytics"><img src="assets/retail.png" alt="Shop floor view with door, counter and queue zones"/></a></td>
</tr>
</table>

---

## Everything else

### LLM apps and AI agents

| Project | What it does | Result |
|---|---|---|
| [Voice AI receptionist](https://github.com/digvijay-data/voice-ai-receptionist) | Answers a clinic's phone in Hindi, Hinglish and English and books appointments, all on a CPU | Right booking in 18 of 20 simulated calls, 1.0 s median reply |
| [MCP security gateway](https://github.com/digvijay-data/mcp-security-gateway) | Sits between AI agents and their tools: approves tools, enforces rules, asks a person | Attacks that worked: 13 of 13 direct, 1 of 13 through the gateway |
| [LLM cost router](https://github.com/digvijay-data/llm-cost-router) | Sends each request to the cheapest model that can handle it | 73% cheaper at the same quality, on 3,541 Stanford HELM questions |
| [Browser ops agent](https://github.com/digvijay-data/browser-ops-agent) | Does data entry in web portals with no API, and asks before it submits | 120 of 120 correct on unseen portal wording, 0 wrong entries |
| [Company research agent](https://github.com/digvijay-data/company-research-agent) | Writes a company brief where every fact links to the sentence it came from | 99.7% of planted errors caught |
| [Chat with company data](https://github.com/digvijay-data/chat-with-company-data) | One assistant for documents and the database, with role-based access down to rows | 0 leaks in red-team tests, 32 of 32 SQL attacks blocked (demo company) |
| [Proofdesk (AI SaaS)](https://github.com/digvijay-data/ai-saas-platform) | Multi-tenant SaaS that answers security questionnaires from a company's own policies | Right passage in the top 8 for 60 of 72 real questions |
| [Contract risk analyzer](https://github.com/digvijay-data/contract-risk-analyzer) | Flags risky clauses and suggests wording to send back | F1 0.86 on 102 real contracts (CUAD); non-competes found 20 of 23 |
| [Support ticket intelligence](https://github.com/digvijay-data/support-ticket-intelligence) | Classifies, prioritises and routes tickets, and drafts replies | 91.0% across 77 intents on real banking questions (BANKING77), 83% handled automatically |
| [Voice of customer engine](https://github.com/digvijay-data/voc-action-engine) | Turns reviews and tickets into ranked issues with an owner | Catches 84% of real complaints (a standard tool: 42%), 15 of 17 food-safety incidents |
| [Customer churn assistant (RAG)](https://github.com/digvijay-data/customer-churn-llm) | Answers questions from a project's docs and shows its sources | hit@3 100% on 54 questions, refuses off-topic ones |
| [AIVOA complaint system](https://github.com/digvijay-data/aivoa-complaint-system) | Pharma complaint intake with LangGraph, plus a safety net for adverse events | Caught 25 of 33 reactions in 180 real descriptions (old rules: 9) |
| Multi-agent analyst | Planner, SQL, document and fact-checking agents write a cited report | Its fact-checker catches 92% of 2,806 planted errors (first version: 38%) · *code on request* |
| evalguard | Tests an LLM app for hallucination and blocks a release that gets worse | Caught a silent regression (p = 0.0001) · *code on request* |

### Automation for small businesses

| Project | What it does | Result |
|---|---|---|
| [WhatsApp sales bot](https://github.com/digvijay-data/whatsapp-ai-sales-bot) | Takes orders typed in Hinglish, checks out with COD or UPI, and logs every lead | 16 of 16 test conversations completed, 87% intent accuracy held out |
| [Automated business dashboard](https://github.com/digvijay-data/automated-business-dashboard) | Pulls Shopify, Amazon and Google Ads data every morning and sends an 8 AM report | 4 of 4 incidents, 0 false alarms (a ±30% rule raised 21), on demo data |
| [Shopify inventory forecaster](https://github.com/digvijay-data/shopify-inventory-forecaster) | Tells a store what to reorder and when, and writes the purchase orders | 63% fewer lost sales at the same stock value (real demand, simulated stock) |
| [Invoice extraction pipeline](https://github.com/digvijay-data/invoice-extraction-pipeline) | Reads invoices, scans and photos into Tally/ERP data, with GST checks | 36 of 36 planted defects caught, 98% of clean invoices auto-approved (synthetic invoices) |
| [AI lead generation agent](https://github.com/digvijay-data/ai-lead-gen-agent) | Finds local businesses and writes outreach that only mentions real facts | Duplicate merge precision 0.994, 6 of 6 bad drafts blocked (synthetic businesses) |
| [n8n reputation agent](https://github.com/digvijay-data/n8n-reputation-agent) | Drafts replies to Google reviews and sends the sensitive ones to the owner on Telegram | 10 workflows, 21 end-to-end tests in a real n8n |
| [DPDP compliance scanner](https://github.com/digvijay-data/dpdp-compliance-scanner) | Finds Indian personal data in databases and files and checks it against the DPDP Act | F1 0.888 on a fresh synthetic test set, first run |

### Food technology

| Project | What it does | Result |
|---|---|---|
| [Shelf-life predictor](https://github.com/digvijay-data/food-shelf-life-predictor) | Predicts how many days a batch really lasts from its storage conditions | R² 0.963, mean error 1.0 day (simulated batches) |
| [Adulteration detection](https://github.com/digvijay-data/food-adulteration-detection) | Spots metanil yellow, brick powder and papaya seeds in spice photos | 93.3% accuracy over 8 classes (synthetic images) |
| [Food waste advisor](https://github.com/digvijay-data/food-waste-advisor) | Tells a kitchen how much of each dish to cook tomorrow | 36% less unsold on a real French bakery's till data; 29% less waste on a simulated kitchen |
| [Recipe and nutrition optimizer](https://github.com/digvijay-data/smart-recipe-nutrition-optimizer) | Cheapest Indian day of meals that meets every ICMR-NIN target, on real IFCT 2017 data | A full day from ₹37 to ₹92 |

### ML and analytics

| Project | What it does | Result |
|---|---|---|
| [GST invoice fraud detector](https://github.com/digvijay-data/gst-invoice-fraud-detector) | Finds fake invoices and circular trading, and gives the reason for each alert | 96.9% of fraud caught, 2.3% of genuine invoices flagged (simulated data) |
| [Customer churn prediction](https://github.com/digvijay-data/customer-churn-prediction) | Scores churn risk with SHAP reasons and turns it into a call list | Catches 72% of churners on the IBM Telco data |
| [Job market skill analyzer](https://github.com/digvijay-data/Job-market-skill-demand-analyzer) | What employers ask for, by role and city, across 94,291 real Indian job posts (2023–2025) | SQL in 62% of posts, Python in 61% |
| [Creator analytics](https://github.com/digvijay-data/creator-analytics-idea-generator) | Works out what performs on a channel and ranks new content ideas | On 300 real channels, the ideas it rated highest got 1.69x the usual views |
| [Amazon Nestlé scraping](https://github.com/digvijay-data/amazon-nestle-web-scraping) | Scrapes, cleans and compares price per 100 g in a dashboard | 189 listings, 29 brands |

Some of these use synthetic data where real data can't be shared. Each README says which, and how the numbers were measured.

---

## How I got here

I started with Python, SQL and a web scraper, then built my first proper model (telecom churn). Along the way I did the IBM Machine Learning certificate and the BCG X and Tata iQ data science job simulations. RAG chatbots and LangGraph workflows came next. After that came a batch of business tools in food, tax, legal and support. The work since then is the harder part: streaming, migrations, Kubernetes, fine-tuning and keeping AI agents safe.

## Tools I use

**Languages and data:** Python, SQL, PostgreSQL, DuckDB, BigQuery, pandas<br/>
**ML:** scikit-learn, LightGBM, XGBoost, CatBoost, SHAP, PyTorch, LoRA fine-tuning, OpenCV<br/>
**LLMs and agents:** Claude and open models, LangGraph, RAG (FAISS, Qdrant, pgvector), MCP, evals and guardrails<br/>
**Data engineering and MLOps:** Airflow, dbt, Kafka, Docker, Kubernetes, Terraform, GitHub Actions<br/>
**Apps:** FastAPI, Streamlit, React, Next.js, n8n<br/>
**Integrations:** WhatsApp Cloud API, Shopify, Amazon SP-API, Google Ads, Gmail, Sheets, Odoo, Tally, Twilio

---

<sub>Every repo has tests and CI, and most run in a demo mode without paid API keys, so you can clone one and see it work.</sub>
