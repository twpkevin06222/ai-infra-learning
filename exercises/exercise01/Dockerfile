# Simple test Dockerfile
FROM python:3.11-slim

# Set working directory
WORKDIR /app

# Copy verification script
COPY verify_python.py .

# Install packages
RUN pip install --no-cache-dir \
    torch --index-url https://download.pytorch.org/whl/cpu

RUN pip install --no-cache-dir \
    numpy pandas scikit-learn

# Run verification
CMD ["python", "verify_python.py"]
