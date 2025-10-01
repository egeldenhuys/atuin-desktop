FROM mcr.microsoft.com/devcontainers/base:noble

ARG RUST_VERSION=1.90.0
ARG NODE_VERSION=20.18.0
ARG PNPM_VERSION=10.17.1

# Install Tauri dependencies (https://tauri.app/start/prerequisites/)
RUN sudo apt update && \
    sudo apt install -y --no-install-recommends \
    build-essential \
    curl \
    file \
    libayatana-appindicator3-dev \
    librsvg2-dev \
    libssl-dev \
    libwebkit2gtk-4.1-dev \
    libxdo-dev \
    wget \
    && rm -rf /var/lib/apt/lists/*

USER vscode

RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs/ | sh -s -- --default-toolchain=$RUST_VERSION -y
RUN $HOME/.cargo/bin/cargo install fnm
RUN $HOME/.cargo/bin/fnm install $NODE_VERSION

RUN wget -qO- https://get.pnpm.io/install.sh | ENV="$HOME/.bashrc" SHELL="$(which bash)" bash -
RUN echo 'eval "$(fnm env --use-on-cd --shell bash)"' >> $HOME/.bashrc

# Fix for https://github.com/pnpm/pnpm/issues/7243 to be able to run `pnpm install` without a GitHub SSH key
RUN git config --global url."https://github.com/atuinsh/ts-tiny-activerecord.git".insteadOf git@github.com:atuinsh/ts-tiny-activerecord.git
