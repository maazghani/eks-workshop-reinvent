FROM mcr.microsoft.com/devcontainers/base:debian-12

ARG TARGETARCH

RUN apt-get update && export DEBIAN_FRONTEND=noninteractive \
    && apt-get install -y --no-install-recommends \
        curl unzip jq less groff ca-certificates bash-completion \
    && rm -rf /var/lib/apt/lists/*

# AWS CLI v2
RUN case "${TARGETARCH:-amd64}" in arm64) A=aarch64;; *) A=x86_64;; esac \
    && curl -fsSL "https://awscli.amazonaws.com/awscli-exe-linux-${A}.zip" -o /tmp/awscliv2.zip \
    && unzip -q /tmp/awscliv2.zip -d /tmp \
    && /tmp/aws/install \
    && rm -rf /tmp/aws /tmp/awscliv2.zip

# kubectl
RUN ARCH="${TARGETARCH:-amd64}" \
    && V="$(curl -fsSL https://dl.k8s.io/release/stable.txt)" \
    && curl -fsSL "https://dl.k8s.io/release/${V}/bin/linux/${ARCH}/kubectl" -o /usr/local/bin/kubectl \
    && chmod +x /usr/local/bin/kubectl

# eksctl
RUN ARCH="${TARGETARCH:-amd64}" \
    && curl -fsSL "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_Linux_${ARCH}.tar.gz" | tar -xz -C /usr/local/bin eksctl

# Helm
RUN curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Check the installed tools as the devcontainer user before publishing.
RUN runuser -u vscode -- sh -ec 'aws --version && kubectl version --client && eksctl version && helm version --short'
