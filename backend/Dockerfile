FROM python:3.12-slim

RUN apt update && apt install -y curl

RUN useradd -r -u 1001 appuser

WORKDIR /app

COPY app.py .

EXPOSE 8080

USER appuser

CMD ["python", "app.py"]
