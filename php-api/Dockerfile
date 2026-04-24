FROM php:8.2-apache

RUN a2enmod rewrite \
	&& printf "<Directory /var/www/html>\n    AllowOverride All\n</Directory>\n" > /etc/apache2/conf-available/allow-override.conf \
	&& a2enconf allow-override \
	&& docker-php-ext-install mysqli pdo pdo_mysql

COPY . /var/www/html/

EXPOSE 80