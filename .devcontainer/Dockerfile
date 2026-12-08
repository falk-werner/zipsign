FROM ubuntu:26.04

ENV DEBIAN_FRONTEND=noninteractive
RUN apt update && apt install -y --no-install-recommends \
    locales \
    ca-certificates \
    git \
    openssh-client \
    gnupg2 \
    build-essential \
    pkg-config \
    rustc \
    cargo \
    rust-clippy \
    rustfmt \
    rust-src \
    libssl-dev \
    openssl \
    zip \
    unzip \
    bats
