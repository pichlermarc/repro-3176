# Reproducer for https://github.com/open-telemetry/opentelemetry-js-contrib/issues/3176

How to run:
- `npm ci`
- `npm run start:jaeger` (requires docker, docker-compose)
- `npm run start`

Open http://localhost:16686 and verify that spans are received from the application