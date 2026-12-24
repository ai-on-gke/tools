FROM --platform=$BUILDPLATFORM golang:1.27.5 AS build

ENV CGO_ENABLED=0

WORKDIR /go/src/app

COPY go.mod go.sum ./

RUN --mount=type=cache,target=/go/pkg/mod \
    go mod download

COPY . .

ARG TARGETOS
ARG TARGETARCH

RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    set -eu; \
    export GOOS="${TARGETOS}" GOARCH="${TARGETARCH}"; \
    go vet -v ./...; \
    go build -ldflags="-w -s" -trimpath -o /go/bin/gke-disk-image-builder ./cli

FROM gcr.io/distroless/static-debian13:nonroot@sha256:8ce6dd87e9823c5b48dcfb2c8604714ccb351ce59607327bcc4957448da279b5

USER 65532:65532

COPY --from=build --chmod=755 /go/bin/gke-disk-image-builder /usr/local/bin/

STOPSIGNAL SIGINT

ENTRYPOINT ["gke-disk-image-builder"]
