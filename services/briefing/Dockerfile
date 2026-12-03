FROM python:3.12-slim-trixie AS build

RUN python -m venv /opt/venv
COPY requirements.txt .
RUN /opt/venv/bin/pip install --no-cache-dir -r requirements.txt

FROM python:3.12-slim-trixie

WORKDIR /app

RUN groupadd --system --gid 10001 briefing \
    && useradd --system --uid 10001 --gid 10001 --no-create-home --shell /usr/sbin/nologin briefing

COPY --from=build /opt/venv /opt/venv
ENV PATH=/opt/venv/bin:$PATH

COPY app/ ./app/

# App files stay root-owned; only the cache and publish dirs are writable.
RUN mkdir -p /data/cache /data/published \
    && chown 10001:10001 /data/cache /data/published

USER 10001:10001

EXPOSE 8420

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8420"]
