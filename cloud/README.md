# Cloud Deployment Utilities

Deployment configurations and storage helpers for hosting the Synaura research backend on Google Cloud Run:

- `cloudbuild.yaml` — Google Cloud Build CI/CD pipeline definition.
- `cloudrun_deploy.sh` — Cloud Run deployment script.
- `gcs_client.py` — Google Cloud Storage artifact loader.
- `upload_faiss_to_gcs.py` / `upload_weights_to_gcs.py` — Scripts for uploading FAISS indices and model checkpoints to GCS.
