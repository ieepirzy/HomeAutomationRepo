FROM python:3.12-slim-trixie AS build

RUN python -m venv /opt/venv
COPY requirements.txt .
RUN /opt/venv/bin/pip install --no-cache-dir -r requirements.txt

FROM python:3.12-slim-trixie

WORKDIR /app

RUN groupadd --system --gid 10001 mira-home \
    && useradd --system --uid 10001 --gid 10001 --no-create-home --shell /usr/sbin/nologin mira-home

COPY --from=build /opt/venv /opt/venv
ENV PATH=/opt/venv/bin:$PATH

COPY app/ ./app/

USER 10001:10001

EXPOSE 8423

CMD ["uvicorn", "app.server:app", "--host", "0.0.0.0", "--port", "8423"]
