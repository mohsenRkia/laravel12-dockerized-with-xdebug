# # Start with PHP 8.2 FPM base image
# FROM docker.arvancloud.ir/php:8.2-fpm

# # Install PHP extensions and system dependencies
# RUN docker-php-ext-install calendar \
#     && apt-get update && apt-get install -y \
#     curl \
#     libpng-dev \
#     libjpeg-dev \
#     libfreetype6-dev \
#     zip \
#     vim \
#     unzip \
#     && docker-php-ext-configure gd --with-freetype --with-jpeg \
#     && docker-php-ext-install gd pdo pdo_mysql

# # Install Composer
# COPY --from=docker.arvancloud.ir/composer:latest /usr/bin/composer /usr/bin/composer

# # Install Node.js and npm
# RUN curl -sL https://deb.nodesource.com/setup_20.x | bash - \
#     && apt-get install -y nodejs

# # Set working directory
# WORKDIR /var/www

# # Copy application code to the container
# COPY . /var/www

# # Install Laravel and Node.js dependencies
# RUN composer install \
#     && npm install

# # Set permissions for Laravel
# RUN chown -R www-data:www-data /var/www/storage /var/www/bootstrap/cache \
#     && chmod -R 775 /var/www/storage

# # Expose PHP port and Vite's default port for dev server
# EXPOSE 9000 5173

# Start PHP-FPM and npm dev server
# CMD ["sh", "-c", "php-fpm & npm run dev"]



FROM docker.arvancloud.ir/php:8.2-fpm

RUN apt-get update && apt-get install -y \
    curl \
    libpng-dev \
    libjpeg-dev \
    libfreetype6-dev \
    zip \
    vim \
    unzip \
    && docker-php-ext-install calendar \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install gd pdo pdo_mysql \
    && pecl install xdebug \
    && docker-php-ext-enable xdebug \
    && chmod 1777 /tmp

COPY --from=docker.arvancloud.ir/composer:latest /usr/bin/composer /usr/bin/composer

WORKDIR /var/www

COPY . /var/www

COPY docker/php/entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

ENTRYPOINT ["/entrypoint.sh"]

CMD ["php-fpm"]

EXPOSE 9000


