# Imágenes propias

## Paso 1: hello-world
Imagen mínima sobre `busybox:1.37`. Con `docker history` se ve una capa por instrucción.

![build hello](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/01-build-hello.png)
![history](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/02-images-history.png)

## friendlyhello (Flask + Redis)
Buenas prácticas aplicadas en el Dockerfile:
- Base `python:3.14-slim` con versión fija.
- Dependencias (`requirements.txt`) antes del código, para aprovechar la caché.
- `.dockerignore` para no copiar `data/`, `.git`, experimentos ni caché de Python.
- Usuario sin privilegios (`useradd app` + `USER app`).
- `HEALTHCHECK` y servidor `gunicorn` en vez del servidor de desarrollo.

`docker build --check` no reporta advertencias:

![check](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/03-check-sin-advertencias.png)
![build](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/04-build-friendlyhello.png)

El contenedor queda `healthy` y corre como un usuario normal, no como root:

![ps healthy y uid](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/05-docker-ps-healthy-uid.png)

Sin Redis disponible (antes de usar Compose), así se ve la aplicación:

![navegador sin redis](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/06-navegador-sin-redis.png)