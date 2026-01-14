FROM nginx:latest

# Copy site files into the image
COPY ./softy-pinko-front-end /var/www/html/softy-pinko-front-end

# Copy Nginx configuration
COPY ./softy-pinko-front-end.conf /etc/nginx/conf.d/default.conf

# Expose the port defined in the Nginx config
EXPOSE 9000
