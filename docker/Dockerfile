ARG TRIMAL_VERSION=1.5.1
ARG TRIMAL_SOURCE_SHA256=58751054861b152e92214ff8c01a132071230614e8e777a7c9280d03648cde3b
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

FROM debian:12-slim AS builder

ARG TRIMAL_VERSION
ARG TRIMAL_SOURCE_SHA256
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        g++ \
        make \
        tar \
    ; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build/trimal

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://github.com/inab/trimal/archive/refs/tags/v${TRIMAL_VERSION}.tar.gz" \
      -o trimal.tar.gz; \
    echo "${TRIMAL_SOURCE_SHA256}  trimal.tar.gz" | sha256sum -c -; \
    tar -xzf trimal.tar.gz --strip-components=1; \
    make -C source -f makefile clean; \
    make -C source -f makefile -j1; \
    install -D -m 0755 source/trimal /opt/trimal/bin/trimal; \
    install -D -m 0755 source/readal /opt/trimal/bin/readal; \
    install -D -m 0755 source/statal /opt/trimal/bin/statal; \
    mkdir -p /opt/trimal/share/doc/trimal; \
    cp -a README.md LICENSE AUTHORS CHANGELOG docs dataset /opt/trimal/share/doc/trimal/; \
    printf "%s\n" "${TRIMAL_VERSION}" > /opt/trimal/share/doc/trimal/VERSION; \
    /opt/trimal/bin/trimal --version 2>&1 | grep -F "trimAl v1.5.rev1 build[2025-11-25]" >/dev/null; \
    /opt/trimal/bin/readal --version 2>&1 | grep -F "readAl v1.5.rev1 build[2025-11-25]" >/dev/null; \
    /opt/trimal/bin/statal --version 2>&1 | grep -F "statAl v1.5.rev1 build[2025-11-25]" >/dev/null

RUN set -eux; \
    tmp=/tmp/taf-trimal-build-check; \
    rm -rf "$tmp"; \
    mkdir -p "$tmp"; \
    cp /opt/trimal/share/doc/trimal/dataset/example.004.AA.fasta "$tmp/in.fa"; \
    /opt/trimal/bin/trimal -in "$tmp/in.fa" -out "$tmp/auto.fa" -automated1 -htmlout "$tmp/report.html"; \
    test -s "$tmp/auto.fa"; \
    test -s "$tmp/report.html"; \
    /opt/trimal/bin/trimal -in "$tmp/in.fa" -out "$tmp/nogaps.fa" -nogaps; \
    test -s "$tmp/nogaps.fa"; \
    /opt/trimal/bin/readal -in "$tmp/in.fa" -out "$tmp/converted.phy" -phylip; \
    test -s "$tmp/converted.phy"; \
    /opt/trimal/bin/statal -in "$tmp/in.fa" -sgt > "$tmp/gap.tsv"; \
    test -s "$tmp/gap.tsv"; \
    cp /opt/trimal/share/doc/trimal/dataset/example.091.AA.strNOG.ENOG411BWBU.fasta "$tmp/aa.fa"; \
    cp /opt/trimal/share/doc/trimal/dataset/example.091.AA.strNOG.ENOG411BWBU.codon.fa "$tmp/codon.fa"; \
    /opt/trimal/bin/trimal -in "$tmp/aa.fa" -backtrans "$tmp/codon.fa" -out "$tmp/backtrans.fa" -automated1; \
    test -s "$tmp/backtrans.fa"; \
    rm -rf "$tmp"

FROM debian:12-slim

ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        bash \
        ca-certificates \
        libgcc-s1 \
        libstdc++6 \
    ; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/trimal /opt/trimal

RUN set -eux; \
    ln -s /opt/trimal/bin/trimal /usr/local/bin/trimal; \
    ln -s /opt/trimal/bin/readal /usr/local/bin/readal; \
    ln -s /opt/trimal/bin/statal /usr/local/bin/statal; \
    trimal --version 2>&1 | grep -F "trimAl v1.5.rev1 build[2025-11-25]" >/dev/null; \
    readal --version 2>&1 | grep -F "readAl v1.5.rev1 build[2025-11-25]" >/dev/null; \
    statal --version 2>&1 | grep -F "statAl v1.5.rev1 build[2025-11-25]" >/dev/null; \
    trimal -h 2>&1 | grep -F "Basic usage" >/dev/null; \
    trimal -h 2>&1 | grep -F -- "-automated1" >/dev/null; \
    readal -h 2>&1 | grep -F "readal -in <inputfile>" >/dev/null; \
    statal -h 2>&1 | grep -F "statal -in <inputfile>" >/dev/null; \
    ldd "$(command -v trimal)" | grep -E "libstdc\\+\\+|libc" >/dev/null; \
    ldd "$(command -v readal)" | grep -E "libstdc\\+\\+|libc" >/dev/null; \
    ldd "$(command -v statal)" | grep -E "libstdc\\+\\+|libc" >/dev/null

RUN set -eux; \
    tmp=/tmp/taf-trimal-runtime-check; \
    rm -rf "$tmp"; \
    mkdir -p "$tmp"; \
    cp /opt/trimal/share/doc/trimal/dataset/example.004.AA.fasta "$tmp/in.fa"; \
    trimal -in "$tmp/in.fa" -out "$tmp/auto.fa" -automated1 -htmlout "$tmp/report.html"; \
    test -s "$tmp/auto.fa"; \
    test -s "$tmp/report.html"; \
    trimal -in "$tmp/in.fa" -out "$tmp/nogaps.fa" -nogaps; \
    test -s "$tmp/nogaps.fa"; \
    readal -in "$tmp/in.fa" -out "$tmp/converted.phy" -phylip; \
    test -s "$tmp/converted.phy"; \
    statal -in "$tmp/in.fa" -sgt > "$tmp/gap.tsv"; \
    test -s "$tmp/gap.tsv"; \
    cp /opt/trimal/share/doc/trimal/dataset/example.091.AA.strNOG.ENOG411BWBU.fasta "$tmp/aa.fa"; \
    cp /opt/trimal/share/doc/trimal/dataset/example.091.AA.strNOG.ENOG411BWBU.codon.fa "$tmp/codon.fa"; \
    trimal -in "$tmp/aa.fa" -backtrans "$tmp/codon.fa" -out "$tmp/backtrans.fa" -automated1; \
    test -s "$tmp/backtrans.fa"; \
    rm -rf "$tmp"

ENV PATH=/opt/trimal/bin:${PATH}
ENV TRIMAL_HOME=/opt/trimal
ENV TRIMAL_DATA=/opt/trimal/share/doc/trimal/dataset

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=trimal
