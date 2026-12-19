# syntax=docker/dockerfile:1
# A FRONTIER WORKER, in a container made for it, as https://frontierengineer.com/docs/ says:
#
#   docker build -t frontier-worker https://frontierengineer.com/docker/worker/Dockerfile
#   docker run -d --name frontier-worker --restart unless-stopped -v frontier-worker:/home/frontier frontier-worker --join '<pairing code>'
#
# The image holds frontierctl alone, taken from Frontier 26.12.19.1546, the
# build stable named when this file was served: its archive for the machine
# is downloaded and checked against the checksum written below before
# anything of it is used. The container's first start installs stable's
# build into the volume and joins the installation with the code; every
# start after runs the Worker it installed, and the code is not used again.
# The Worker's Supervisor runs in the foreground of the container's main
# process, so Docker's restart policy keeps it running. Agents run here as
# the user `frontier`, uid 1000, with Node.js, npm, git, ssh and curl; the
# volume is their home, so their logins, keys and clones outlive the image.

FROM debian:bookworm-slim AS fetch
ARG TARGETARCH
RUN apt-get update \
  && apt-get install -y --no-install-recommends ca-certificates curl \
  && rm -rf /var/lib/apt/lists/*
WORKDIR /fetch
COPY <<'BUILDS' builds
darwin-arm64 build-darwin-arm64.tar.gz dd4a84f29cd8714fd668fab4a8ce45507d6375f089e82cc7f2a2af97e11070ce 198390601
linux-amd64 build-linux-amd64.tar.gz cf30179bf38f988a99c6965625e1f22de0c22f0d4fdf4370fa4d07e344246c98 210880494
linux-arm64 build-linux-arm64.tar.gz c7e9ff1f1b0228263391bd870612ca10fcb642c7f515033ca51525ff20f65124 160503587
windows-amd64 build-windows-amd64.tar.gz 2709c759d561df57da2032f549553be415bb304f62d21847d60aec1c9830260d 180557686
BUILDS
RUN <<'EOF'
set -eu
releases=https://github.com/frontierengineer/releases/releases/download
build=94d8685bdef1e7da73be485d57aaf7b7153a2aa7
version=26.12.19.1546
taken=/frontierctl
fail() { echo "frontierctl was not fetched: $*" >&2; exit 1; }
platform="linux-$TARGETARCH"
line="$(grep "^$platform " builds || true)"
[ -n "$line" ] || fail "stable's build $version has no archive for $platform, only for $(cut -d ' ' -f 1 builds | tr '\n' ' ')"
set -- $line
asset="$2"
sha256="$3"
curl -fL --retry 3 -o "$asset" "$releases/build-$build/$asset" || fail "$asset of stable's build $version could not be downloaded from $releases"
echo "$sha256  $asset" | sha256sum -c --quiet - || fail "$asset does not match the checksum stable's build $version names"
tar -xzOf "$asset" bin/frontierctl > "$taken" || fail "frontierctl could not be taken out of $asset"
chmod 755 "$taken"
EOF

FROM scratch AS frontierctl
COPY --from=fetch /frontierctl /frontierctl

FROM node:24-bookworm-slim
RUN apt-get update \
  && apt-get install -y --no-install-recommends ca-certificates curl git openssh-client procps tini \
  && rm -rf /var/lib/apt/lists/* \
  && groupmod --new-name frontier node \
  && usermod --login frontier --home /home/frontier --move-home node
COPY --from=frontierctl /frontierctl /usr/local/lib/frontier/frontierctl
COPY --chmod=755 <<'EOF' /usr/local/bin/frontier-worker
#!/bin/sh
set -eu
for given in "$@"; do
  if [ "$given" = --join ]; then
    [ -x "$FRONTIER_HOME/bin/frontierctl" ] || install -D -m 755 /usr/local/lib/frontier/frontierctl "$FRONTIER_HOME/bin/frontierctl"
    exec "$FRONTIER_HOME/bin/frontierctl" install "$@"
  fi
done
echo "frontier-worker: a Worker joins an installation with a pairing code: docker run ... frontier-worker --join '<pairing code>'" >&2
exit 64
EOF
ENV FRONTIER_HOME=/home/frontier/.frontier \
  PATH=/home/frontier/.frontier/bin:$PATH
USER frontier
WORKDIR /home/frontier
VOLUME /home/frontier
ENTRYPOINT ["/usr/bin/tini", "--", "frontier-worker"]
