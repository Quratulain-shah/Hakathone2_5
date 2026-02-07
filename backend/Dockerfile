FROM python:3.11-slim as base

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    gcc \
    postgresql-client \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements file
COPY requirements.txt .

# Install dependencies
RUN pip install --no-cache-dir -r requirements.txt


FROM base as backend
# Copy application code
COPY . .

# Expose port
EXPOSE 8000

# Run the main application
CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8000"]


FROM base as recurring-consumer
# Copy application code
COPY . .

# Run the recurring task consumer service
CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8001", "--workers", "1"]


FROM base as notification-service
# Copy application code
COPY . .

# Run the notification service (part of main app but could be separate)
CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8002", "--workers", "1"]