# Modified by Alauda, 2026-12-06: pull the sample images from docker.io/istio.
ARG BASE_VERSION=latest
ARG ISTIO_BASE_REGISTRY=docker.io/istio

FROM ${ISTIO_BASE_REGISTRY}/base:${BASE_VERSION}

ARG TARGETARCH
COPY ${TARGETARCH:-amd64}/extauthz /usr/local/bin/extauthz

ENTRYPOINT ["/usr/local/bin/extauthz"]
