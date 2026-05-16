# tarkon-model-serving

The **Model Serving** service hosts and serves Tarkon's custom ML models (recommendation, personalisation, weakness prediction) as low-latency REST and gRPC APIs.

---

## Responsibilities

- Serve scikit-learn, PyTorch, and ONNX models
- A/B testing and shadow deployment for model experiments
- Autoscaling based on request load
- Feature fetching from `tarkon-feature-store` per request
- Model versioning and rollback
- Latency SLO enforcement (p99 < 50ms for critical paths)
- Integration with `tarkon-ai-governance` for model audit

---

## Models Served

| Model                       | Type           | Use Case                                |
|-----------------------------|----------------|-----------------------------------------|
| `weakness_predictor`        | Multi-label    | Predict concept weaknesses              |
| `assignment_recommender`    | Collaborative  | Recommend next assignments              |
| `difficulty_estimator`      | Regression     | Estimate task difficulty for a student  |
| `engagement_scorer`         | Binary         | Predict engagement drop-off             |

---

## Tech Stack

| Layer        | Technology                    |
|--------------|-------------------------------|
| Language     | Python 3.12                   |
| Serving      | BentoML / Triton Inference    |
| Framework    | FastAPI                       |
| Runtime      | ONNX Runtime                  |
| Experiments  | MLflow                        |
| Testing      | pytest                        |

---

## Project Structure

```
src/
  __init__.py
  api.py
  config.py
  models/
    __init__.py
    weakness_predictor.py
    assignment_recommender.py
    difficulty_estimator.py
    engagement_scorer.py
  serving/
    __init__.py
    loader.py
    predictor.py
    ab_test.py
  feature_client/
    __init__.py
    feature_fetcher.py
  monitoring/
    __init__.py
    latency.py
    drift.py
  utils/
    __init__.py
model_registry/
  weakness_predictor/
  assignment_recommender/
tests/
  test_predictor.py
docs/
Dockerfile
```

---

## Quick Start

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn src.api:app --reload --port 9017
```

---

## License

MIT
