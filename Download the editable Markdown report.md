---
title: "MLflow, Docker, and Prometheus/Grafana: A Practical MLOps Review"
author: "Radha Karthikeyan"
date: "December 4, 2026"
lang: en
geometry: margin=0.68in
fontsize: 10pt
---

# MLflow, Docker, and Prometheus/Grafana: A Practical MLOps Review

**Author:** Radha Karthikeyan  
**Language:** English  
**Date:** December 4, 2026

## 1. Executive summary

Machine learning systems require more than an accurate model. Teams must reproduce experiments, control model versions, package software consistently, and observe the deployed service. This report reviews a practical toolchain built from **MLflow**, **Docker**, and **Prometheus with Grafana**. MLflow records experiments and manages model versions; Docker packages the selected model, application code, and dependencies into a portable image; Prometheus collects time-series service metrics; and Grafana converts those metrics into operational dashboards. Together, these tools cover four important MLOps stages: experimentation, model management, deployment packaging, and production monitoring. The combination is suitable for a small or medium team that wants modular, open-source components without adopting a large integrated platform.

## 2. Problem and MLOps role

Consider a team that trains a Scikit-learn classification model and exposes predictions through a Python API. A notebook may initially be sufficient, but repeatability becomes difficult as experiments multiply. Team members need to know which data, parameters, code, and metrics produced the preferred model. After selection, the same Python and library versions must run in testing and production. Once deployed, the team must detect slow responses, failed requests, resource pressure, and changes in model-service behaviour.

The proposed toolchain assigns a clear responsibility to each component:

| MLOps need | Tool | Lifecycle role |
|---|---|---|
| Compare experiments and preserve evidence | MLflow Tracking | Experimentation and reproducibility |
| Version and identify approved model artifacts | MLflow Model Registry | Model management and governance |
| Package the API, model, and runtime dependencies | Docker | Build and deployment packaging |
| Collect request, latency, error, and resource metrics | Prometheus | Production observability and alerting |
| Present operational information to users | Grafana | Dashboards and troubleshooting |

This separation is useful because no single tool is forced to perform every MLOps function. MLflow is not a container orchestrator, Docker is not an experiment tracker, and Grafana is not a model registry. Their interfaces create a simple chain from model development to service operation.

## 3. How the technologies work in practice

### 3.1 MLflow for experiment tracking and model management

MLflow Tracking organizes training executions as **runs** within **experiments**. A run can record parameters such as `max_depth`, metrics such as validation accuracy, tags such as a dataset version, and artifacts such as plots or serialized model files. Its API and user interface make it possible to compare runs instead of relying on manually named files or notebook output.

A minimal Scikit-learn training fragment is:

```python
import mlflow
import mlflow.sklearn

with mlflow.start_run():
    mlflow.log_param("max_depth", 5)
    mlflow.log_param("random_state", 42)
    mlflow.log_metric("validation_accuracy", 0.92)
    mlflow.sklearn.log_model(model, name="classifier")
```

The value `0.92` is illustrative. In a real project it must be calculated from a held-out validation set and accompanied by appropriate metrics such as precision, recall, F1 score, or ROC-AUC when class balance and error costs require them.

After evaluation, the chosen model can be registered in the MLflow Model Registry. Registry versions, aliases, tags, and lineage help a team identify which run produced a candidate model. A controlled workflow can assign an alias such as `champion` only after validation tests and approval. For a self-hosted shared setup, the tracking server should use persistent backend and artifact storage rather than a developer's temporary local directory. Access control, backup, and retention also need to be designed around the deployment environment.

### 3.2 Docker for reproducible packaging

Docker uses a `Dockerfile` to build an immutable image containing the inference application and its dependencies. A container is a running instance of that image. This reduces differences between a developer laptop, a test server, and a production host because the application executes with the same packaged runtime.

A small inference-service image might start with:

```dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .

EXPOSE 8000
CMD ["uvicorn", "app:api", "--host", "0.0.0.0", "--port", "8000"]
```

