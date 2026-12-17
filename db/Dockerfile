FROM mysql/mysql-server:latest
LABEL authors="User"
COPY test_db.sql /docker-entrypoint-initdb.d
COPY user.sql /docker-entrypoint-initdb.d
WORKDIR /tmp
ENV MYSQL_ROOT-PASSWORD root