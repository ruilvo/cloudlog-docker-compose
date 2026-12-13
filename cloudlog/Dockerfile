FROM php:8.5-apache

# Use the default production configuration
RUN mv "$PHP_INI_DIR/php.ini-production" "$PHP_INI_DIR/php.ini"

# Install required OS packages and build headers
RUN apt-get update && apt-get install -y --no-install-recommends \
    cron \
    git \
    libcurl4-openssl-dev \
    libonig-dev \
    libxml2-dev \
    nano \
    && rm -rf /var/lib/apt/lists/*

# Install required PHP extensions
RUN docker-php-ext-install \
    mysqli \
    curl \
    mbstring \
    xml

# Define a workspace
WORKDIR /var/www/html

# Clear default Apache files and clone the repository into /var/www/html
RUN rm -rf /var/www/html/* /var/www/html/.[!.]* /var/www/html/..?* \
    && git clone --depth 1 https://github.com/magicbug/Cloudlog.git .

# Add script and htaccess
COPY initial_permissions.sh \
     .htaccess \
     ./

# Fix permissions
RUN chmod 0755 initial_permissions.sh && ./initial_permissions.sh

# Register the cronjobs
COPY cloudlog-cronjobs /etc/cron.d/cloudlog-cronjobs
RUN chmod 0644 /etc/cron.d/cloudlog-cronjobs && crontab /etc/cron.d/cloudlog-cronjobs

# Configure git
RUN git config --global --add safe.directory /var/www/html && git config --global pull.ff only
