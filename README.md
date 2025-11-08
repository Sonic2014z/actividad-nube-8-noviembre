# Actividad Cloud 8 de noviembre.

## Descripción de la actividad:
Dockerizar wordpress utilizando `docker-compose.yml`, añadiendo una base de datos y persistencia de datos a la página que estará alojada en el puerto `8082`.

### Analisis del código de `docker-compose.yml`

```python
services:
  db:
    image: mariadb:11 #Establecemos la versión deseada de la base de datos
    ports:
      - "3306:3306" #Establecemos los puertos donde se alojará la base de datos.
    environment: #Establecemos las variables de entorno para la base de datos.
      - MYSQL_ROOT_PASSWORD=12345 #La contraseña de root
      - MYSQL_DATABASE=wordpress #El nombre de la base de datos.
      - MYSQL_USER=wordpress #El nombre del usuario de la base de datos.
      - MYSQL_PASSWORD=wordpress123 #La contraseña del usuario anteriormente establecido
    volumes:
      - wp_db:/var/lib/mysql #Establecemos la ruta donde se establecerán todos estos datos.
    restart: unless-stopped #Establecemos 'unless-stopped' para que el servicio se reinicie en caso de que no se haya detenido el mismo.
  
  wordpress:
    image: wordpress:6-apache #Establecemos la versión de wordpress a utilizar.
    ports:
      - "8082:80" #Establecemos el puerto 8082 para esta actividad.
    environment: #Al igual que en el servicio de db, establecemos las variables de entorno.
      - WORDPRESS_DB_HOST: db #Nombre del host
      - WORDPRESS_DB_NAME: wordpress #Nombre de la base de datos
      - WORDPRESS_DB_USER: wordpress #Nombre del usuario
      - WORDPRESS_DB_PASSWORD: wordpress123 #Contraseña del usuario
    volumes:
      - wp_files:/mnt/data #Establecemos la ruta donde estarán estos datos.
    restart: unless-stopped #Mismo caso que en db.
  
volumes: #Establecemos el servicio de 'volumes' para la persistencia de los datos en caso de que la aplicación sea detenida.
  wp_db:
  wp_files:
```
### Servicio ejecutandose:
![alt text](image.png)

### Integrante: Gonzalo Maturana