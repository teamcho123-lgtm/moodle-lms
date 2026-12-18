FROM moodlehq/moodle-php-apache:8.4

ARG HOST_UID=1000
ARG HOST_GID=1000

RUN set -eux; \
    existing_group=$(getent group "${HOST_GID}" | cut -d: -f1 || true); \
    if [ -n "${existing_group}" ] && [ "${existing_group}" != "www-data" ]; then \
        groupmod -g 3333 "${existing_group}"; \
    fi; \
    existing_user=$(getent passwd "${HOST_UID}" | cut -d: -f1 || true); \
    if [ -n "${existing_user}" ] && [ "${existing_user}" != "www-data" ]; then \
        usermod -u 3333 "${existing_user}"; \
    fi; \
    groupmod -o -g "${HOST_GID}" www-data; \
    usermod -o -u "${HOST_UID}" -g "${HOST_GID}" www-data; \
    mkdir -p /var/www/moodledata /var/log/apache2 /var/run/apache2; \
    chown -R www-data:www-data /var/www /var/log/apache2 /var/run/apache2

COPY docker/php/moodle.ini /usr/local/etc/php/conf.d/99-moodle.ini
