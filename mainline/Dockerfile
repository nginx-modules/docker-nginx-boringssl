# syntax=docker/dockerfile:1

# -----------------------------------------------------------------------------
# BUILD LAYOUT
#   base ─┬─ toolchain ─┬─ boringssl-build ─ boringssl ─┐
#         │             └─ nginx-src ───────────────────┼─ build-release ─┐
#         │                                             └─ build-debug  ──┤  (parallel)
#         └─ rootfs  <──────────────────────────────────────────────────────┘
#   scratch (final) = COPY of rootfs  ==> the published image is ONE layer.
#
# Cache behaviour: boringssl-build depends only on BORINGSSL_* and the toolchain,
# so an nginx / module / patch bump never rebuilds BoringSSL.
# -----------------------------------------------------------------------------

ARG NGINX_VERSION=1.31.10
ARG BORINGSSL_TAG=0.20261105.0

# -----------------------------------------------------------------------------
# PINNED BUILD INPUTS (reproducibility). Bump deliberately, together with
# NGINX_VERSION / BORINGSSL_TAG; every pin is verified inside the stages below.
# -----------------------------------------------------------------------------
ARG BORINGSSL_COMMIT=3dc4b63808921e914a3fb1fa61869abc3938781b
ARG NGX_BROTLI_COMMIT=53e0fb55f250f48fe80c0ddbf6c0f7103cdbaae1
ARG NGX_HEADERS_MORE_COMMIT=e30b10e0bb1cfb042d76ba3a865410ff95d65660
ARG NJS_COMMIT=b67014d7c41bbf1fb06007122d4061c3bddd97d3
ARG DYN_TLS_COMMIT=afb50796c16a2a8cdebfdd86ebb8806b05db3a35
ARG DYN_TLS_SHA256=0aa9c73e7515dbbd48ecc798f7894412c1a50e96e98aee25847e823059faf821

# nginx ./configure arguments (also exported as ENV CONFIG in the final image, as before).
ARG CONFIG="\
    --prefix=/etc/nginx \
    --sbin-path=/usr/sbin/nginx \
    --modules-path=/usr/lib/nginx/modules \
    --conf-path=/etc/nginx/nginx.conf \
    --error-log-path=/var/log/nginx/error.log \
    --http-log-path=/var/log/nginx/access.log \
    --pid-path=/var/run/nginx.pid \
    --lock-path=/var/run/nginx.lock \
    --http-client-body-temp-path=/var/cache/nginx/client_temp \
    --http-proxy-temp-path=/var/cache/nginx/proxy_temp \
    --http-fastcgi-temp-path=/var/cache/nginx/fastcgi_temp \
    --http-uwsgi-temp-path=/var/cache/nginx/uwsgi_temp \
    --http-scgi-temp-path=/var/cache/nginx/scgi_temp \
    --user=nginx \
    --group=nginx \
    --with-http_ssl_module \
    --with-http_realip_module \
    --with-http_addition_module \
    --with-http_sub_module \
    --with-http_dav_module \
    --with-http_flv_module \
    --with-http_mp4_module \
    --with-http_gunzip_module \
    --with-http_gzip_static_module \
    --with-http_random_index_module \
    --with-http_secure_link_module \
    --with-http_stub_status_module \
    --with-http_auth_request_module \
    --with-http_xslt_module=dynamic \
    --with-http_image_filter_module=dynamic \
    --with-http_geoip_module=dynamic \
    --with-http_perl_module=dynamic \
    --with-threads \
    --with-stream \
    --with-stream_ssl_module \
    --with-stream_ssl_preread_module \
    --with-stream_realip_module \
    --with-stream_geoip_module=dynamic \
    --with-http_slice_module \
    --with-mail \
    --with-mail_ssl_module \
    --with-compat \
    --with-file-aio \
    --with-http_v2_module \
    --with-http_v3_module \
    --add-dynamic-module=/usr/src/ngx_headers_more \
    --add-dynamic-module=/usr/src/ngx_brotli \
    --add-dynamic-module=/usr/src/njs/nginx \
    --with-openssl=/usr/src/boringssl \
"

