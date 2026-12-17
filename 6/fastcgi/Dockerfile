FROM php:8.6.1-fpm-alpine

RUN	echo "upload_max_filesize = 128M" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini \
&&	echo "post_max_size = 128M" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini \
&&	echo "memory_limit = 1G" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini \
&&	echo "max_execution_time = 600" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini \
&&	echo "max_input_vars = 5000" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini

RUN	addgroup -S adminer \
&&	adduser -S -G adminer adminer \
&&	mkdir -p /var/www/html \
&&	mkdir /var/www/html/plugins-enabled \
&&	mkdir -p /var/lib/adminer \
&&	chown -R adminer:adminer /var/www/html /var/lib/adminer

# PHP 8.6 images no longer ship PECL, so the MongoDB extension is built from
# its pinned PECL release tarball instead of `pecl install`.
ARG	MONGODB_EXT_VERSION=2.5.9
ARG	MONGODB_EXT_SHA256=9ecf4f6005e1adbb0e5c59c55ff2e9c8347983060aac472043ee3b8570e816f3

RUN	set -x \
&&	apk add --no-cache --virtual .build-deps \
	$PHPIZE_DEPS \
	openssl-dev \
	cyrus-sasl-dev \
	postgresql-dev \
	sqlite-dev \
	unixodbc-dev \
	freetds-dev \
&&	docker-php-ext-configure pdo_odbc --with-pdo-odbc=unixODBC,/usr \
&&	docker-php-ext-install \
	mysqli \
	pdo_pgsql \
	pdo_sqlite \
	pdo_odbc \
	pdo_dblib \
&&	curl -fsSL "https://pecl.php.net/get/mongodb-$MONGODB_EXT_VERSION.tgz" -o /tmp/mongodb.tgz \
&&	echo "$MONGODB_EXT_SHA256  /tmp/mongodb.tgz" |sha256sum -c - \
&&	mkdir /tmp/mongodb \
&&	tar xzf /tmp/mongodb.tgz -C /tmp/mongodb --strip-components=1 \
&&	docker-php-ext-install /tmp/mongodb \
&&	rm -rf /tmp/mongodb /tmp/mongodb.tgz \
&&	runDeps="$( \
		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local/lib/php/extensions \
			| tr ',' '\n' \
			| sort -u \
			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' \
	)" \
&&	apk add --no-cache --virtual .phpexts-rundeps $runDeps \
&&	apk del --no-network .build-deps

COPY	*.php /var/www/html/

ENV	ADMINER_VERSION=6.3.2
ENV	ADMINER_DOWNLOAD_SHA256=818b2f21c0a7b230e6cf30899a941ad858d2d0209d186350247197f4c0929f28
ENV	ADMINER_SRC_DOWNLOAD_SHA256=2643cc8cb7ec50ac9b634fa93a14eb4531c78ddf400e73a3eae39ba0989adc30

RUN	set -x \
&&	curl -fsSL https://github.com/vrana/adminer/releases/download/v$ADMINER_VERSION/adminer-$ADMINER_VERSION-en.php -o adminer.php \
&&	echo "$ADMINER_DOWNLOAD_SHA256  adminer.php" |sha256sum -c - \
&&	curl -fsSL https://github.com/vrana/adminer/archive/v$ADMINER_VERSION.tar.gz -o source.tar.gz \
&&	echo "$ADMINER_SRC_DOWNLOAD_SHA256  source.tar.gz" |sha256sum -c - \
&&	tar xzf source.tar.gz --strip-components=1 "adminer-$ADMINER_VERSION/designs/" "adminer-$ADMINER_VERSION/plugins/" \
&&	rm source.tar.gz

COPY	plugins-extra/human-readable-size.php /var/www/html/plugins/human-readable-size.php
COPY	plugins-extra/docker-login-passkey.php /usr/local/share/adminer/docker-login-passkey.php

# The compiled build drops parameter types. MongoDB and Redis driver sources
# still have them, and PHP 8 rejects the override. Drop parameter types, keep
# return types, and do not leave the script in the image.
COPY	plugins-extra/strip-driver-types.php /tmp/strip-driver-types.php
RUN	php /tmp/strip-driver-types.php \
		/var/www/html/plugins/drivers/mongo.php \
		/var/www/html/plugins/drivers/redis.php \
	&& rm /tmp/strip-driver-types.php

# Plugin drivers define Adminer\DRIVER. A php-fpm worker would keep that constant
# and serve later requests as the wrong database system. One request per worker
# drops it. Adminer is an admin UI, so the extra process start is acceptable.
RUN	echo 'pm.max_requests = 1' > /usr/local/etc/php-fpm.d/zz-adminer.conf

COPY	entrypoint.sh /usr/local/bin/
ENTRYPOINT	[ "entrypoint.sh", "docker-php-entrypoint" ]

USER	adminer
CMD	[ "php-fpm" ]
