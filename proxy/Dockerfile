FROM nginx:1.30.8-alpine

COPY nginx.conf /etc/nginx/nginx.conf

ARG CONF_FILE=local.conf
COPY $CONF_FILE /etc/nginx/conf.d/default.conf
