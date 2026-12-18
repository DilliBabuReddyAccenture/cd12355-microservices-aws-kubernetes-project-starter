# Use Python 3.10 to match the development environment
FROM python:3.10-slim

# Configure Python for containerized execution
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

# Set the application working directory
WORKDIR /app

# Copy and install Python dependencies
COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

# Copy application source files
COPY . .

# Document the application port
EXPOSE 5153

# Start the Flask analytics application
CMD ["python", "app.py"]
