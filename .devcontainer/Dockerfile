FROM mcr.microsoft.com/devcontainers/base:debian

RUN apt-get update && apt-get install -y --no-install-recommends \
    curl wget tmux build-essential python3 python3-pip python3-venv \
    file sshpass gdb-multiarch \
    qemu-user-static qemu-user binfmt-support \
    && rm -rf /var/lib/apt/lists/*

RUN dpkg --add-architecture i386 \
    && apt-get update \
    && apt-get install -y --no-install-recommends \
        libc6:i386 libstdc++6:i386 libc6-dbg:i386 \
        binutils:i386 gcc-multilib \
    && rm -rf /var/lib/apt/lists/*

RUN for x in as ld objcopy objdump readelf nm strip; do \
        if [ -x /usr/bin/i686-linux-gnu-$x ]; then \
            ln -sf /usr/bin/i686-linux-gnu-$x /usr/local/bin/i386-linux-gnu-$x; \
        elif [ -x /usr/bin/$x ]; then \
            ln -sf /usr/bin/$x /usr/local/bin/i386-linux-gnu-$x; \
        fi; \
    done

RUN pip install --no-cache-dir --break-system-packages pwntools
RUN mkdir -p /home/vscode/.config/pwntools/templates
COPY .devcontainer/pwnup.mako \
     /home/vscode/.config/pwntools/templates/pwnup.mako
RUN chown -R vscode:vscode /home/vscode/.config

RUN su vscode -c "curl -fsSL https://gef.blah.cat/sh | bash"
