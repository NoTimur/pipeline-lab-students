Итоговый ci.yml:

```
name: ci

on:
  push:
    branches: [main]

permissions:
  contents: read
  packages: write

jobs:
  lint-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: "pip"
          cache-dependency-path: app/requirements-dev.txt

      - run: pip install -r app/requirements-dev.txt

      - run: ruff check app

      - run: pytest app/tests -v

  docker:
    needs: lint-test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build image
        uses: docker/build-push-action@v6
        with:
          context: app
          push: false
          load: true
          build-args: |
            APP_VERSION=${{ github.sha }}
          tags: |
            ghcr.io/notimur/pipeline-lab:${{ github.sha }}
            ghcr.io/notimur/pipeline-lab:latest
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Scan image with Trivy
        uses: aquasecurity/trivy-action@v0.36.0
        with:
          image-ref: ghcr.io/notimur/pipeline-lab:${{ github.sha }}
          severity: CRITICAL
          exit-code: "1"

      - name: Login to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Push image
        run: |
          docker push ghcr.io/notimur/pipeline-lab:${{ github.sha }}
          docker push ghcr.io/notimur/pipeline-lab:latest
```

Первое время:
![alt text](1.png)

Второе время:
![alt text](2.png)

**Ответ на вопрос:**
Второй прогон быстрее, так как кэширование позволяет повторно использовать установленные зависимости и docker слои, поэтому время на сборку тратится меньше.