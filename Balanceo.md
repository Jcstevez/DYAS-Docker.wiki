# Balanceo de carga con Traefik

`docker-compose.traefik.yaml` agrega `traefik:v3.7` delante de `web`. Traefik descubre los contenedores por **labels** y por el socket de Docker, sin configuración manual. El punto de entrada es el puerto 4000 y el dashboard está en el 8080.

Se levantó con cinco réplicas:

    docker compose -f docker-compose.traefik.yaml up -d --scale web=5

![5 réplicas healthy](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/14-traefik-5-replicas-healthy.png)

## Evidencia de que reparte las peticiones
Cada réplica responde con un hostname distinto:

![hostname 1](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/15-hostname-1.png)
![hostname 2](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/16-hostname-2.png)
![hostname 3](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/17-hostname-3.png)

Prueba con 20 peticiones seguidas y cómo se distribuyeron entre las réplicas:

![20 peticiones](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/18-distribucion-20-peticiones.png)

El dashboard de Traefik muestra los 5 servidores del servicio:

![dashboard](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/19-dashboard-traefik-5-servers.png)