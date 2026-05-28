Networking Lógico y Persistencia en Docker


### Red privada y DNS interno
```bash
docker network create red-negocio

docker run -d --name mi-db \
  --network red-negocio \
  -e MYSQL_ROOT_PASSWORD=secreto \
  mariadb:latest

docker run -it --rm --network red-negocio alpine ash
# Dentro del contenedor:
ping mi-db
```

### Simulación de pérdida de datos (sin volumen)
```bash
docker run -d --name mi-db-sin-vol -e MYSQL_ROOT_PASSWORD=secreto mariadb:latest
docker exec -it mi-db-sin-vol mariadb -u root -psecreto
# Dentro de MariaDB:
# CREATE DATABASE prueba;
# SHOW DATABASES;
# exit

docker rm -f mi-db-sin-vol
```

### Creación del volumen
```bash
docker volume create mi-data-db
docker volume ls
```

### Despliegue con volumen (persistente)
```bash
docker run -d --name mi-db-con-vol \
  --network red-negocio \
  -e MYSQL_ROOT_PASSWORD=secreto \
  -v mi-data-db:/var/lib/mysql \
  mariadb:latest

docker exec -it mi-db-con-vol mariadb -u root -psecreto
# Dentro de MariaDB:
# CREATE DATABASE datos_persistentes;
# SHOW DATABASES;
# exit
```

### Prueba de persistencia
```bash
docker rm -f mi-db-con-vol

docker run -d --name mi-db-con-vol \
  --network red-negocio \
  -e MYSQL_ROOT_PASSWORD=secreto \
  -v mi-data-db:/var/lib/mysql \
  mariadb:latest

docker exec -it mi-db-con-vol mariadb -u root -psecreto
# SHOW DATABASES; -> datos_persistentes sigue ahí
```

### Inspección del volumen
```bash
docker volume inspect mi-data-db
```

En esta práctica quedó claro que los contenedores Docker son efímeros por naturaleza: al eliminar un contenedor, todos sus datos internos desaparecen con él. Esto representa un problema grave en entornos reales donde se manejan bases de datos, archivos de usuarios o configuraciones importantes.

Los volúmenes resuelven este problema al separar el ciclo de vida de los datos del ciclo de vida del contenedor. En producción, usar volúmenes no es opcional, es una necesidad. Permiten hacer respaldos, migrar datos entre contenedores y garantizar que un fallo o actualización no signifique pérdida de información para el negocio.

<img width="929" height="655" alt="Captura de pantalla 2026-05-27 232411" src="https://github.com/user-attachments/assets/e4f3bb6a-7489-4539-995d-06f573f32316" />
