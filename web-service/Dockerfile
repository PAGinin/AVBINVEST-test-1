FROM python:3.10-alpine

RUN apk add --no-cache curl

WORKDIR /app

COPY app.py /app/
RUN pip install --no-cache-dir flask

CMD ["python", "app.py"]