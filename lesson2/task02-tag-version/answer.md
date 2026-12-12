**1. фрагмент workflow с metadata-action:**

```
 name: Docker metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/notimur/pipeline-lab
          tags: |
            type=sha
            type=semver,pattern={{version}}
            type=raw,value=latest,enable=${{ github.ref == 'refs/heads/main' }}
```

**2. скриншот списка тегов пакета в GHCR**
![alt text](2.png)

**3. вывод curl localhost:8080 с версией из тега**
![alt text](3.png)