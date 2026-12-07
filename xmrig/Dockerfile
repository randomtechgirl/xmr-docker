FROM ubuntu:latest AS dl
ARG SHA256=1357440946eff0ee02042473c2da96b0543f88ba4e45d9abde62ec7eb428ccdb
RUN apt-get update && apt-get install -y --no-install-recommends curl ca-certificates \
        && curl -fsSLO https://github.com/xmrig/xmrig/releases/download/v6.27.0/xmrig-6.27.0-linux-static-x64.tar.gz \
        && tar xzf xmrig-6.27.0-linux-static-x64.tar.gz \
        && echo "${SHA256}  xmrig-6.27.0-linux-static-x64.tar.gz" | sha256sum -c - \
        && mv xmrig-*/xmrig /xmrig

FROM ubuntu:latest
COPY --from=dl /xmrig /usr/local/bin/xmrig
RUN useradd -r -s /usr/sbin/nologin miner
USER miner
ENTRYPOINT ["xmrig"]