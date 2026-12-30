FROM python:3.11-slim
RUN pip install --no-cache-dir mlflow==3.19.0 gunicorn
COPY mlflow.db /app/mlflow.db
ENV _MLFLOW_SERVER_FILE_STORE=sqlite:////app/mlflow.db
ENV _MLFLOW_SERVER_ARTIFACT_ROOT=/app/artifacts
ENV MLFLOW_SERVER_ALLOWED_HOSTS=*
ENV MLFLOW_SERVER_CORS_ALLOWED_ORIGINS=*
CMD ["sh", "-c", "mlflow db upgrade sqlite:////app/mlflow.db && exec gunicorn -w 1 -t 120 -b 0.0.0.0:${PORT:-10000} mlflow.server:app"]
