# Debian because conda needs a shell to install Python packages and run commands.
# Pin by digest for reproducible builds (update via Renovate/Dependabot)
FROM debian:trixie-slim@sha256:faa19aad47c2bab02ff384beff2e98af8a452d6a089015a639b502e123d48979
ARG TARGETARCH
# Pre-create ~/.conda/express owned by nonroot so Docker named volumes inherit
# correct ownership instead of defaulting to root.
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates \
    && rm -rf /var/lib/apt/lists/* \
    && groupadd --gid 65532 nonroot \
    && useradd --uid 65532 --gid nonroot --create-home nonroot \
    && install -d -o nonroot -g nonroot /home/nonroot/.conda /home/nonroot/.conda/express
COPY cx-linux-${TARGETARCH} /usr/local/bin/cx
ENV HOME=/home/nonroot SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt
USER 65532
WORKDIR /home/nonroot
ENTRYPOINT ["/usr/local/bin/cx"]
