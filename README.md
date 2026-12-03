## Nguyen Tan Minh

AI Engineer focused on making LLM applications more reliable: building RAG and multi-agent systems, and detecting when a model answers beyond its retrieved context. Final-year Data Science student at the Industrial University of Ho Chi Minh City (IUH). Available full-time from December 2026.

Ho Chi Minh City, Vietnam · [minhnguyen10072004@gmail.com](mailto:minhnguyen10072004@gmail.com) · [LinkedIn](https://www.linkedin.com/in/nguyen-tan-minh)

### Projects

| Project | Description | Results | Tech stack |
|---|---|---|---|
| [**ViHalluLens**](https://github.com/MinhNguyen1007/vihallulens)<br><sub>Bachelor's thesis · 2-person team · 07/2026 – 12/2026</sub> | Research on hallucination detection for Vietnamese RAG systems. Proposed a chunk-aware lookback ratio that measures the LLM's attention on each retrieved context chunk, extending Lookback Lens. | 0.757 macro-F1 on ViHallu, benchmarked against the original Lookback Lens (0.745), fine-tuned PhoBERT (0.749) and XLM-R (0.776), and an LLM judge (0.664). Deployed as a REST API with a web demo and a BM25-based RAG pipeline. | Hugging Face Transformers, Gemini API, FastAPI, Docker |
| [**Multi-Agent Content Generation System**](https://github.com/MinhNguyen1007/Agent-based-Content-Generation)<br><sub>Academic project · 2-person team · 01/2026 – 04/2026</sub> | LangGraph multi-agent system for long-form content, with agents for research, writing, editing, fact-checking and SEO, plus QA revision loops. | LLM routing across local (Ollama) and cloud (Gemini) models; asynchronous job processing with Celery and Redis, with progress streamed via WebSockets. | LangGraph, LangChain, Gemini API, Ollama, Tavily, Django, Django Channels, Celery, Redis, PostgreSQL |
| [**Remote Patient Monitoring System using Streaming MLOps**](https://github.com/MinhNguyen1007/Remote-patient-monitoring-system-using-Streaming-MLOps)<br><sub>Academic project · 2-person team · 01/2026 – 04/2026</sub> | Real-time pipeline streaming ICU vital signs (MIMIC-III) through Apache Kafka to forecast patient deterioration and detect abnormal vital-sign patterns, with automated drift detection and retraining. | Random Forest forecasting deterioration 4 hours ahead: AUROC 0.836. LSTM-Autoencoder anomaly detection: AUROC 0.864 on injected anomalies. End-to-end latency (p95) of 1.3–1.6 s for 20 patients. | Kafka, Airflow, MLflow, SHAP, FastAPI, React, PostgreSQL, Prometheus, Grafana, Docker, GitHub Actions, AWS EC2 |
| [**Sparse Deep Learning for Alpha Interpretability**](https://github.com/MinhNguyen1007/Sparse-deep-learning-for-alpha-interpretability) | Forecasting 5-day forward returns for VN30 stocks, comparing a dense MLP with an L1-regularized sparse MLP to identify the technical indicators the model relies on. Includes a Streamlit dashboard for prediction and backtesting. | The sparse model drove 59% of its weights to zero while keeping the same RMSE (0.056) and a slightly higher IC (0.065 vs. 0.056). | SHAP, Streamlit |
| [**Customer Churn Prediction MLOps**](https://github.com/MinhNguyen1007/MLOps-End-to-End-Customer-Churn-Prediction-System) | MLOps practice project built on the AIO2025 course template (DVC, Feast, MLflow, XGBoost, FastAPI). | Implemented GitHub Actions workflows that build and push the API and UI images to GHCR and deploy them over SSH. | GitHub Actions, Docker |

### Publications

Co-author, *Financial Sentiment Analysis with Market Impact Evaluation Using Performance Indicator-Aware Sentiment Features*, The 3rd International Conference on Advanced Technology & Sustainable Development (ICATSD 2026), Ho Chi Minh City, 10/2026. Accepted and presented ([certificate](certificates/ICATSD2026_Certificate_NguyenTanMinh.pdf)).

### Technical Skills

- **LLM & NLP:** RAG, AI Agents (LangGraph, LangChain), Prompt Engineering, LLM Evaluation, Fine-tuning
- **Engineering & MLOps:** Python, SQL, FastAPI, Docker, MLflow, Airflow, Kafka, AWS

### Education

**Industrial University of Ho Chi Minh City (IUH)** · Data Science · 2022 – Present<br>
GPA 3.34/4.0 · Academic Encouragement Scholarship (4 semesters)