# LTO: =auto lets GCC run the link-time partitions in parallel (plain -flto is serial
# unless a make jobserver is passed down).
ARG LTO_FLAGS="-flto=auto -fno-fat-lto-objects"
ARG HARDENING_CFLAGS="-fstack-clash-protection -Wformat -Werror=format-security -fno-plt -g"
ARG HARDENING_LDFLAGS="-Wl,--as-needed,-O1,--sort-common -Wl,-z,relro,-z,now -Wl,-z,pack-relative-relocs"

# -----------------------------------------------------------------------------
# ALPINE VERSION SELECTION HISTORY
# -----------------------------------------------------------------------------

# FROM alpine:edge    # Bleeding edge; frequent breaking changes in musl/GCC

# (3.23) Fails: musl 1.2.5+ removed LFS64 (fopen64/fseeko64)
# Pinned by digest (multi-arch index). Refresh: docker buildx imagetools inspect alpine:latest
FROM alpine:latest@sha256:f59abe656b692d901e184be3445e084786602108599d2a51d229c0f5a48c71bf AS base

# FROM alpine:3.22    # Fails: GCC 14/15 strictness on BoringSSL PKI modules
# FROM alpine:3.21    # Fails: Missing legacy symbols required for BoringSSL link
# FROM alpine:3.20    # Mixed: Requires C++17 flag to bypass GCC 13 allocator errors

# RECOMMENDED: Best stability for BoringSSL cross-builds
# FROM alpine:3.19

# FROM alpine:3.18    # Legacy support; stable but nearing End-of-Life (EOL)

# -----------------------------------------------------------------------------
# toolchain: build dependencies only (cached until this list changes)
# -----------------------------------------------------------------------------
FROM base AS toolchain
RUN set -eux \
    && apk add --no-cache \
        autoconf \
        automake \
        bind-tools \
        binutils \
        build-base \
        ca-certificates \
        cmake \
        curl \
        gcc \
        gd-dev \
        geoip-dev \
        git \
        gnupg \
        go \
        libc-dev \
        libgcc \
        libstdc++ \
        libtool \
        libxslt-dev \
        linux-headers \
        make \
        mercurial \
        pcre2 \
        pcre2-dev \
        perl-dev \
        su-exec \
        tar \
        tzdata \
        zlib-ng \
        zlib-ng-dev

# -----------------------------------------------------------------------------
# boringssl-build: BoringSSL via CMake (slowest stage; independent of nginx version)
# -----------------------------------------------------------------------------
FROM toolchain AS boringssl-build
ARG BORINGSSL_TAG
ARG BORINGSSL_COMMIT
ARG LTO_FLAGS
ARG HARDENING_CFLAGS
RUN set -eux \
    && git clone https://boringssl.googlesource.com/boringssl /usr/src/boringssl \
    && cd /usr/src/boringssl \
    && git checkout --force --quiet "${BORINGSSL_TAG}" \
    && { [ "$(git rev-parse HEAD)" = "${BORINGSSL_COMMIT}" ] \
         || { echo >&2 "ERROR: BoringSSL ${BORINGSSL_TAG} is not ${BORINGSSL_COMMIT}"; exit 1; }; } \
    && cmake -B/usr/src/boringssl/build -S/usr/src/boringssl \
        -DCMAKE_BUILD_TYPE=RelWithDebInfo \
        -DCMAKE_CXX_STANDARD=17 \
        -DCMAKE_CXX_STANDARD_REQUIRED=ON \
        -DCMAKE_POSITION_INDEPENDENT_CODE=ON \
        -DCMAKE_C_FLAGS="${LTO_FLAGS} ${HARDENING_CFLAGS} -Wno-error=array-bounds -Wno-error=stringop-overread" \
        -DCMAKE_CXX_FLAGS="${LTO_FLAGS} ${HARDENING_CFLAGS} -Wno-error=array-bounds -Wno-error=stringop-overread" \
        -DCMAKE_BUILD_TYPE=RelWithDebInfo \
        -DBUILD_TESTING=OFF \
    && cmake --build /usr/src/boringssl/build \
        --target ssl crypto \
        --parallel "$(getconf _NPROCESSORS_ONLN)" \
    \
    # -- Create the .openssl layout that nginx's configure detector expects ----
    # nginx's SSL detection probes <--with-openssl>/.openssl/include/openssl/ssl.h
    # and links against <--with-openssl>/.openssl/libssl.a + libcrypto.a.
    # We satisfy that contract with symlinks into the pre-built BoringSSL tree,
    # which makes nginx skip its own OpenSSL build step entirely.
    && mkdir -p /usr/src/boringssl/.openssl/lib \
    && mkdir -p /usr/src/boringssl/.openssl/include \
    && ln -sf /usr/src/boringssl/include/openssl \
              /usr/src/boringssl/.openssl/include/openssl \
    && ln -sf /usr/src/boringssl/build/libssl.a \
              /usr/src/boringssl/.openssl/lib/libssl.a \
    && ln -sf /usr/src/boringssl/build/libcrypto.a \
              /usr/src/boringssl/.openssl/lib/libcrypto.a

