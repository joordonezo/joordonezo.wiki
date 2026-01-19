# Usar una imagen base de MariaDB

FROM mariadb:latest

# Información del mantenedor

LABEL maintainer="jorge"

# Variables de entorno para configurar MariaDB

ENV MYSQL_ROOT_PASSWORD=123456
ENV MYSQL_DATABASE=wordpress
ENV MYSQL_USER=joordonezo
ENV MYSQL_PASSWORD=123456

# Copiar scripts SQL a la carpeta de entrada

#COPY ./scripts/ /docker-entrypoint-initdb.d/

EXPOSE 3306

CMD ["mariadbd"]

#sudo docker build -t db .
#docker network create wordpress-net
#sudo docker run --name maradb -p 3306:3306 --net=wordpress-net -d db
#mysql -u usuario -pContraseña -h 127.0.0.1