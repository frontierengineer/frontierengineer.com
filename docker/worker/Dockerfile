# syntax=docker/dockerfile:1
# A FRONTIER WORKER, in a container made for it, as https://frontierengineer.com/docs/ says:
#
#   docker build -t frontier-worker https://frontierengineer.com/docker/worker/Dockerfile
#   docker run -d --name frontier-worker --restart unless-stopped -v frontier-worker:/home/frontier frontier-worker --join '<pairing code>'
#
# The image holds frontierctl alone, taken from Frontier 26.12.26.1958, the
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
darwin-arm64 build-darwin-arm64.tar.gz c1db50237fda7ce8b7e48e2711a686c3a2f783afea5eb9fe3de4c57c40052e84 203828946
linux-amd64 build-linux-amd64.tar.gz 50881c586e05b9cf7a1725d6f50733ac8deaabacb23a48f29984670830b345f4 216331357
linux-arm64 build-linux-arm64.tar.gz ba092c30f8eb08f073fa7c22bfc4f7c09acaed86e0c76efe5b60146331f8bab5 165872043
windows-amd64 build-windows-amd64.tar.gz d5c60a595d6efd7a7ef9f5d9b02ceb9eb5c060d45965174eb7de9408dc3221f3 186208636
BUILDS
RUN <<'EOF'
set -eu
releases=https://github.com/frontierengineer/releases/releases/download
build=76087870e0b31c356946d17426a5f81bcfcd8e32
version=26.12.26.1958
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
