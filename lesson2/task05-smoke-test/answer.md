**1. фрагмент workflow с джобой smoke:**
```
  smoke:
    needs: docker
    runs-on: ubuntu-latest
    steps:
      - name: Login to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Pull image
        env:
          IMAGE: ghcr.io/notimur/pipeline-lab
        run: |
          IMAGE_TAG="sha-$(echo "$GITHUB_SHA" | cut -c1-7)"
          docker pull "$IMAGE:$IMAGE_TAG"
          echo "IMAGE_REF=$IMAGE:$IMAGE_TAG" >> "$GITHUB_ENV"

      - name: Run container
        run: |
          docker run -d \
            --name smoke-app \
            -p 8000:8000 \
            "$IMAGE_REF"

      - name: Check health endpoint
        run: |
          healthy=0

          for attempt in $(seq 1 15); do
            if code=$(curl -sS -o /tmp/health.json \
              -w "%{http_code}" \
              --connect-timeout 2 \
              http://localhost:8000/health); then

              if [ "$code" = "200" ]; then
                echo "Health response:"
                cat /tmp/health.json
                healthy=1
                break
              fi

              echo "HTTP $code, попытка $attempt из 15"
            fi

            sleep 2
          done

          if [ "$healthy" -ne 1 ]; then
            echo "Health check failed"
            docker logs smoke-app
            exit 1
          fi

      - name: Check application version
        run: |
          if [[ "$GITHUB_REF_TYPE" == "tag" ]]; then
            EXPECTED_VERSION="${GITHUB_REF_NAME#v}"
          else
            EXPECTED_VERSION="$GITHUB_SHA"
          fi

          RESPONSE=$(curl -fsS http://localhost:8000/)
          echo "Application response: $RESPONSE"

          if ! grep -Fq "$EXPECTED_VERSION" <<< "$RESPONSE"; then
            echo "Wrong application version"
            exit 1
          fi

          echo "Version check passed: $EXPECTED_VERSION"
```

2. Скриншот упавшенго прогона со сломанным эндпоинтом:
![alt text](1.png)

Скриншот финального зеленого прогона:
![alt text](2.png)