ARG BUILD_FROM
FROM $BUILD_FROM

# Install dependencies
RUN apk add --no-cache \
    bash \
    curl \
    jq \
    postgresql16 \
    postgresql16-contrib \
    redis \
    nodejs \
    npm \
    su-exec

# Install Docmost globally from npm
RUN npm install -g docmost

# Set up PostgreSQL data dir
RUN mkdir -p /data/postgres && \
    chown postgres:postgres /data/postgres

# Set up Redis data dir
RUN mkdir -p /data/redis

# Copy s6-overlay service definitions
COPY rootfs /

# Make run scripts executable
RUN chmod +x /etc/s6-overlay/s6-rc.d/postgres/run && \
    chmod +x /etc/s6-overlay/s6-rc.d/redis/run && \
    chmod +x /etc/s6-overlay/s6-rc.d/docmost/run
