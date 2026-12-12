**1. вывод jf rt docker-promote и список файлов release-репозитория;**

jf rt docker-promote
![alt text](1.png)

список файлов release-репозитория
![alt text](2.png)

**2. обновлённый docker-compose.deploy.yml;**

```
services:
  app:
    image: localhost:8081/docker-release-local/pipeline-lab:0.1.0
    container_name: demo-app
    ports:
      - "8080:8000"
    restart: unless-stopped
```

**3. Чем promotion отличается от простого docker push сразу в release? Что мы выигрываем?**
С помощью promotion мы загружаем сначала в staging проверяем его и после этого копируем в release. Благодаря этому в прод попадает уже проверенный образ, без повторных сборок, а staging сохраняет свою копию.