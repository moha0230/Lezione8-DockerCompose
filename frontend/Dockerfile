FROM node:22-slim

RUN apt-get update && apt-get install -y git \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

RUN git clone https://github.com/moha0230/Lezione6-WebApi.git /tmp/banking

RUN cp -r /tmp/banking/frontend/. /app/

RUN sed -i 's|http://127.0.0.1:8000|/api|g' src/app/core/services/bank.services.ts

RUN npm ci

EXPOSE 4200

CMD ["npm", "start", "--", "--host", "0.0.0.0"]