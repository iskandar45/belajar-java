FROM mcr.microsoft.com/devcontainers/java:1-21-bookworm

RUN apt-get update && \
    apt-get install -y \
        git \
        curl \
        wget \
        unzip \
        zip \
        tree \
        vim \
        nano \
        htop && \
    apt-get clean

RUN curl -s "https://get.sdkman.io" | bash

ENV SDKMAN_DIR=/home/vscode/.sdkman

RUN bash -c "source $SDKMAN_DIR/bin/sdkman-init.sh && \
    sdk install maven && \
    sdk install gradle"

ENV PATH="${SDKMAN_DIR}/candidates/maven/current/bin:${SDKMAN_DIR}/candidates/gradle/current/bin:${PATH}"