# scaffold-check-fawkes-path

Scaffold check for the golden path

## Development

### Prerequisites

- Python 3.12+
- Docker
- kubectl

### Local Development

```bash
# Install dependencies
pip install -r requirements.txt

# Run locally
uvicorn app.main:app --reload --port 

# Run tests
pytest tests/ -v

# Lint
black app/ tests/
flake8 app/ tests/
```

### API Documentation

Once running, visit:

- Swagger UI: http://localhost:/docs
- ReDoc: http://localhost:/redoc

## Deployment

This service is deployed via GitOps using ArgoCD. Push to main branch to trigger deployment.

```bash
# Check deployment status
argocd app get scaffold-check-fawkes-path

# Manual sync
argocd app sync scaffold-check-fawkes-path
```

## Monitoring

- Metrics: https://grafana.fawkes.idp/d/scaffold-check-fawkes-path
- Logs: https://opensearch.fawkes.idp
- Traces: https://grafana.fawkes.idp/explore?ds=tempo
