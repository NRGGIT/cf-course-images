FROM docker.io/library/rust:1.98.1-bookworm
RUN apt-get update \
 && apt-get install -y --no-install-recommends protobuf-compiler libprotobuf-dev cmake clang pkg-config \
 && rm -rf /var/lib/apt/lists/*
WORKDIR /src
ENV CARGO_INCREMENTAL=0 \
    CARGO_NET_GIT_FETCH_WITH_CLI=true
COPY . .
RUN cargo build --release --locked -p grants-server \
 && rm -rf apps crates Cargo.toml Cargo.lock rust-toolchain.toml Dockerfile target/release/grants-server
