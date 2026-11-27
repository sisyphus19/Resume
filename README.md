# Atharv Shah

Noida, India · [atharv.shah021@gmail.com](mailto:atharv.shah021@gmail.com) · [GitHub](https://github.com/sisyphus19) · [LinkedIn](https://www.linkedin.com/in/atharv-shah-378082320/)

📄 **Resume:** [`Atharv_Shah_Resume.pdf`](Atharv_Shah_Resume.pdf) (LaTeX source: [`Atharv_Shah_Resume.tex`](Atharv_Shah_Resume.tex))

---

## Education

- **The LNM Institute of Information Technology (LNMIIT)**, Jaipur, India
  *Bachelor of Technology, Communication and Computer Engineering; 2023–2027; CGPA 7.19/10*
- **White Leaf Public School**, India: *CBSE Class XII; 91.60%*
- **Indus Valley Public School**, India: *CBSE Class X; 95.30%*

## Experience

### Software Intern, Cleanko India Pvt. Ltd. (May 2026 – Jul 2026)

- **Data integration:** Built Python/SQL workflows integrating SQL Server data for downstream analysis.
- **Automation:** Automated extraction, cleaning, transformation and validation steps, with version control.

### AI Research Intern: Breast Cancer Computer-Aided Diagnosis, LNMIIT (May 2026 – Jul 2026)
*PyTorch, interpretable ML; first-author manuscript submitted for publication*

- **Problem framing:** Designed GrC-CAD, a mammogram classifier that explains each prediction through learned prototypes, so clinicians can see why a case was flagged.
- **Results:** Raised 5-fold AUC from 0.794 to **0.833** and cut cross-fold variability by **58%** versus a matched baseline (CBIS-DDSM: 0.710 to 0.777), with only 0.75% more parameters.
- **Root-cause analysis:** Traced failing training runs to three separate causes (distance-based kernels losing contrast, a normalisation mismatch, stacked class-imbalance corrections) and fixed each.

### AI/ML Teaching Assistant, LNMIIT (Jan 2026 – Apr 2026)
*Lab sessions for 60 students*

- **Teaching:** Taught and graded Python ML labs on classification, regression, clustering, CNNs, time series, search and probabilistic reasoning.

## Projects

### [PaymentPulse: Payments Analytics Platform](https://github.com/sisyphus19/PaymentPulse)
*SQL, DuckDB, dbt, Python*

- **Metrics & SQL:** Modelled 75K transactions into a star schema with dbt metric marts and wrote 10 SQL analyses: failure rate by payment method, merchant concentration, spend by customer segment, and hourly peaks for capacity planning.
- **Data trust:** Added 14 data-quality checks and 7 financial controls, including a zero-delta reconciliation (every raw row loaded or quarantined), with 71 automated tests in CI.
- **Decision analysis:** Priced fraud-alert policies in £ (missed fraud vs review cost) on a held-out month; alerting cut cost by over 90%, and a more complex rule caught 25% more takeovers but saved nothing on average, so the simpler threshold stayed.

### [AlexandrAI: Retrieval-Augmented Book Recommender](https://github.com/sisyphus19/AlexandrAI)
*Python, FastAPI, Qdrant, Redis*

- **Ranking:** Retrieved matches from a 10,000-book catalog by meaning (MiniLM embeddings in a Qdrant vector index), then re-ranked the top 20 on similarity, genre affinity, popularity and recency.
- **User experience:** Explained each recommendation with an LLM, falling back to template explanations on timeout so users never wait, plus a catalog Q&A answered from book metadata.
- **Instrumentation:** Split the platform into six FastAPI services with request-ID tracing, Prometheus metrics and Redis caching, so latency and load are visible per service.

### [Bengaluru Traffic Demand Forecasting](https://github.com/sisyphus19/bengaluru-traffic-congestion)
*Python, LightGBM, XGBoost, CatBoost*

- **Demand signals:** Forecast demand per location in 15-minute slots using lagged and rolling demand, time-of-day and day-of-week patterns, and location–time interactions.
- **Honest validation:** Used a strict chronological split mirroring the forecast period, fitting encodings and imputation on past data only, so no future information leaked in.
- **Results:** Tuned three gradient-boosting models with Optuna and stacked them with a Ridge meta-learner (validation R² 0.92).

## Technical Skills

- **Analytics:** SQL (joins, window functions, star schemas), KPI and metric definition, segment analysis, data quality and reconciliation, demand forecasting, hypothesis testing, cost–benefit analysis, RAG-based ranking
- **Languages & Libraries:** Python (pandas, NumPy, SciPy, scikit-learn, LightGBM, XGBoost, sentence-transformers), SQL, Bash
- **Data & Tools:** DuckDB, SQL Server, PostgreSQL, dbt, FastAPI, Qdrant, Redis, Git, GitHub Actions, Docker, MLflow

## Leadership & Interests

- **Chess:** 1752 Chess.com rapid rating; regular rapid player.
- **Coordinator, Literary Committee** (LNMIIT): led 30+ members; ran events for 500+ participants.
- **Associate Coordinator, Counselling Cell** (LNMIIT): ran student outreach and communication.

---

### Building the PDF from source

The LaTeX source compiles with pdfLaTeX (standard TeX Live packages):

```bash
pdflatex Atharv_Shah_Resume.tex
```
