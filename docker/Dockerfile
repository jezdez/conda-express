# Wolfi because conda needs glibc and a shell. Some package scripts need bash, and
# GitHub's JavaScript actions need libstdc++ when this is a job container.
# Pin by digest for reproducible builds (update via Renovate/Dependabot)
FROM cgr.dev/chainguard/wolfi-base:latest@sha256:0832f44406b8c9adac5783a829e2cae1daa7a7f32f56e61135f13151995385fc
ARG TARGETARCH
# Pre-create ~/.conda/express owned by nonroot so Docker named volumes inherit
# correct ownership instead of defaulting to root.
RUN apk add --no-cache bash libstdc++ \
    && install -d -o nonroot -g nonroot /home/nonroot/.conda /home/nonroot/.conda/express
COPY cx-linux-${TARGETARCH} /usr/local/bin/cx
ENV HOME=/home/nonroot
USER 65532
WORKDIR /home/nonroot
ENTRYPOINT ["/usr/local/bin/cx"]
