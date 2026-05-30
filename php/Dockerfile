FROM php:8.4-fpm
COPY php.ini /usr/local/etc/php/

# vim install
RUN apt-get update
RUN apt-get install -y vim

# php module
RUN apt-get update && apt-get install -y \
   zlib1g-dev \
   git \
   libzip-dev \
   libonig-dev

RUN rm -r /var/lib/apt/lists/*

RUN docker-php-ext-install zip pdo_mysql mysqli mbstring

# composer install
COPY --from=composer /usr/bin/composer /usr/bin/composer

# npm install
RUN curl -fsSL https://deb.nodesource.com/setup_20.x | bash - \
    && apt-get install -y nodejs