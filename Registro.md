# Publicación en un registro

La imagen se publicó en Docker Hub como **`juanesot/friendlyhello`**, con dos tags: `0.1.0` (versión fija) y `latest`.

![docker images y push](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/20-docker-images-push.png)
![tags en Docker Hub](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/21-dockerhub-tags.png)

## Ejercicio 1: usar mi imagen desde el registro
`docker-compose.hub.yaml` usa `image: juanesot/friendlyhello:0.1.0` en lugar de construir la imagen en local. Así se comprueba que la imagen publicada funciona.

![compose con la imagen del registro](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/22-ejercicio1-compose-hub.png)
![navegador](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/23-ejercicio1-navegador.png)

El acceso a Docker Hub se hizo con un token de acceso personal, que luego se revocó.