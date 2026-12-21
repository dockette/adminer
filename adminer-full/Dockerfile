FROM alpine:edge

LABEL maintainer="Milan Sulc <sulcmil@gmail.com>"

ARG ADMINER_VERSION=6.3.3
ENV MEMORY=256M
ENV UPLOAD=2048M
ENV PORT=80
ENV WORKERS=8
ENV PHP_CLI_SERVER_WORKERS=${WORKERS}

RUN echo '@community https://dl-cdn.alpinelinux.org/alpine/edge/community' >> /etc/apk/repositories && \
    apk update && \
    apk upgrade && \
    apk add \
        bash \
        wget \
        unzip \
        ca-certificates \
        php85@community \
        php85-session@community \
        php85-mysqli@community \
        php85-pgsql@community \
        php85-pecl-mongodb@community \
        php85-sqlite3@community \
        tini && \
    ln -sf /usr/bin/php85 /usr/bin/php && \
    wget https://github.com/vrana/adminer/releases/download/v$ADMINER_VERSION/adminer-$ADMINER_VERSION.php -O /srv/index.php && \
    wget https://github.com/vrana/adminer/releases/download/v$ADMINER_VERSION/adminer-$ADMINER_VERSION.zip -O /tmp/adminer-$ADMINER_VERSION.zip && \
    unzip /tmp/adminer-$ADMINER_VERSION.zip -d /tmp && \
    mkdir -p /srv/plugins && \
    mv /tmp/adminer-$ADMINER_VERSION/plugins/* /srv/plugins/ 2>/dev/null || true && \
    mkdir -p /srv/designs && \
    mv /tmp/adminer-$ADMINER_VERSION/designs/* /srv/designs/ 2>/dev/null || true && \
    rm -rf /tmp/* && \
    mkdir -p /srv/adminer-plugins && \
    apk del wget unzip ca-certificates && \
    rm -rf /var/cache/apk/*

ADD ./adminer-full/entrypoint.sh /entrypoint.sh
ADD ./.plugins/ /srv/plugins-available/
RUN chmod +x /entrypoint.sh

WORKDIR /srv
EXPOSE 80

ENTRYPOINT ["tini", "--"]
CMD ["/entrypoint.sh"]
