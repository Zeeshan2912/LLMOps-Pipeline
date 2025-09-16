# Running the LLMOps Pipeline in Cursor AI (steps & expected outputs)

These instructions are generic and assume Cursor AI can run a Docker container (or build from a repo).

1) Create a Git repo and push project. (Optional: upload zipped project to Cursor AI file storage)
2) In Cursor AI, configure a build to use the provided `deployment/dockerfile`.
   - Set environment variables:
     - `MLFLOW_TRACKING_URI` -> pointing to your MLflow server (or start mlflow locally)
     - `MODEL_REGISTRY` -> mlflow or S3/ECR location
     - `HF_TOKEN` -> (if using Hugging Face private models)
   - Optional secrets: AWS credentials for ECR/EKS/SageMaker.
3) Build & Run container. Expected logs:
   - On startup: `Starting model server...` and `Prometheus metrics available at /metrics`
   - Health endpoints: `GET /health` returns `{"status":"ok"}` (200)
4) Test inference:
   - `POST /predict` with JSON `{"input": "Hello world"}` returns `{"output": "<model response>"}` within a few seconds.
   - MLflow: confirm experiment run and metrics appear in MLflow UI.
5) Deploy to Kubernetes (Cursor AI may provide k8s cluster):
   - Apply `deployment/k8s_deployment.yaml`.
   - Expected: Pod becomes `Running`, readiness `True`, HPA scales based on CPU.
6) CI/CD:
   - Push to GitHub; GitHub Actions workflow will run: lint -> tests -> build -> push image -> deploy.

Expected artifacts:
- Docker image tag: `ghcr.io/<org>/llmops-pipeline:<sha>`
- MLflow run visible with parameters/metrics and logged model in registry.
- Kubernetes service exposing inference endpoint (ClusterIP/LoadBalancer).

Notes:
- Replace placeholders for registry, cluster, and MLflow URIs with your environment details.
- For SageMaker deployment, use the provided `scripts/sagemaker_deploy.sh` as a template to create a Model and Endpoint.
