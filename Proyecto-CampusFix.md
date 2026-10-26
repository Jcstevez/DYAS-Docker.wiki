# Dockerfile del proyecto: CampusFix

Proyecto: https://github.com/Jcstevez/CampusFix (Java 21 con Maven, H2 en memoria, endpoint `/salud`).

## Qué hizo cada quien
- **Dockerfile multi-stage y `.dockerignore`:** los hizo mi compañero Carvaa-7 (commit `6b4a6b8`, PR #5). Los reviso y los pruebo aquí con evidencia propia.
- **Mi aporte (PR #6):** corrección del `HEALTHCHECK`, `docker-compose.yml`, `.env.example` y `.env` en `.gitignore`.

## Cómo está construido
- Etapa `build` (Maven): copia primero `pom.xml` y descarga las dependencias, y luego el código. Usa `--mount=type=cache` para no repetir la descarga.
- Etapa final: solo el JRE, el jar y las librerías. No lleva Maven ni código fuente.
- Usuario `app` sin privilegios y `HEALTHCHECK` sobre `/salud`.

## Prueba de la imagen
`docker build --check` sin advertencias y build de la imagen:

![check](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/24-campusfix-build-check.png)
![build 1](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/25-campusfix-build-inicio.png)
![build 2](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/26-campusfix-build-final.png)

El contenedor queda `healthy`, corre como `uid=999(app)` y responde:

![healthy y uid](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/27-campusfix-healthy-uid.png)
![/salud](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/28-campusfix-salud.png)
![aplicación](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/29-campusfix-app.png)

## Hallazgo: el HEALTHCHECK tenía el puerto fijo
Con `PORT=9090` en el `.env`, la aplicación funcionaba, pero el contenedor quedaba `unhealthy`. El log del healthcheck mostraba:

    curl: (7) Failed to connect to localhost port 8080 after 0 ms: Couldn't connect to server

La app escucha en el puerto de `PORT`, pero el `HEALTHCHECK` consultaba siempre el 8080.

![app en el 9090](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/30-campusfix-compose-9090-navegador.png)

**Corrección** (una línea del Dockerfile):

    CMD curl -fsS http://localhost:${PORT:-8080}/salud || exit 1

Con el cambio, el contenedor queda `healthy` en el puerto 9090:

![healthcheck arreglado](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/32-campusfix-healthcheck-arreglado.png)

## Compose y variables
`docker-compose.yml` tiene un solo servicio (`app`), porque la base de datos H2 va en memoria. El puerto sale de la variable `PORT`, con 8080 por defecto. El `.env` queda fuera del repositorio y `.env.example` documenta cómo crearlo.

## Pull request
![PR 6](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/33-campusfix-pr6.png)
El PR #6 se mezcló en `main` de CampusFix (commit `9c10d51`):

![PR 6 mezclado](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/34-campusfix-pr6-merged.png)
