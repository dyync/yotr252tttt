# 1. Use NVIDIA's official CUDA runtime as the base
# This version matches your 12.x driver and includes Python 3.11/3.12
FROM nvidia/cuda:12.4.1-runtime-ubuntu22.04

# 2. Install Python and system dependencies
RUN apt-get update && apt-get install -y \
    python3.12 \
    python3-pip \
    git \
    git-lfs \
    libglib2.0-0 \
    libsm6 \
    libxext6 \
    libxrender-dev \
    libgl1-mesa-glx \
    wget && \
    git lfs install && \
    rm -rf /var/lib/apt/lists/*

# Set python3 as the default python
RUN ln -s /usr/bin/python3.12 /usr/bin/python

WORKDIR /usr/src/app

# 3. Handle requirements
COPY requirements.txt .
# Ensure we install the CUDA-aware version of torch
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 1376

CMD ["python", "app.py"]