FROM python:3.13.15-alpine3.24@sha256:79e7a9b9ff1cbceff819f856fb374477792a5967759d94df266de7b7b4120e6f

ARG APP_UID=10001
ARG APP_GID=10001
ARG VCS_REF=unresolved
ARG BUILD_INPUT_SHA256=unresolved
ARG OPENSSL_APK_VERSION=3.5.10-r0
ARG BUSYBOX_APK_VERSION=1.37.0-r32
ARG SQLITE_APK_VERSION=3.54.1-r0
ARG LIBUUID_APK_VERSION=2.42.3-r1
ARG MUSL_UTILS_APK_VERSION=1.2.6-r3
ARG ZLIB_APK_VERSION=1.4-r0

LABEL org.opencontainers.image.source="https://github.com/rozkalnsandris/rozkalns-cv" \
      org.opencontainers.image.revision="${VCS_REF}" \
      net.rozkalns.cv.build-input-sha256="${BUILD_INPUT_SHA256}"

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_NO_CACHE_DIR=1 \
    HOME=/tmp

WORKDIR /app

RUN apk add --no-cache --upgrade \
      "busybox=${BUSYBOX_APK_VERSION}" \
      "busybox-binsh=${BUSYBOX_APK_VERSION}" \
      "ssl_client=${BUSYBOX_APK_VERSION}" \
      "sqlite-libs=${SQLITE_APK_VERSION}" \
      "libcrypto3=${OPENSSL_APK_VERSION}" \
      "libssl3=${OPENSSL_APK_VERSION}" \
      "libuuid=${LIBUUID_APK_VERSION}" \
      "musl-utils=${MUSL_UTILS_APK_VERSION}" \
      "zlib=${ZLIB_APK_VERSION}"

RUN addgroup -S -g "${APP_GID}" cvbot \
    && adduser -S -D -H -u "${APP_UID}" -G cvbot cvbot

COPY requirements.txt ./requirements.txt
# The hash-locked installer is build-only. Do not retain pip's vendored
# dependencies (including its embedded CycloneDX SBOM) in the runtime image.
RUN python -m pip install --require-hashes --no-deps -r requirements.txt \
    && python -m pip uninstall --yes pip

COPY --chown=${APP_UID}:${APP_GID} \
    app.py chat_admission.py chat_entry.py chat_policy.py config.py contact.py evidence.py evidence_registry.json \
    notifier.py provider.py provider_capacity.py provider_notices.json provider_stream.py readiness.py storage.py \
    system_prompt.py system_prompt.txt turnstile.py ./
RUN mkdir -p /app/data \
    && chown "${APP_UID}:${APP_GID}" /app/data \
    && chmod 0700 /app/data

USER ${APP_UID}:${APP_GID}

EXPOSE 5000

# Provider idle-read budget is 70s; keep Gunicorn above it and Nginx at 120s.
CMD ["gunicorn", "-w", "1", "--threads", "4", "-b", "0.0.0.0:5000", "--timeout", "90", "chat_entry:create_app()"]
