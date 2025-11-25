FROM mcr.microsoft.com/devcontainers/python:0-3.11

# Install common system packages
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
       git \
       wget \
       curl \
       build-essential \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Do not install project Python dependencies at image build time to save bandwidth.
# The workspace will be mounted at runtime and the devcontainer `postCreateCommand`
# will create a venv inside the workspace where you can install packages manually
# when you have sufficient bandwidth.

WORKDIR /workspace