# Slim hand-off: only what nginx's configure/link need (same absolute paths, so the
# .openssl symlinks stay valid and `nginx -V` output is unchanged).
FROM scratch AS boringssl
COPY --from=boringssl-build /usr/src/boringssl/include             /usr/src/boringssl/include
COPY --from=boringssl-build /usr/src/boringssl/build/libssl.a      /usr/src/boringssl/build/libssl.a
COPY --from=boringssl-build /usr/src/boringssl/build/libcrypto.a   /usr/src/boringssl/build/libcrypto.a
COPY --from=boringssl-build /usr/src/boringssl/.openssl            /usr/src/boringssl/.openssl

# -----------------------------------------------------------------------------
# nginx-src: verified nginx tarball, pinned modules, pinned + checksummed patch
# -----------------------------------------------------------------------------
FROM toolchain AS nginx-src
ARG NGINX_VERSION
ARG NGX_BROTLI_COMMIT
ARG NGX_HEADERS_MORE_COMMIT
ARG NJS_COMMIT
ARG DYN_TLS_COMMIT
ARG DYN_TLS_SHA256
RUN set -eux \
    \
    # -- Download sources ------------------------------------------------------
    && curl -fsSL "https://nginx.org/download/nginx-${NGINX_VERSION}.tar.gz"     -o nginx.tar.gz \
    && curl -fsSL "https://nginx.org/download/nginx-${NGINX_VERSION}.tar.gz.asc" -o nginx.tar.gz.asc \
    \
    # -- GPG: fetch nginx signing keys (keyserver fallback chain) --------------
    && GPG_KEYS="43387825DDB1BB97EC36BA5D007C8D7C15D87369 D6786CE303D9A9022998DC6CC8464D549AF75C0A" \
    && GNUPGHOME="$(mktemp -d)" \
    && export GNUPGHOME \
    && for server in \
           hkps://keys.openpgp.org \
           hkps://keyserver.ubuntu.com \
           hkp://ha.pool.sks-keyservers.net:80 \
           hkp://pgp.mit.edu:80 \
       ; do \
           echo "Fetching nginx GPG keys from ${server}"; \
           gpg --keyserver "${server}" \
               --keyserver-options timeout=10 \
               --recv-keys ${GPG_KEYS} 2>/dev/null \
           && break || true; \
       done \
    \
    # -- GPG: per-key fallback — import nginx bundle + Kandaurov key directly --
    && curl -fsSL https://nginx.org/keys/nginx_signing.key | gpg --import \
    && curl -fsSL https://nginx.org/keys/pluknet.key     | gpg --import \
    \
    # -- GPG: verify every required key is present in the keyring -------------
    && for key in ${GPG_KEYS}; do \
           gpg --list-keys "${key}" > /dev/null 2>&1 \
           || { echo >&2 "ERROR: GPG key ${key} could not be fetched"; exit 1; }; \
       done \
    \
    # -- Verify signatures -----------------------------------------------------
    && { gpg --batch --verify nginx.tar.gz.asc nginx.tar.gz \
         || { echo >&2 "ERROR: nginx tarball signature verification failed"; exit 1; }; } \
    && rm -rf "${GNUPGHOME}" nginx.tar.gz.asc \
    \
    # -- Extract sources -------------------------------------------------------
    && mkdir -p /usr/src \
    && tar -zxC /usr/src -f nginx.tar.gz && rm nginx.tar.gz \
    \
    # -- Dynamic modules -------------------------------------------------------
    # Pinned to exact commits; fetch-by-SHA keeps the clone shallow.
    && for spec in \
           "https://github.com/google/ngx_brotli ${NGX_BROTLI_COMMIT} /usr/src/ngx_brotli" \
           "https://github.com/openresty/headers-more-nginx-module ${NGX_HEADERS_MORE_COMMIT} /usr/src/ngx_headers_more" \
           "https://github.com/nginx/njs ${NJS_COMMIT} /usr/src/njs" \
       ; do \
           set -- ${spec}; \
           git init -q "$3" \
           && git -C "$3" fetch -q --depth=1 "$1" "$2" \
           && git -C "$3" checkout -q --detach FETCH_HEAD \
           && [ "$(git -C "$3" rev-parse HEAD)" = "$2" ] \
           || { echo >&2 "ERROR: failed to fetch $1 @ $2"; exit 1; }; \
       done \
    && git -C /usr/src/ngx_brotli submodule update --init --recursive --depth=1 \
    \
    # -- Patch -----------------------------------------------------------------
    && cd /usr/src/nginx-${NGINX_VERSION} \
    && curl -fsSL \
           "https://raw.githubusercontent.com/nginx-modules/ngx_http_tls_dyn_size/${DYN_TLS_COMMIT}/nginx__dynamic_tls_records_1.29.2%2B.patch" \
           -o dynamic_tls_records.patch \
    && echo "${DYN_TLS_SHA256}  dynamic_tls_records.patch" | sha256sum -c - \
    && patch -p1 < dynamic_tls_records.patch \
    && rm dynamic_tls_records.patch

