# podinfo (https://github.com/stefanprodan/podinfo), pinned by digest. It is the
# second application that proves the fleet runs any containerised HTTP service
# through the app contract in k8s/fleet-app; nothing here is fleet-specific.
FROM ghcr.io/stefanprodan/podinfo:7.1.0@sha256:74e709ee61beea900601e7ac55e3c5fc3e864ba11b853c4264aa4cbb6087429e

# Alpine security updates published since the pinned digest (OpenSSL
# CVE-2026-14456 at the time of writing). The Go binaries' own advisories need
# an upstream release, which Dependabot proposes. Restore the image's user.
USER root
RUN apk upgrade --no-cache
USER app
