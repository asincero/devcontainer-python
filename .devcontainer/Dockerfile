FROM debian:bookworm

# Avoid interactive prompts
ENV DEBIAN_FRONTEND=noninteractive

# Update and install basic tooling + Python
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        python3 \
        python3-venv \
        python3-pip \
        git \
        curl \
        ca-certificates \
        sudo \
        nano \
        vim \
        bash-completion \
    && rm -rf /var/lib/apt/lists/*

# Create a non-root user 'tech' with sudo privileges
RUN useradd -m tech -s /bin/bash && \
    echo "tech ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers

# Set workdir
WORKDIR /workspace

# Use 'tech' going forward
USER tech