# -----------------------------------------------------------------------------
# build-release: release build & install (runs in parallel with build-debug)
# -----------------------------------------------------------------------------
FROM nginx-src AS build-release
ARG NGINX_VERSION
ARG CONFIG
ARG LTO_FLAGS
ARG HARDENING_CFLAGS
ARG HARDENING_LDFLAGS
COPY --from=boringssl /usr/src/boringssl /usr/src/boringssl
RUN set -eux \
    && cd /usr/src/nginx-${NGINX_VERSION} \
    # --with-openssl points nginx to our pre-built BoringSSL; the detector finds
    # .openssl/include/openssl/ssl.h and considers SSL "already built".
    # -lstdc++ and -shared-libgcc keep C++/GCC runtime dynamically linked.
    && ./configure ${CONFIG} \
        --with-openssl="/usr/src/boringssl" \
        --with-cc-opt="-I/usr/src/boringssl/.openssl/include -DNGX_QUIC_OPENSSL_COMPAT=0 -O2 ${HARDENING_CFLAGS} ${LTO_FLAGS}" \
        --with-ld-opt="-L/usr/src/boringssl/.openssl/lib -flto=auto ${HARDENING_LDFLAGS} -lstdc++ -shared-libgcc" \
    && touch /usr/src/boringssl/.openssl/include/openssl/ssl.h \
    && make -j"$(getconf _NPROCESSORS_ONLN)" \
    && make install \
    \
    # -- Web root & module symlink ---------------------------------------------
    && rm -rf /etc/nginx/html/ \
    && mkdir -p /etc/nginx/conf.d/ /usr/share/nginx/html/ \
    && install -m 644 html/index.html /usr/share/nginx/html/ \
    && install -m 644 html/50x.html   /usr/share/nginx/html/ \
    && ln -s ../../usr/lib/nginx/modules /etc/nginx/modules \
    \
    # -- Strip release binaries (not debug) ------------------------------------
    && strip /usr/sbin/nginx \
    && strip /usr/lib/nginx/modules/*.so

# -----------------------------------------------------------------------------
# build-debug: --with-debug build (fresh tree, so no stale release objects)
# -----------------------------------------------------------------------------
FROM nginx-src AS build-debug
ARG NGINX_VERSION
ARG CONFIG
ARG LTO_FLAGS
ARG HARDENING_CFLAGS
ARG HARDENING_LDFLAGS
COPY --from=boringssl /usr/src/boringssl /usr/src/boringssl
RUN set -eux \
    && cd /usr/src/nginx-${NGINX_VERSION} \
    && ./configure ${CONFIG} --with-debug \
        --with-openssl="/usr/src/boringssl" \
        --with-cc-opt="-I/usr/src/boringssl/.openssl/include -DNGX_QUIC_OPENSSL_COMPAT=0 -O2 ${HARDENING_CFLAGS} ${LTO_FLAGS}" \
        --with-ld-opt="-L/usr/src/boringssl/.openssl/lib -flto=auto ${HARDENING_LDFLAGS} -lstdc++ -shared-libgcc" \
    && touch /usr/src/boringssl/.openssl/include/openssl/ssl.h \
    && make -j"$(getconf _NPROCESSORS_ONLN)" \
    && mv objs/nginx                           objs/nginx-debug \
    && mv objs/ngx_http_xslt_filter_module.so  objs/ngx_http_xslt_filter_module-debug.so \
    && mv objs/ngx_http_image_filter_module.so objs/ngx_http_image_filter_module-debug.so \
    && mv objs/ngx_http_geoip_module.so        objs/ngx_http_geoip_module-debug.so \
    && mv objs/ngx_http_perl_module.so         objs/ngx_http_perl_module-debug.so \
    && mv objs/ngx_stream_geoip_module.so      objs/ngx_stream_geoip_module-debug.so \
    \
    # -- Install debug binaries & modules --------------------------------------
    && mkdir -p /out/usr/sbin /out/usr/lib/nginx/modules \
    && install -m 755 objs/nginx-debug                            /out/usr/sbin/nginx-debug \
    && install -m 755 objs/ngx_http_xslt_filter_module-debug.so  /out/usr/lib/nginx/modules/ \
    && install -m 755 objs/ngx_http_image_filter_module-debug.so /out/usr/lib/nginx/modules/ \
    && install -m 755 objs/ngx_http_geoip_module-debug.so        /out/usr/lib/nginx/modules/ \
    && install -m 755 objs/ngx_http_perl_module-debug.so         /out/usr/lib/nginx/modules/ \
    && install -m 755 objs/ngx_stream_geoip_module-debug.so      /out/usr/lib/nginx/modules/

# -----------------------------------------------------------------------------
# rootfs: runtime filesystem assembled from the build outputs
# -----------------------------------------------------------------------------
FROM base AS rootfs
# System user first (same uid/gid assignment as before: nothing else is installed yet)
RUN set -eux \
    && addgroup -S nginx \
    && adduser -D -S -h /var/cache/nginx -s /sbin/nologin -G nginx nginx

COPY --from=build-release /usr/sbin/nginx            /usr/sbin/nginx
COPY --from=build-release /usr/lib/nginx             /usr/lib/nginx
COPY --from=build-release /etc/nginx                 /etc/nginx
COPY --from=build-release /usr/share/nginx           /usr/share/nginx
COPY --from=build-release /var/log/nginx             /var/log/nginx
COPY --from=build-debug   /out/usr/sbin/nginx-debug  /usr/sbin/nginx-debug
COPY --from=build-debug   /out/usr/lib/nginx/modules /usr/lib/nginx/modules

# -----------------------------------------------------------------------------
# Configuration files
# -----------------------------------------------------------------------------
COPY nginx.conf               /etc/nginx/nginx.conf
COPY nginx.vh.no-default.conf /etc/nginx/conf.d/default.conf

RUN set -eux \
    # -- Grab envsubst, resolve runtime deps -----------------------------------
    && apk add --no-cache --virtual .gettext gettext \
    && apk add --no-cache --virtual .nginx-rundeps-bootstrap \
        libgcc \
        libstdc++ \
        pcre2 \
        libgd \
        geoip \
        libxslt \
        perl \
        zlib-ng \
    && mv /usr/bin/envsubst /tmp/ \
    && runDeps="$( \
        scanelf --needed --nobanner \
            /usr/sbin/nginx \
            /usr/sbin/nginx-debug \
            /usr/lib/nginx/modules/*.so \
            /tmp/envsubst \
        | awk '{ gsub(/,/, "\nso:", $2); print "so:" $2 }' \
        | sort -u \
        | xargs -r apk info --installed \
        | sort -u \
    ) tzdata ca-certificates" \
    && apk add --no-cache --virtual .nginx-rundeps ${runDeps} \
    && apk del .gettext .nginx-rundeps-bootstrap \
    && mv /tmp/envsubst /usr/local/bin/ \
    \
    # -- Forward logs to Docker log collector ----------------------------------
    && ln -sf /dev/stdout /var/log/nginx/access.log \
    && ln -sf /dev/stderr /var/log/nginx/error.log

# -----------------------------------------------------------------------------
# Final image: a single layer (flattened copy of rootfs) + image metadata
# -----------------------------------------------------------------------------
FROM scratch
COPY --from=rootfs / /

ARG NGINX_VERSION
ARG BORINGSSL_TAG
ARG CONFIG
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
ENV NGINX_VERSION=${NGINX_VERSION}
ENV BORINGSSL_TAG=${BORINGSSL_TAG}
ENV CONFIG="${CONFIG}"

ARG TARGETARCH=unknown
ARG TARGETOS=unknown
# Injected by CI (RFC 3339 build timestamp / full commit SHA). Declared after the
# layers on purpose: a changing ARG value must not invalidate the build cache.
# Empty for local builds without --build-arg.
ARG BUILD_DATE=""
ARG VCS_REF=""

LABEL org.opencontainers.image.title="NGINX with BoringSSL" \
      org.opencontainers.image.description="NGINX ${NGINX_VERSION} built on Alpine with BoringSSL, Brotli, and QUIC support" \
      org.opencontainers.image.source="https://github.com/nginx-modules/docker-nginx-boringssl" \
      org.opencontainers.image.url="https://github.com/nginx-modules/docker-nginx-boringssl" \
      org.opencontainers.image.documentation="https://github.com/nginx-modules/docker-nginx-boringssl#readme" \
      org.opencontainers.image.authors="Denis Denisov <denji0k@gmail.com>" \
      org.opencontainers.image.version="${NGINX_VERSION}" \
      org.opencontainers.image.created="${BUILD_DATE}" \
      org.opencontainers.image.revision="${VCS_REF}" \
      org.opencontainers.image.base.name="docker.io/library/alpine:latest" \
      org.opencontainers.image.licenses="BSD-2-Clause" \
      org.opencontainers.image.architecture="${TARGETARCH}" \
      org.opencontainers.image.os="${TARGETOS}" \
      nginx.version="${NGINX_VERSION}" \
      nginx.ssl="BoringSSL" \
      nginx.release="mainline"

EXPOSE 80 443 443/udp

STOPSIGNAL SIGTERM

CMD ["nginx", "-g", "daemon off;"]
