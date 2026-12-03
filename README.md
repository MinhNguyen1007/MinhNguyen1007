## Nguyen Tan Minh

Final-year Data Science student at the Industrial University of Ho Chi Minh City (IUH), GPA 3.34/4.0.
I work mainly on LLM applications: RAG, AI agents, and detecting hallucinations in RAG answers. I also care about the MLOps side, getting models served, monitored and retrained.
Looking for a full-time AI/ML Engineer role from December 2026.

Email: [minhnguyen10072004@gmail.com](mailto:minhnguyen10072004@gmail.com) · [LinkedIn](https://www.linkedin.com/in/nguyen-minh-658272359)

### Projects

| Project | What it does | Results | Stack |
|---|---|---|---|
| [**ViHalluLens**](https://github.com/MinhNguyen1007/vihallulens)<br><sub>Bachelor's thesis, team of 2</sub> | Detects hallucinations in Vietnamese RAG answers from the attention of Qwen2.5-7B on each retrieved chunk (chunk-aware lookback ratio), then classifies them as faithful, intrinsic or extrinsic with a small linear model. No fine-tuning of the LLM. | 0.757 macro-F1 on ViHallu with 579 trainable parameters, on par with fine-tuned PhoBERT (0.749) and close to XLM-R large (0.776); a Gemini judge got 0.664. Best calibration of all methods tested (ECE 0.044). Served as a REST API with a web demo and a small BM25 RAG pipeline. | PyTorch, Hugging Face, scikit-learn, FastAPI, Docker |
| [**Multi-Agent Content Generation**](https://github.com/MinhNguyen1007/Agent-based-Content-Generation)<br><sub>Course project, team of 2</sub> | Django app where LangGraph agents research a topic, build an outline (the user can approve it first), write sections in parallel, then edit, fact-check, optimize SEO and run QA, sending the draft back for revision if it fails. | Switches between local (Ollama) and cloud (Gemini) models. Jobs run in Celery, progress is streamed live to the dashboard over WebSocket, output exports to Markdown, HTML or DOCX. | LangGraph, LangChain, Django, Celery, Redis, PostgreSQL |
| [**Remote Patient Monitoring**](https://github.com/MinhNguyen1007/Remote-patient-monitoring-system-using-Streaming-MLOps)<br><sub>Course project, team of 2</sub> | Streams ICU vital signs (MIMIC-III) through Kafka, forecasts deterioration 4 hours ahead, flags abnormal patterns with an LSTM autoencoder and sends alerts to the assigned doctor or nurse. Airflow detects drift and retrains; a new model goes live only if it passes a quality gate. | Risk model: AUROC 0.836, recall 0.79 on critical cases (15 held-out patients). Anomaly model: AUROC 0.864 on injected anomalies. End-to-end latency p95 1.3–1.6 s with 20 patients. | Kafka, Airflow, MLflow, scikit-learn, TensorFlow, FastAPI, React, Prometheus, Grafana, AWS EC2 |
| [**Sparse MLP for VN30**](https://github.com/MinhNguyen1007/Sparse-deep-learning-for-alpha-interpretability) | Predicts 5-day returns for VN30 stocks and compares a dense MLP with an L1-regularized one to see which technical indicators the model relies on. Streamlit app for prediction and backtesting. | The sparse model drops 59% of its weights with the same RMSE (0.056) and a slightly higher IC (0.065 vs 0.056). | PyTorch, SHAP, Streamlit |
| [**Churn Prediction MLOps**](https://github.com/MinhNguyen1007/MLOps-End-to-End-Customer-Churn-Prediction-System) | MLOps practice on the AIO2025 course template (DVC, Feast, MLflow, XGBoost, FastAPI). | Added GitHub Actions workflows that build the API and UI images, push them to GHCR and deploy over SSH. | GitHub Actions, Docker |

### Research

Co-author, *Financial Sentiment Analysis with Market Impact Evaluation Using Performance Indicator-Aware Sentiment Features*, ICATSD 2026 (The 3rd International Conference on Advanced Technology & Sustainable Development), 10/2026.

### Skills

- **Languages:** Python, SQL
- **LLM & NLP:** RAG, AI agents (LangGraph, LangChain), Hugging Face Transformers, fine-tuning, Gemini API, Ollama
- **Machine learning:** PyTorch, TensorFlow/Keras, scikit-learn
- **Backend & databases:** FastAPI, Django, PostgreSQL, Redis
- **MLOps & data:** Docker, MLflow, Airflow, Kafka, Prometheus, Grafana, AWS EC2
