---
name: docker-compose-sut
description: Start, smoke-test, and stop the containerized HardPoint SUT.
---

# Docker Compose SUT Workflow

```sh
docker compose up -d --build --wait --wait-timeout 180
curl --fail --silent http://localhost:5168/ | grep -q "Products"
curl --fail --silent http://localhost:5044/ | grep -q "Hello world"
docker compose down
```

Preserve service names `productapi` and `webapp`, ports `5044` and `5168`, and the named SQLite volume.
