# ===============================
# Base Image
# ===============================
FROM mcr.microsoft.com/devcontainers/python:3.12-bookworm

# ===============================
# Environment Variables
# ===============================
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_NO_CACHE_DIR=1 \
    DEBIAN_FRONTEND=noninteractive

# ===============================
# System Dependencies (AI / Build)
# ===============================
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    gcc \
    g++ \
    make \
    cmake \
    git \
    curl \
    wget \
    unzip \
    ffmpeg \
    libsm6 \
    libxext6 \
    libgl1 \
    poppler-utils \
    tesseract-ocr \
    tesseract-ocr-eng \
    ca-certificates \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# ===============================
# Upgrade Core Python Tooling
# ===============================
RUN python -m pip install --upgrade \
    pip \
    setuptools \
    wheel

# ===============================
# Install Python Dependencies
# (layer cached for fast rebuilds)
# ===============================
COPY requirements.txt /tmp/requirements.txt

RUN pip install --no-cache-dir -r /tmp/requirements.txt \
    && rm -rf /tmp/requirements.txt

# ===============================
# Optional: Pre-install Common AI Stack
# (comment out if not needed)
# ===============================
# RUN pip install --no-cache-dir \
#     numpy \
#     pandas \
#     scipy \
#     scikit-learn \
#     matplotlib \
#     seaborn \
#     jupyterlab \
#     torch \
#     transformers \
#     sentence-transformers \
#     langchain \
#     chromadb \
#     faiss-cpu

# ===============================
# Workspace Setup
# ===============================
WORKDIR /workspace

# ===============================
# Non-root Permissions Fix
# ===============================
RUN chown -R vscode:vscode /workspace

# ===============================
# Default Command
# ===============================
CMD ["python"]
