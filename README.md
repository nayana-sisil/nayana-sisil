<div align="center">

<img src="./assets/header.svg" alt="Nayana Sisil — ML Engineer · Computer Vision · Agentic RAG" width="100%"/>

[About](#about) &nbsp;·&nbsp; [Impact](#impact) &nbsp;·&nbsp; [Featured projects](#featured-projects) &nbsp;·&nbsp; [More work](#more-work) &nbsp;·&nbsp; [Building now](#building-now) &nbsp;·&nbsp; [Toolbox](#toolbox) &nbsp;·&nbsp; [Contact](#contact)

</div>

<img src="./assets/divider.svg" width="100%" alt=""/>

## About

I'm a third-year Data Science undergraduate at **SLIIT** and an **ML Engineer Intern at SpectrifyAI**, where I work on computer vision for agricultural quality intelligence.

I like to own a project end to end, from messy data to a deployed, working demo, and to judge a model by the decision it supports: money saved, churners caught, risk prioritised. Outside work I build computer vision and agentic RAG projects, and compete: **3rd place at Data Odyssey 2026** and **semi-finalist at Tech Triathlon 2026**.

| | |
|---|---|
| **Now** | ML Engineer Intern @ SpectrifyAI (Jun 2026 – present): data preprocessing, deep learning models and deployment pipelines for real-time quality assessment |
| **Team win** | SpectrifyAI took Gold for Best AI Solution in Agriculture at the National AI Awards 2026, and I'm proud to be on that team |
| **Studying** | BSc (Hons) Data Science, SLIIT · GPA 3.89 · Dean's List ×3 |
| **Credentials** | IBM RAG & Agentic AI Professional Certificate · DeepLearning.AI ML & Deep Learning Specializations |

<img src="./assets/divider.svg" width="100%" alt=""/>

## Impact

<img src="./assets/impact.svg" alt="LKR 30.51M projected annual net benefit from churn model; 88.8% recall, 95 of 107 churners caught; 180k+ order lines analysed with 11 models; 226 neighbourhoods forecast by DengueRadar" width="100%"/>

<sub>LKR figures are projections from each project's cost–benefit analysis.</sub>

<img src="./assets/divider.svg" width="100%" alt=""/>

## Featured projects

### Pothole detection with YOLO

<img align="right" width="400" src="./assets/card_pothole.svg" alt="Pothole detection: NMS-free end-to-end YOLO on CPU"/>

- **Problem:** road damage needs to be spotted in real time on hardware without a GPU.
- **Approach:** the small Ultralytics YOLO variant with a native end-to-end, NMS-free design, trained on Google Colab (Tesla T4) and run on a local Windows CPU. Dropping NMS and DFL is estimated to cut CPU latency by about 40%.
- **Result:** a trained detector that runs on video, with a reproducible one-line inference command in the repo.

[Source code](https://github.com/nayana-sisil/pothole-detection-yolo26)

<br clear="right"/>

### BookMind: agentic RAG book recommender

<img align="right" width="400" src="./assets/card_bookmind.svg" alt="BookMind: 5,197 books, intent and emotion search"/>

- **Problem:** keyword search can't capture what a reader actually wants: a mood, a feeling, a reason.
- **Approach:** semantic search over 5,197 cleaned book records, BERT emotion filtering, BART-MNLI zero-shot labeling, cross-encoder reranking, and FLAN-T5 to explain each recommendation.
- **Result:** recommendations driven by intent and emotion, shipped as a live demo.

[Live demo](https://huggingface.co/spaces/nayanasisil2700/Contextual-RAG-Book-Recommender) &nbsp;·&nbsp; [Source code](https://github.com/nayana-sisil/Contextual-RAG-Book-Recommender)

<br clear="right"/>

<img src="./assets/pipeline.svg" alt="BookMind pipeline: query, retrieve, filter, rerank, explain" width="100%"/>

### DengueRadar: dengue early warning system

<img align="right" width="400" src="./assets/card_dengue.svg" alt="DengueRadar: 226 MOH areas forecast, 3rd place at Data Odyssey 2026"/>

- **Problem:** dengue response is reactive, and district-level forecasts are too coarse to act on.
- **Approach:** I led Team ByteBrains in building a weekly risk forecast for 226 MOH divisional neighbourhoods: a stacking ensemble of CatBoost, LightGBM, XGBoost and an LSTM on 63 engineered features per area per week, plus live weather data, an officer dashboard and early-warning alerts.
- **Result:** about 77% accuracy on 16k+ unseen MOH-week pairs, and **3rd place** at Data Odyssey 2026, KDU's inter-university data science competition.

[Live demo](https://lnkd.in/gNVSsdGZ)

<br clear="right"/>

### Customer churn with an ROI lens

<img align="right" width="400" src="./assets/card_churn.svg" alt="Churn prediction: 88.8% recall, LKR 30.51M projected net benefit"/>

- **Problem:** an e-commerce platform with 17.1% annual churn was spending retention offers on loyal customers while missing the ones at risk.
- **Approach:** optimised for F2 to match the cost asymmetry (a missed churner is worth about 350,000 in lifetime value, an unnecessary offer about 20,000). LightGBM with RandomOverSampler, tuned with RandomizedSearchCV and 5-fold stratified cross-validation, with SHAP for interpretability.
- **Result:** 88.8% recall, 69.3% precision, 84.1% F2 and 96.4% ROC AUC. It catches 95 of 107 churners, focuses spend on 137 high-risk customers, and projects an annual net benefit of **LKR 30.51M**.

[Live demo](https://predictive-customer-churn-ecommerce-retention.streamlit.app) &nbsp;·&nbsp; [Source code](https://github.com/nayana-sisil/predictive-customer-churn-ecommerce-retention) &nbsp;·&nbsp; [Full write-up](https://lnkd.in/gW_jRYGt)

<br clear="right"/>

<img src="./assets/divider.svg" width="100%" alt=""/>

## More work

| Project | What it shows | Links |
|---|---|---|
| **Heads Up**: supply chain risk (team of 4, IT3091) | 180k+ order lines, 11 models against a simple baseline, delivery risk tied to revenue at risk (about 46 orders a week, roughly $36,000). A simple shipping-mode rule nearly matched the model, which pointed to a process fix rather than a bigger model. | [Live app](https://lnkd.in/geFUF5tF) · [Code](https://lnkd.in/gfBB3bSj) |
| **Predictive maintenance** (AI4I 2020) | 3.4% failures in 10,000 rows. Bagging with Tomek Links reached 88% macro F1, 0.82 PR AUC, 85% precision at 71% recall, with a projected LKR 1.36M/year saved and 68% less downtime. | [Demo](https://huggingface.co/spaces/nayanasisil2700/predictive-maintenance) · [Code](https://github.com/nayana-sisil/predictive-maintenance-ml) |
| **Data job market analysis** | 1,000+ global Data Science postings turned into skill gaps, salary correlations and 15+ insights. | [Code](https://github.com/nayana-sisil/data-job-market-analysis) |

<img src="./assets/divider.svg" width="100%" alt=""/>

## Building now

**Project Nexus** is a multi-agent simulation engine built to differ from typical RAG-based agent platforms: its agents act on beliefs, not on retrieval.

<img src="./assets/nexus.svg" alt="Project Nexus: agents exchange information over MCP-controlled channels. Build order: simulation core, MCP servers, observability, UI, ML modules." width="100%"/>

- Persistent, typed belief states (Pydantic) that evolve across simulation ticks
- Per-actor information asymmetry, enforced through MCP server access controls
- Emergent behavior from agent-to-agent interaction instead of retrieval

<img src="./assets/divider.svg" width="100%" alt=""/>

## Toolbox

| | |
|---|---|
| **Languages** | `Python` `SQL` `Java` `JavaScript` |
| **ML & deep learning** | `PyTorch` `TensorFlow` `scikit-learn` `LightGBM` `XGBoost` `CatBoost` `SHAP` |
| **Computer vision** | `Ultralytics YOLO` |
| **Agents & LLM apps** | `LangChain` `LangGraph` `LangSmith` `MCP` `Pydantic` `Hugging Face` |
| **Data & deployment** | `Pandas` `Streamlit` `FastAPI` `Docker` `MySQL` `Git` |

<img src="./assets/divider.svg" width="100%" alt=""/>

## Contact

Based in Sri Lanka. Always happy to talk about ML engineering, computer vision and agentic systems.

<div align="center">

<a href="https://linkedin.com/in/nayanasisil"><img src="./assets/btn_linkedin.svg" alt="LinkedIn" height="46"/></a>
<a href="https://nayana-sisil.github.io/nayana-ai/"><img src="./assets/btn_web.svg" alt="Portfolio" height="46"/></a>
<a href="https://huggingface.co/nayanasisil2700"><img src="./assets/btn_hf.svg" alt="Hugging Face" height="46"/></a>
<a href="https://kaggle.com/nayanasisil"><img src="./assets/btn_kaggle.svg" alt="Kaggle" height="46"/></a>
<a href="mailto:nayanasisil2700@gmail.com"><img src="./assets/btn_mail.svg" alt="Email" height="46"/></a>

<img src="./assets/footer.svg" alt="stay curious. build. learn. repeat." width="100%"/>

</div>
