FROM alpine/git:v2.56.1@sha256:6b1d697616ee661cada7b2eb3e46202087ccb6aa14cdee2b316b3cf0f2930d06
# Alpine packages the read-only Git transport separately from the client.
RUN apk add --no-cache git-daemon=2.54.0-r0 busybox-extras=1.37.0-r31
COPY git-http-backend /web/cgi-bin/git
RUN chmod 0555 /web/cgi-bin/git
ENTRYPOINT ["/usr/sbin/httpd", "-f", "-p", "8080", "-h", "/web"]
