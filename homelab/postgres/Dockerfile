# Postgres do Immich (VectorChord 1.1.1) com o Debian atualizado e o gosu
# recompilado com um Go mais novo. Usa o mesmo volume de dados da imagem oficial.
FROM golang:1.26.12-bookworm AS gosu
RUN CGO_ENABLED=0 GOBIN=/out go install -trimpath -ldflags="-s -w" github.com/tianon/gosu@1.20

FROM ghcr.io/immich-app/postgres:14-vectorchord1.1.1@sha256:9468f48eb04a6344197e6fafe5a6d95150ff26756b856e27a6ec8fb08cc7f996
RUN apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get upgrade -y -o Dpkg::Options::=--force-confold \
 && rm -rf /var/lib/apt/lists/*
COPY --from=gosu /out/gosu /usr/local/bin/gosu
# Falha a construção se o gosu novo não funcionar
RUN gosu nobody true
