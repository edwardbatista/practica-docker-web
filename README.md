# Práctica: Dockerizar una aplicación web estática

# Eduardo Batista 22-0590

---

## 1. Objetivo
El objetivo de esta práctica es crear una imagen Docker basada en Ubuntu con Nginx y una aplicación web estática, publicar la imagen en Docker Hub y desplegarla usando Docker Compose.

---

## 2. Dockerfile

El `Dockerfile` utiliza Ubuntu como imagen base, instala Nginx y Git, y clona el repositorio de la aplicación web en el directorio `/var/www/html`.

```dockerfile
FROM ubuntu:latest

RUN apt-get update && \
    apt-get install -y nginx git && \
    rm -rf /var/lib/apt/lists/*

RUN rm -rf /var/www/html/* && \
    git clone https://github.com/josejuansanchez/2048 /var/www/html/

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

## 3. Creación de imagen Docker y etiquetas

```bash
docker build -t nginx-2048 .

#Verificamos si funcionó correctamente con el comando:
docker images

#Etiquetamos la imagen. Debemos asociarla con el usuario de DockerHub para subirla. En mi caso, el usuario es eddiejbc. Usamos dos etiquetas, 1.0 y latest para identificar la imagen:
docker tag nginx-2048 eddiejbc/nginx-2048:1.0
docker tag nginx-2048 eddiejbc/nginx-2048:latest

#Nuevamente, verificamos si funcionó correctamente con el comando:
docker images
```

## 4. Subida a DockerHub

```bash

#Primero, entramos a nuestra cuenta de DockerHub con el comando:

docker login

#En mi caso, no me pidió contraseña ya que mi cuenta de DockerHub fue creada con Google. No obstante, pudiera pedir contraseña al hacer el login. Se puede modificar para entrar con un token si es deseado.

#Finalmente, utilizamos el comando docker push para subir nuestra imagen a DockerHub.

docker push eddiejbc/nginx-2048:1.0
docker push eddiejbc/nginx-2048:latest