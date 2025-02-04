Welcome to the Docker-Compose-ElasticSearch-Kibana wiki!

## 1️⃣ Como se levantan los servicios

Para levantar los servicios y ejecutar el docker-compose utiliza este comando:
> ***```docker-compose up -d```***

Que significa cada flag del comando:

***```-d```*** : Ejecuta los logs en segundo plano.
***```--build```*** : Re-construye las imágenes (solo si es necesario, por ejemplo, si cambiaste alguna configuración en el Dockerfile).

---

## 2️⃣ Como me conecto a elastic
Accede a **localhost:9200** y utiliza estas credenciales.
> user : ***elastic***
> pass: ***elastic***

Y te aparecerá algo similar a esta imagen
![alt text](image.png)

---

## 3️⃣ Configuracion usuario interno Kibana

Usuario de conexion interna entre kibana y elastic:
> user: ***kibana_system***

Para modificar la contraseña del usuario interno de kibana tienes que realizar estos pasos:

- Acceder al contenedor y a su terminal.
- Ejecutar el comando de cambio de password del user kibana_system
> ***```elasticsearch-reset-password -u kibana_system -i```***


#### Mi recomendacion 
*Puedes ejecutar el comando desde fuera con este comando*
> ***```docker exec -it elasticsearch elasticsearch-reset-password -u kibana_system -i```***

Te aparece un mensaje como este :
![alt text](image-2.png)

Aceptamos con ***```y```***

Y tendremos que introducir la contraseña que deseemos para nuestro usuario interno de kibana aqui:

![alt text](image-3.png)

*La imagen muestra que el cambio se ha realizado correctamente*

---

## 4️⃣ Modifica el docker-compose.yml

Modifica la variable señalada en la imagen con el valor introducido en el paso anterior.
![alt text](image-1.png)

---

## 5️⃣ Reinicia el contenedor para aplicar los cambios

Si solo necesitas reiniciar el servicio sin eliminar imágenes, usa:
> ***```docker-compose down```***

> ***```docker-compose up -d```***

Si realmente deseas eliminar todas las imágenes y los contenedores, (lo que está bien si deseas empezar de nuevo) el comando mas adecuado es este:
***```docker-compose down --rmi all```***
Si deseas eliminar las imágenes este comando eliminará todas las imágenes descargadas y las volverá a descargar.



---

### Acceder a la interfaz grafica de kibana

Para conectarte a traves de la ***interfaz web de kibana*** utiliza el ***usuario*** que utilizas en el ***paso anterior***.

Accede a ***localhost:5601*** e introduce el usuario del paso 1.


### Si en algun momento quieres eliminar el volumen persistente.

Tienes que detener el contenedor con el comando:
>***```docker-compose down --rmi all -v```***

Este comando elimina los contenedores, las imágenes y los volúmenes asociados, lo que es útil si deseas eliminar todos los datos de Elasticsearch.

### Para ver los logs del contenedor
Para ver los logs de algun contenedor en concreto puedes usar este comando 
> ***```docker logs -f \<nombre_contenedor>```***

