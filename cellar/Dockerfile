FROM postgres:16-alpine

COPY --chown=postgres:postgres init.sql /docker-entrypoint-initdb.d/init.sql

EXPOSE 5432