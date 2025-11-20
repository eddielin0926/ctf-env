FROM mcr.microsoft.com/devcontainers/base:debian

RUN apt-get update && apt-get install -y --no-install-recommends \
    curl wget tmux build-essential python3 python3-pip python3-venv \
    file && rm -rf /var/lib/apt/lists/*

RUN apt-get update && apt-get install -y --no-install-recommends \
    qemu-user-static binfmt-support qemu-user \
    && dpkg --add-architecture i386 \
    && apt-get update \
    && apt-get install -y --no-install-recommends libc6:i386 libstdc++6:i386 \
       libc6-dbg:i386 gcc:i386 g++:i386 gdb-multiarch \
    && rm -rf /var/lib/apt/lists/*

RUN pip install --no-cache-dir --break-system-packages pwntools
