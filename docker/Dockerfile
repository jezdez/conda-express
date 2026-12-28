# conda needs glibc and a shell. Some package scripts need bash, and GitHub's
# JavaScript actions need libstdc++ when this is a job container.
# Stay on AlmaLinux 9: 10 needs an x86-64-v3 processor.
# Pin by digest for reproducible builds (update via Renovate/Dependabot)
FROM almalinux:9@sha256:02df05719ef287ebd0df0a1eedb9172a00bd70703aed7b25660e426b8e0d6047 AS rootfs
RUN dnf install -y --installroot /rootfs --releasever 9 --nodocs --setopt install_weak_deps=False \
        almalinux-release bash ca-certificates coreutils-single glibc-minimal-langpack libstdc++ \
    && dnf clean all --installroot /rootfs \
    && rm -rf /rootfs/var/cache/* /rootfs/var/log/* \
    && groupadd --root /rootfs --gid 65532 nonroot \
    && useradd --root /rootfs --uid 65532 --gid nonroot --create-home nonroot \
    && install -d -o 65532 -g 65532 /rootfs/home/nonroot/.conda /rootfs/home/nonroot/.conda/express

# ~/.conda/express exists and belongs to nonroot so Docker named volumes inherit
# correct ownership instead of defaulting to root.
FROM scratch
ARG TARGETARCH
COPY --from=rootfs /rootfs /
COPY cx-linux-${TARGETARCH} /usr/local/bin/cx
ENV HOME=/home/nonroot SSL_CERT_FILE=/etc/pki/tls/certs/ca-bundle.crt
USER 65532
WORKDIR /home/nonroot
ENTRYPOINT ["/usr/local/bin/cx"]
