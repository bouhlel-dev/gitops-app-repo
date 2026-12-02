# API documentation

This document describes the HTTP endpoints exposed by the `gitops-demo` FastAPI service.

## GET /

Returns basic information about the running service.

### Example request

```bash
curl http://localhost:8000/
```

### Example response

```json
{
  "service": "gitops-demo",
  "version": "dev",
  "environment": "dev",
  "pod": "gitops-demo-abc123",
  "message": "hello from GitOps"
}
```

### Response headers

| Header | Description |
|---|---|
| `X-App-Version` | Application version or Git commit SHA. |
| `X-Pod` | Name of the Kubernetes pod that handled the request. |

## GET /api/items

Returns a small list of demo items.

### Example request

```bash
curl http://localhost:8000/api/items
```

### Example response

```json
{
  "version": "dev",
  "pod": "gitops-demo-abc123",
  "items": [
    {
      "id": 1,
      "name": "kind"
    },
    {
      "id": 2,
      "name": "argocd"
    },
    {
      "id": 3,
      "name": "rollouts"
    }
  ]
}
```

### Response headers

| Header | Description |
|---|---|
| `X-App-Version` | Application version or Git commit SHA. |
| `X-Pod` | Name of the Kubernetes pod that handled the request. |

## GET /health

Returns the health status of the service. This endpoint is used by Kubernetes probes.

### Example request

```bash
curl http://localhost:8000/health
```

### Example response

```json
{
  "status": "ok",
  "version": "dev",
  "pod": "gitops-demo-abc123"
}
```

## GET /metrics

Returns Prometheus metrics in the Prometheus text exposition format.

### Example request

```bash
curl http://localhost:8000/metrics
```

### Main metrics

| Metric | Description |
|---|---|
| `http_requests_total` | Total number of HTTP requests, labelled by method, path and status. |
| `http_request_duration_seconds` | Histogram of HTTP request durations. |
| `app_build_info` | Build information, including version, environment, pod and fault mode. |

## Fault injection

The service can simulate two kinds of failures through environment configuration:

- HTTP 500 errors.
- Additional response latency.

These faults are applied only to business endpoints. The `/health` endpoint remains healthy so that Kubernetes does not remove the canary pod from the Service before Prometheus can measure its behaviour.
