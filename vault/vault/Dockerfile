FROM alpine:3.25.1@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e AS builder

ARG VAULT_VERSION=2.2.3
ARG VAULT_SHA256=20510e55f84c231b78d216539fa0fc8e0116ce1e67ddd6b0f6d57eb730fc3216

RUN apk add --no-cache binutils ca-certificates libcap unzip wget

WORKDIR /tmp

RUN wget -q -O vault.zip \
      "https://releases.hashicorp.com/vault/${VAULT_VERSION}/vault_${VAULT_VERSION}_linux_amd64.zip" \
    && echo "${VAULT_SHA256}  vault.zip" | sha256sum -c - \
    && unzip -q vault.zip vault \
    && install -m 0755 vault /usr/local/bin/vault \
    && strip /usr/local/bin/vault \
    && setcap cap_ipc_lock=+ep /usr/local/bin/vault \
    && rm -f vault vault.zip

FROM alpine:3.25.1@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e

COPY --from=builder /usr/local/bin/vault /usr/local/bin/vault

RUN apk add --no-cache ca-certificates \
    && addgroup -S vault \
    && adduser -S -D -H -G vault -u 10001 vault \
    && mkdir -p /vault/config /vault/data /vault/logs /vault/policies \
    && chown -R vault:vault /vault

COPY --chown=vault:vault ./config/vault-config.json /vault/config/vault-config.json

USER vault

EXPOSE 8200

ENTRYPOINT ["/usr/local/bin/vault"]
