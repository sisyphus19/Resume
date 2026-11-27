# Atharv Shah

Noida, India · [atharv.shah021@gmail.com](mailto:atharv.shah021@gmail.com) · [GitHub](https://github.com/sisyphus19) · [LinkedIn](https://www.linkedin.com/in/atharv-shah-378082320/)

📄 **Resume:** [`Atharv_Shah_Resume.pdf`](Atharv_Shah_Resume.pdf) (LaTeX source: [`Atharv_Shah_Resume.tex`](Atharv_Shah_Resume.tex))

📊 **Product Analyst resume:** [`product-analyst/Atharv_Shah_Resume_Product_Analyst.pdf`](product-analyst/Atharv_Shah_Resume_Product_Analyst.pdf) (LaTeX source: [`.tex`](product-analyst/Atharv_Shah_Resume_Product_Analyst.tex))

---

## Education

- **The LNM Institute of Information Technology (LNMIIT)**, Jaipur, India
  *Bachelor of Technology, Communication and Computer Engineering; 2023–2027*
- **White Leaf Public School**, India: *CBSE Class XII; 91.60%*
- **Indus Valley Public School**, India: *CBSE Class X; 95.30%*

## Technical Skills

- **Languages:** Python, SQL, Bash
- **ML / AI:** PyTorch, scikit-learn, Computer Vision, CNNs, NLP, RAG, Reinforcement Learning, Anomaly Detection
- **MLOps / DevOps:** MLflow, Docker, GitHub Actions, CI/CD, Model Monitoring, Drift Detection, Kubernetes/Helm
- **Data / Cloud:** ETL/ELT, Data Pipelines, Data Quality, AWS (S3, SageMaker, Lambda, Step Functions, CloudWatch)
- **Databases / Frameworks:** PostgreSQL, SQL Server, DuckDB, MongoDB, Redis, Qdrant, FastAPI, pandas, OpenCV

## Projects

### [PaymentPulse: Payments Data & MLOps Platform](https://github.com/sisyphus19/PaymentPulse)
*Python, SQL, DuckDB, scikit-learn, MLflow, Docker, GitHub Actions, AWS*

- **Data Pipeline:** Built an end-to-end data and ML pipeline processing 75K transactions through Bronze/Silver/Gold layers with schema validation, deduplication, quarantine handling, and dimensional modeling.
- **Data Quality & Controls:** Implemented 14 automated data-quality checks and 7 risk/control checks (100% DQ validation, zero reconciliation delta); automated regression tests in GitHub Actions with Docker.
- **Model Operations:** Productionized an Isolation Forest anomaly detector with MLflow artifacts, automated validation gates, and PSI-based drift monitoring; designed the AWS deployment (S3, SageMaker Pipelines, Lambda, Step Functions, CloudWatch).

### [AlexandrAI: Microservice Book Recommendation & RAG Platform](https://github.com/sisyphus19/AlexandrAI)
*Python, FastAPI, Qdrant, Redis, PostgreSQL, Docker, GitHub Actions*

- **Retrieval & Ranking:** Built semantic search over 10K books (MiniLM embeddings in Qdrant) with a multi-factor re-ranker blending semantic, genre-affinity, popularity, and recency scores.
- **Architecture:** Designed six FastAPI services behind a gateway with JWT auth, request-ID tracing, Prometheus metrics, and a Redis-queued LLM worker that falls back to template explanations on timeout.
- **Delivery:** Dockerized with Compose, wrote Kubernetes/Helm/ArgoCD manifests, and added pytest with GitHub Actions CI.

### [Pokémon Blue Reinforcement Learning Agent](https://github.com/sisyphus19/pokemon-blue-ai)
*Python, PyTorch, Gymnasium, PyBoy*

- **Agent:** Built a Dueling DQN pipeline (experience replay, target network, ε-greedy decay) that learns from 84×84 stacked grayscale frames over 9 discrete Game Boy actions.
- **Environment:** Wrote a custom Gymnasium wrapper over the PyBoy emulator that reads game memory directly for semantic state, avoiding fragile OCR.
- **Reward Shaping:** Designed a shaped reward for sparse-reward gameplay (tile/map exploration, level-ups, battle wins, badges, faint penalties) with TensorBoard tracking and an evaluation script.

## Experience

### AI Research Intern: Breast Cancer Computer-Aided Diagnosis, LNMIIT
*PyTorch, computer vision, interpretable ML; first-author manuscript submitted for publication*

- Designed **GrC-CAD**, an end-to-end trainable mammogram classifier combining a five-level CNN encoder with a differentiable Gaussian Information Granule Network for prototype-based, interpretable predictions.
- Raised MIAS 5-fold CV AUC from 0.794 to **0.833** and cut cross-fold AUC variability by **58%** versus a matched baseline; AUC improved from 0.710 to 0.777 on CBIS-DDSM, with only 0.75% more parameters.
- Diagnosed and fixed three training failures: distance concentration in Gaussian kernels, BatchNorm statistics mismatch during K-Means initialization, and minority-class collapse from stacked imbalance corrections.

### Software Intern: Industrial Automation
*Python, SQL, data validation*

- Built Python/SQL workflows integrating SQL Server data and automating extraction, cleaning, transformation, and validation for downstream analysis, using version control and maintainable engineering practices.

### AIML Teaching Assistant, LNMIIT
*AI/ML laboratory sessions for 60 students*

- Taught and graded Python ML labs spanning classification, regression, clustering, CNNs, time series, search, and probabilistic reasoning.

## Leadership

- **Coordinator, Literary Committee** (LNMIIT): led 30+ members; events for 500+ participants.
- **Associate Coordinator, Counselling Cell** (LNMIIT): ran student outreach and resource-awareness communication.

---

### Building the PDF from source

The LaTeX source needs XeLaTeX and the Latin Modern fonts:

```bash
xelatex Atharv_Shah_Resume.tex
```
