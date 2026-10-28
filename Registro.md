# Publicación en un registro

La imagen se publicó en Docker Hub como **`juanesot/friendlyhello`**, con dos tags: `0.1.0` (versión fija) y `latest`.

![docker images y push](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/20-docker-images-push.png)
![tags en Docker Hub](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/21-dockerhub-tags.png)

## Ejercicio 1: usar mi imagen desde el registro
`docker-compose.hub.yaml` usa `image: juanesot/friendlyhello:0.1.0` en lugar de construir la imagen en local. Así se comprueba que la imagen publicada funciona.

![compose con la imagen del registro](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/22-ejercicio1-compose-hub.png)
![navegador](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/23-ejercicio1-navegador.png)

El acceso a Docker Hub se hizo con un token de acceso personal, que luego se revocó.
## Ejercicio 2: usar la imagen de un compañero
Mi compañera Sofy publicó su imagen en Docker Hub como `sofyprmu/friendlyhello:0.1.0` (repositorio público). Copié `docker-compose.hub.yaml` a `docker-compose.companero.yaml` y cambié solo la línea `image:`. El resto (puertos, Redis con healthcheck y `depends_on` con condición) quedó igual.

Descargué su imagen y levanté el stack en un proyecto aparte (`-p companero`):

    docker pull sofyprmu/friendlyhello:0.1.0
    docker compose -f docker-compose.companero.yaml -p companero up -d

![pull de la imagen de Sofy](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/35-ejercicio2-pull-sofy.png)
![compose ps con la imagen de Sofy](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/36-ejercicio2-compose-ps-healthy.png)
![navegador](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/37-ejercicio2-navegador.png)

Funcionó sin cambios, porque su imagen escucha en el mismo puerto (8000) y usa la misma forma de conectarse a Redis que la mía. Esto confirma que una imagen publicada se puede usar sin tener su código fuente. El contador parte de un valor alto porque el volumen `./data` de Redis es el mismo de mis pruebas anteriores.
