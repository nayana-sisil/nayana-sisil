<img src="./assets/header.svg" alt="Nayana Sisil — ML Engineer · Computer Vision · Agentic RAG" width="100%"/>

<p align="center">
  <a href="https://linkedin.com/in/nayanasisil">linkedin</a> &nbsp;·&nbsp;
  <a href="https://kaggle.com/nayanasisil">kaggle</a> &nbsp;·&nbsp;
  <a href="https://huggingface.co/nayanasisil2700">huggingface</a> &nbsp;·&nbsp;
  <a href="mailto:nayanasisil2700@gmail.com">nayanasisil2700@gmail.com</a>
</p>

<br>

## `model_card.md`

I like to treat myself the way I treat a model: document it honestly.

```yaml
model:          nayana-sisil
version:        3.89            # GPA, SLIIT BSc (Hons) Data Science, Dean's List x3
current_job:    ML Engineer Intern @ SpectrifyAI
task:           computer vision + agentic RAG, data cleaning -> deployed demo
objective:      every model must map to a business number
training_data:  DeepLearning.AI ML & DL · IBM RAG & Agentic AI · Kaggle · a lot of failed runs
intended_use:   production ML systems, end to end
limitations:
  - asks "what's the cost of a false negative?" before writing any code
  - will run one more experiment at 2am
  - treats a metric with no ₨ attached as unfinished
```

<br>

## `inference.log` — how my work thinks

<img src="./assets/pipeline.svg" alt="BookMind pipeline: query, retrieve, filter, rerank, explain" width="100%"/>

<br>

## `results.json` — what the models are worth

<img src="./assets/impact.svg" alt="Impact metrics: LKR 115M+ revenue protected, LKR 1.36M savings, 68% downtime reduction, 88.8% recall" width="100%"/>

<br>

## `experiments/`

| # | Project | Problem | Result | |
|---|---|---|---|---|
| 04 | **BookMind** · Agentic RAG | Recommend books by *intent and emotion*, not keywords | Semantic search → BERT emotion filter → BART-MNLI zero-shot labels → cross-encoder rerank → FLAN-T5 explanations over 5,197 cleaned records | [demo](https://huggingface.co/spaces/nayanasisil2700/Contextual-RAG-Book-Recommender) · [code](https://github.com/nayana-sisil/Contextual-RAG-Book-Recommender) |
| 03 | **Industrial Predictive Maintenance** | Failure prediction with a 96.6 : 3.4 class imbalance | Bagging + Tomek Links · **LKR 1.36M/yr** projected savings · **68%** less downtime | [demo](https://huggingface.co/spaces/nayanasisil2700/predictive-maintenance) · [code](https://github.com/nayana-sisil/predictive-maintenance-ml) |
| 02 | **E-Commerce Churn Prediction** | Catch leaving customers before they leave | LightGBM tuned on F2 · **88.8%** recall · 69.3% precision · 96.4% ROC AUC · **LKR 115M+** protected · SHAP throughout | [demo](https://predictive-customer-churn-ecommerce-retention.streamlit.app) · [code](https://github.com/nayana-sisil/predictive-customer-churn-ecommerce-retention) |
| 01 | **Global Data Job Market Analysis** | What do 1,000+ data science postings actually demand? | Skill gaps, salary correlations, career roadmap · 15+ insights | [code](https://github.com/nayana-sisil/data-job-market-analysis) |

<br>

## `training_status.log`

```text
PROJECT NEXUS — multi-agent simulation engine
Not another RAG agent platform: agents have beliefs, not retrieval.

 [████████░░]  simulation core     LangGraph agents · typed belief states   (in progress)
 [█████░░░░░]  MCP servers         per-actor information asymmetry          (in progress)
 [░░░░░░░░░░]  observability       LangSmith traces                         (queued)
 [░░░░░░░░░░]  UI                                                           (queued)
 [░░░░░░░░░░]  ML modules                                                   (queued)
```

<details>
<summary><b>What makes Nexus different</b></summary>
<br>

- Persistent, typed belief states (Pydantic) that evolve across simulation ticks
- Information asymmetry per actor, enforced through MCP server access controls
- Emergent behavior from agent-to-agent interaction, not from retrieval
- Build order: simulation core → observability → MCP servers → UI → ML modules

</details>

<br>

## `requirements.txt`

```text
# languages
python  java  javascript  sql  html  css

# machine learning
pytorch  tensorflow  scikit-learn  lightgbm  xgboost  shap  huggingface-hub

# agents
langchain  langgraph  langsmith  mcp  pydantic

# ship it
fastapi  streamlit  docker  git  github  mysql  postman  vscode  anaconda
```

<details>
<summary><b>checkpoints/ (certifications)</b></summary>
<br>

- DeepLearning.AI — Machine Learning Specialization
- DeepLearning.AI — Deep Learning Specialization
- DeepLearning.AI — Mathematics for Machine Learning
- IBM — RAG & Agentic AI Professional Certificate
- Kaggle — Python · Pandas · Machine Learning
- SLIIT — AI/ML Engineer, Stage 1 & 2

</details>

<br>

<img src="./assets/footer.svg" alt="stay curious. build. learn. repeat." width="100%"/>
