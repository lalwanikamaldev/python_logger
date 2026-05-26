# AIXP Observability

A Python observability library for structured JSON logging, context propagation, PHI-safe log scrubbing, pluggable exporters, and optional OpenTelemetry integration.

```python
from aixp_observability import init_observability, get_logger, set_context

init_observability()
set_context(claim_id="CLM123", execution_id="EXE456")

logger = get_logger(__name__)
logger.info("Claim processing started", member_email="patient@example.com")
logger.event("claim.completed", duration_ms=200)
```

## Features

- Structured JSON logs through Python `logging`
- Context propagation with `contextvars`
- PHI scrubbing for messages, context, and extra fields
- Runtime log-level updates
- Pluggable synchronous exporters
- Optional OpenTelemetry bootstrap
- FastAPI middleware helper

## Configuration

Configuration can come from defaults, YAML, environment variables, or runtime overrides.

```yaml
logging:
  level: INFO
  output: stdout

telemetry:
  enabled: true
  endpoint: http://otel-collector:4317

security:
  phi_scrubbing_enabled: true
```

Environment variables use the `AIXP_OBS_` prefix, for example:

- `AIXP_OBS_LOG_LEVEL=DEBUG`
- `AIXP_OBS_SERVICE_NAME=claims-api`
- `AIXP_OBS_TELEMETRY_ENABLED=true`
- `AIXP_OBS_OTEL_ENDPOINT=http://localhost:4317`
