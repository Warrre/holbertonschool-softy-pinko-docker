FROM python:3.11-slim

WORKDIR /app
COPY ./api.py /app/api.py

RUN pip install --no-cache-dir flask

EXPOSE 5000
CMD ["python", "api.py"]
