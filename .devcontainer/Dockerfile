# Multi-Architecture-Basis: linux/arm64 und linux/amd64
FROM mcr.microsoft.com/devcontainers/base:trixie

ARG TECTONIC_VERSION=0.17.0
ARG BIBER_VERSION=2.20-2
ARG TARGETARCH

USER root

# Biber und benötigte Laufzeitwerkzeuge
RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        "biber=${BIBER_VERSION}" ca-certificates curl fontconfig fonts-dejavu-core \
    && rm -rf /var/lib/apt/lists/*

# Tectonic passend zur Zielarchitektur installieren
RUN set -eu; \
    case "${TARGETARCH}" in \
        amd64) arch=x86_64 ;; \
        arm64) arch=aarch64 ;; \
        *) echo "Nicht unterstützte Architektur: ${TARGETARCH}" >&2; exit 1 ;; \
    esac; \
    tmp="$(mktemp -d)"; \
    curl --fail --show-error --silent --location --retry 3 \
        "https://github.com/tectonic-typesetting/tectonic/releases/download/tectonic%40${TECTONIC_VERSION}/tectonic-${TECTONIC_VERSION}-${arch}-unknown-linux-musl.tar.gz" \
        --output "${tmp}/tectonic.tar.gz"; \
    tar -xzf "${tmp}/tectonic.tar.gz" -C "${tmp}" tectonic; \
    install -m 0755 "${tmp}/tectonic" /usr/local/bin/tectonic; \
    rm -rf "${tmp}"

USER vscode

# Frühe Prüfung: beide Programme müssen ausführbar sein
RUN tectonic --version && biber --version
