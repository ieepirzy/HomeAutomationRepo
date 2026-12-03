FROM python:3.12-slim-trixie AS build

RUN python -m venv /opt/venv
COPY requirements.txt .
RUN /opt/venv/bin/pip install --no-cache-dir -r requirements.txt

FROM python:3.12-slim-trixie

WORKDIR /app

RUN groupadd --system --gid 10001 gateway \
    && useradd --system --uid 10001 --gid 10001 --no-create-home --shell /usr/sbin/nologin gateway

COPY --from=build /opt/venv /opt/venv
ENV PATH=/opt/venv/bin:$PATH

COPY app/ ./app/

USER 10001:10001

EXPOSE 8422

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8422"]
