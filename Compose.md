# Docker Compose

`friendlyhello/docker-compose.yaml` levanta dos servicios:
- **web**: la imagen construida desde el Dockerfile.
- **redis**: `redis:8.8` con un volumen `./data:/data` y su propio healthcheck.

`web` usa `depends_on` con `condition: service_healthy`, así que no arranca hasta que Redis responda.

![up y ps healthy](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/10-compose-up-ps-healthy.png)
![contador de visitas](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/11-contador-visitas.png)

## Persistencia
El contador sobrevive a un `docker compose down` y `up`, porque Redis guarda los datos en el volumen `./data`.

![down y up](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/12-compose-down-up-ps.png)
![el contador persiste](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/13-contador-persiste.png)

La carpeta `data/` está en `.gitignore`, porque son datos de ejecución y no código.