For production, a team should pin dependency versions, use a small trusted base image, run as a non-root user, scan packages and image layers for vulnerabilities, avoid embedding secrets, and tag images with an immutable version or digest. The model can be included in the image for simple releases or downloaded at startup from controlled artifact storage. Including it creates a self-contained release, while downloading it separates application and model updates but adds network, authentication, and availability dependencies.

Docker improves packaging consistency but does not by itself provide high availability, automatic scaling, or multi-host scheduling. Those capabilities require a deployment platform such as Kubernetes, AWS Fargate, or a managed container service. For this mini-project, Docker is treated as the packaging and local execution layer rather than a complete production platform.

### 3.3 Prometheus and Grafana for monitoring

Prometheus collects numerical measurements as time-series data, typically by scraping an HTTP metrics endpoint. A Python inference API can expose metrics using the Prometheus client library. Useful service-level metrics include:

- request count by endpoint and response status;
- inference latency using histogram buckets;
- failed prediction count;
- in-progress requests;
- process CPU and memory consumption;
- model version currently serving traffic.

Example instrumentation is shown below:

```python
from prometheus_client import Counter, Histogram

REQUESTS = Counter(
    "prediction_requests_total",
    "Total prediction requests",
    ["status"]
)
LATENCY = Histogram(
    "prediction_latency_seconds",
    "Prediction request latency"
)
```

A counter is appropriate for cumulative request or error totals. A histogram is appropriate for response-time distributions and percentile calculations. Metric labels must remain bounded. Labels such as `model_version` or a small set of status values are manageable; a label containing customer IDs or raw request values would create high cardinality, increase storage cost, and may expose sensitive data.

Grafana connects to Prometheus as a data source and presents query results in panels. A compact model-service dashboard could display request rate, error percentage, p50/p95 latency, container memory, and the active model version. Alerts should be linked to an operational response. Illustrative starting thresholds might include a p95 latency above 500 ms for 10 minutes or an HTTP 5xx error ratio above 2% for 5 minutes, but the final thresholds must be derived from service-level objectives and normal workload behaviour.

Operational monitoring does not automatically detect statistical model drift. Prometheus can store aggregated model indicators, but drift analysis requires safe capture of prediction and outcome distributions, comparison with a reference population, and controls for privacy and delayed labels. This is a complementary process, not a feature delivered by dashboards alone.

## 4. Integrated workflow and architecture

The tools form the following workflow:

```text
Training data and code
        |
        v
Model training -----> MLflow Tracking
                          |
                     compare runs
                          |
                          v
                 MLflow Model Registry
                   approved model alias
                          |
                          v
                Docker image build/test
                          |
                          v
                Containerized prediction API
                          |
               /metrics endpoint
                          |
                          v
                    Prometheus
                          |
                          v
                 Grafana dashboard
```

A practical sequence is:

1. **Train and evaluate.** The training script splits the data, fits candidate Scikit-learn models, and calculates validation metrics.
2. **Track evidence.** MLflow records parameters, metrics, artifacts, code context, and the produced model for each run.
3. **Select and register.** The team compares runs, executes validation checks, registers the chosen model, and assigns a controlled alias.
4. **Package and test.** A build process creates a Docker image containing the prediction API and an identified model version. Automated tests confirm that the image starts, exposes a health endpoint, and returns a valid prediction schema.
5. **Deploy and observe.** The container runs in the target environment. Prometheus scrapes its metrics endpoint and Grafana displays service health. Alert rules notify the responsible team when agreed thresholds are exceeded.
6. **Improve or roll back.** Operational evidence and newly labelled data inform retraining. If a release is defective, the team redeploys a previously tested image and model version.

Traceability should connect the MLflow run ID, registered model version, source commit, and Docker image tag or digest. This makes the release auditable and supports rollback. Secrets such as registry credentials should be injected at runtime by the deployment platform, never written into source code, MLflow parameters, or Docker image layers.

## 5. Practical example

Assume the team predicts whether a customer will respond to a marketing offer. It compares three classifiers with different hyperparameters. MLflow stores each run's validation F1 score, precision, recall, training duration, confusion matrix, and serialized model. The team selects the model that satisfies the agreed quality criteria rather than selecting accuracy alone.

