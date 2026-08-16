FROM amazonlinux:2023

RUN dnf update -y \
    && dnf install -y \
        php8.4 \
        php8.4-fpm \
        composer \
        git \
    && dnf clean all \
    && sed -i \
        's|^listen = /run/php-fpm/www.sock|listen = 0.0.0.0:9000|' \
        /etc/php-fpm.d/www.conf \
    && sed -i \
        's|^listen.allowed_clients = 127.0.0.1|;listen.allowed_clients = 127.0.0.1|' \
        /etc/php-fpm.d/www.conf

CMD ["sh", "-c", "mkdir -p /run/php-fpm && exec php-fpm -F"]