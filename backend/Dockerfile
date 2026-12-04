FROM python:3.14-slim

RUN apt-get update && apt-get install -y git \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

RUN git clone https://github.com/moha0230/Lezione6-WebApi.git /tmp/banking

RUN cp -r /tmp/banking/backend/. /app/

RUN pip install --no-cache-dir -r requirements.txt "fastapi[standard]"

EXPOSE 8000

CMD ["fastapi", "run", "main.py", "--host", "0.0.0.0", "--port", "8000", "--root-path", "/api"]