The approved model is registered and identified by a model alias. A FastAPI service loads that version and validates each request against a fixed schema. Docker packages the service, model-loading logic, and pinned Python dependencies. Before release, the image is tested locally with a known input and expected response shape.

After deployment, the API exposes Prometheus metrics. Grafana shows request throughput, error ratio, p95 latency, memory usage, and model version. If latency rises above the service objective, the dashboard helps determine whether traffic, memory, or application failures changed at the same time. If prediction distributions shift, the team begins a separate drift investigation using aggregated, privacy-reviewed data before deciding whether retraining is appropriate.

Acceptance checks for this small workflow are:

- every candidate model has a searchable MLflow run;
- the released model version is linked to its source run;
- the Docker image builds from a clean environment and starts successfully;
- `/health` and `/metrics` endpoints respond;
- a Grafana dashboard displays current Prometheus data;
- an alert rule can be tested without waiting for a real incident;
- the deployed image and model can be rolled back to a known version.

## 6. Strengths, limitations, and operational risks

| Technology | Main strengths | Limitations and risks | Practical mitigation |
|---|---|---|---|
| MLflow | Central comparison of runs; model lineage, versions, aliases, and tags | Shared deployments need persistent stores, access controls, backup, and lifecycle rules | Use a database-backed server, durable artifact storage, authentication, backups, and retention policies |
| Docker | Repeatable packaging; isolates dependencies; portable image format | Vulnerable base images, embedded secrets, oversized images, and mutable tags can weaken releases | Pin versions/digests, scan images, use non-root execution, keep secrets external, and prefer immutable release tags |
| Prometheus | Strong time-series model, PromQL, scraping, and alert integration | High-cardinality labels and long retention can consume significant resources | Restrict label values, define retention, aggregate where suitable, and monitor Prometheus itself |
| Grafana | Flexible dashboards and a clear operational view | A dashboard can create false confidence if metrics or thresholds are poorly selected | Base panels and alerts on service objectives; test queries and alert routes regularly |

The combined stack is modular and avoids lock-in to a single end-to-end platform. The trade-off is integration work. The team must operate multiple services, define identities and network access, secure the artifact and image supply chain, and maintain links between experiment, model, image, and deployment metadata.

## 7. Conclusion

MLflow, Docker, and Prometheus/Grafana are a practical combination when a team needs transparent experimentation, reproducible packaging, and observable model serving. MLflow should be used to record evidence and manage model lineage; Docker should create a consistent release unit; Prometheus should collect bounded operational metrics; and Grafana should turn those measurements into actionable dashboards and alerts.

This toolchain is recommended for teams that prefer modular components and can operate the required services. It is not sufficient by itself when the project needs full workflow orchestration, automatic cluster scaling, feature-store management, advanced data governance, or built-in drift analysis. In those cases, the team should add focused components or consider a managed MLOps platform. Even then, the central design principle remains the same: every deployed model should be reproducible, identifiable, testable, observable, and reversible.

## References

1. MLflow. *MLflow Tracking*. https://mlflow.org/docs/latest/ml/tracking/ (accessed December 4, 2026).
2. MLflow. *ML Model Registry*. https://mlflow.org/docs/latest/ml/model-registry/ (accessed December 4, 2026).
3. Docker. *What is a container?* https://docs.docker.com/learn/content/what-is-a-container/ (accessed December 4, 2026).
4. Docker. *Base images*. https://docs.docker.com/build/building/base-images/ (accessed December 4, 2026).
5. Prometheus Authors. *Overview*. https://prometheus.io/docs/introduction/overview/ (accessed December 4, 2026).
6. Prometheus Authors. *Metric types*. https://prometheus.io/docs/concepts/metric_types/ (accessed December 4, 2026).
7. Grafana Labs. *Dashboards*. https://grafana.com/docs/grafana/latest/visualizations/dashboards/ (accessed December 4, 2026).

## Disclosure

I used Microsoft Copilot to assist with report structure, language refinement, example code, and reference identification. I reviewed the content and take responsibility for its accuracy and final submission.
