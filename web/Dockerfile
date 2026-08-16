FROM amazonlinux:2023

RUN dnf update -y \
    && dnf install -y \
        httpd \
        git \
    && dnf clean all

COPY /web/php-routing.conf /etc/httpd/conf.d/php-routing.conf

CMD ["/usr/sbin/httpd", "-D", "FOREGROUND"]