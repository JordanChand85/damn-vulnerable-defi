# Base debian build (latest).
FROM mcr.microsoft.com/vscode/devcontainers/base:debian

# Update packages.
RUN apt-get update

# Install pipx
RUN apt-get install -y pipx

# Set the default shell to zsh
ENV SHELL=/usr/bin/zsh

# Running everything under zsh
SHELL ["/usr/bin/zsh", "-c"]

# Dropping privileges
USER vscode

# Install rust
RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y

# Tambahkan PATH agar binary rust, solc-select, dan foundry terbaca
ENV PATH="/home/vscode/.foundry/bin:/home/vscode/.cargo/bin:/home/vscode/.local/bin:${PATH}"

# Install solc-select
RUN pipx install solc-select

# Foundry (baris Node.js dihapus karena bermasalah)
RUN curl -L https://foundry.paradigm.xyz | zsh
RUN foundryup

# Clean up
RUN sudo apt-get autoremove -y && sudo apt-get clean -y
