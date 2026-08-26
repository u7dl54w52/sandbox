# Golang Microservices Notes

## Resilience Patterns

- **Timeouts**: Always set client timeouts to avoid cascading failures.
- **Retries**: Use exponential backoff with jitter; avoid retry storms.
- **Circuit Breaker**: Trip after repeated failures; half-open state for recovery.

## Observability

- Structured logging with `slog` (Go 1.21+).
- Metrics via Prometheus; RED method (Rate, Errors, Duration).
- Distributed tracing with OpenTelemetry.

## Concurrency

- Prefer worker pools over unbounded goroutines.
- Use `errgroup` for fan-out/fan-in.

## Configuration

- Load from environment variables; use `envconfig` or `viper`.
- Separate config from code.

## Testing

- Use `httptest` for handlers.
- `testcontainers` for integration tests.
