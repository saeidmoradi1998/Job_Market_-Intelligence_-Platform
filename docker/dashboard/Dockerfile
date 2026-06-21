FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

WORKDIR /app

RUN addgroup --system app && adduser --system --ingroup app app

COPY pyproject.toml README.md ./
COPY src ./src
COPY dashboard ./dashboard

RUN python -m pip install --upgrade pip && python -m pip install . \
    && chown -R app:app /app

USER app
WORKDIR /app/dashboard

EXPOSE 8501

CMD ["python", "-m", "http.server", "8501", "--bind", "0.0.0.0"]
