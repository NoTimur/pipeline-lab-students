# ВНИМАНИЕ: базовый образ устарел специально — на занятии Trivy покажет,
# чем это грозит, и мы починим его вместе с преподавателем (занятие 1, шаг 4).
FROM python:3.15.3-slim-trixie

WORKDIR /app

RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get upgrade -y --no-install-recommends \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt \
    && pip install --no-cache-dir --upgrade "setuptools==78.1.1"

COPY . .

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

EXPOSE 8000

CMD ["python", "-m", "flask", "--app", "app", "run", "--host", "0.0.0.0", "--port", "8000"]
