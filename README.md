# EduChat — Local Multimodal AI Assistant
# ---------------------------------------
# This project provides a local, privacy-focused multimodal AI chat system.
# It supports text, images, audio, and PDF interaction using local models
# or optional cloud APIs.

EduChat is a lightweight multimodal AI assistant designed to run fully on a local machine.  
It provides a unified chat interface with support for text, images, audio, and PDF documents.


# Features
# --------

# 1. Local Model Execution
#    Uses Ollama to run local LLMs, image models, and embedding models.

# 2. Multimodal Chat Interface
#    - Text chat
#    - Image upload and analysis
#    - PDF upload and querying
#    - Audio-to-text conversion

# 3. Optional Cloud Integration
#    Can switch between local models and cloud APIs when needed.

# 4. PDF Knowledge Chatting
#    Uses local vector embeddings to enable question-answering over PDFs.

# 5. Docker-Based Deployment
#    Easy setup through Docker Compose on Windows, Linux, or macOS.

# 6. Local Chat History
#    Stores conversations locally using a lightweight database.


# Installation Guide
# -------------------

# Method 1: Docker Compose (Recommended)
# --------------------------------------

# Step 1: Edit docker-compose.yml and set your model directory path.
# Step 2:
#     docker compose up
# Step 3: Open the application:
#     http://0.0.0.0:8501
# Step 4: Pull models through Ollama using:
#     /pull MODEL_NAME
# Required models:
#     - A text model
#     - An image-understanding model
#     - An embedding model for PDFs


# Method 2: Windows Native Installation
# -------------------------------------

# 1. Install Ollama Desktop
# 2. Use the alternate Docker Compose file provided
# 3. Update base URL in config.yaml
# 4. Run:
#       docker compose up
# 5. Open:
#       http://0.0.0.0:8501


# Method 3: Manual Python Installation
# ------------------------------------

# Requirements:
# - Python 3.10+
# - Ollama installed

# Commands:
#     pip install --upgrade pip
#     pip install -r requirements.txt

# Initialize database:
#     python database_operations.py

# Run application:
#     streamlit run main.py

# Pull any required models:
#     /pull MODEL_NAME


# Project Structure
# -----------------
# Example directory layout:

# EduChat/
#   main.py
#   config.yaml
#   database_operations.py
#   handlers/
#   static/
#   templates/
#   models/
#   requirements.txt


# How EduChat Works
# ------------------

# 1. Local Models:
#    Ollama handles text models, image models, and embeddings.

# 2. Vector Store:
#    PDF embeddings stored locally for efficient search and Q&A.

# 3. UI Layer:
#    Streamlit provides the chat interface.

# 4. Modular Handlers:
#    Handles audio input, PDF processing, model routing, and chat memory.


# Planned Improvements
# --------------------
# - Image generation model support
# - Authentication system
# - Theme customization
# - Backend/Frontend separation
# - Support for additional model providers