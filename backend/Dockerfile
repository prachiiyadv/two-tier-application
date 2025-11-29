# Use lightweight Alpine Python image
FROM python:3.10-alpine

# Set working directory inside container
WORKDIR /app

# Copy requirements and install Flask
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy backend code
COPY app.py .

# Expose the port backend will run on
EXPOSE 5000

# Run the backend app
CMD ["python", "app.py"]

