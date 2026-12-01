# Rust 1.31 on a supported Debian. The original rust:1.31-slim image is Debian 9,
# which can no longer be built (its archive is signed with an expired key), so the
# 1.31.1 toolchain is installed with rustup instead.
FROM        --platform=$TARGETOS/$TARGETARCH debian:bookworm-slim

LABEL       author="Ethan Coward" maintainer="ethan.coward@icloud.com"

ENV         RUSTUP_HOME=/usr/local/rustup \
            PATH=/usr/local/cargo/bin:$PATH

RUN         apt update \
                && apt -y install ca-certificates gcc libc6-dev git dnsutils curl iproute2 ffmpeg tini pkg-config \
                && curl -sSf https://sh.rustup.rs | CARGO_HOME=/usr/local/cargo sh -s -- -y --no-modify-path --profile minimal --default-toolchain 1.31.1 \
                && chmod -R a+rX /usr/local/rustup /usr/local/cargo \
                && useradd -m -d /home/container container

USER        container
ENV         USER=container HOME=/home/container CARGO_HOME=/home/container/.cargo
WORKDIR     /home/container

STOPSIGNAL SIGINT

COPY        --chown=container:container ./../entrypoint.sh /entrypoint.sh
RUN         chmod +x /entrypoint.sh
ENTRYPOINT    ["/usr/bin/tini", "-g", "--"]
CMD         ["/entrypoint.sh"]
