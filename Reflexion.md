# Reflexión final

## ¿Qué diferencia hay entre una imagen y un contenedor? ¿Y entre un volumen y la capa de escritura del contenedor?
Una imagen es una plantilla de solo lectura formada por capas, como la que construí para `friendlyhello`. Un contenedor es una instancia en ejecución de esa imagen, con una capa fina de escritura encima. Puedo crear muchos contenedores de la misma imagen, como las 5 réplicas con Traefik.

Todo lo que se escribe en esa capa desaparece cuando se elimina el contenedor. Un volumen vive fuera del contenedor y sobrevive. En el taller lo comprobé: monté `./data:/data` para Redis, hice `docker compose down` y `up`, y el contador de visitas siguió donde estaba. (En mi caso es un directorio del equipo montado en el contenedor, no un volumen con nombre, pero para este efecto funciona igual.)

## ¿Por qué el orden de las instrucciones del Dockerfile afecta el tiempo de construcción?
Cada instrucción es una capa, y la caché se invalida desde la primera capa que cambia hacia abajo. Lo medí con el mismo cambio en `app.py`: con las dependencias antes del código, el rebuild tardó 1,7 s con `pip install` en `CACHED`; con `COPY . .` antes de `pip install`, tardó 10,5 s porque reinstaló todo. Por eso lo que cambia poco (dependencias) va arriba y lo que cambia mucho (código) va abajo. El Dockerfile de CampusFix hace lo mismo: copia primero el `pom.xml` y descarga las dependencias de Maven antes de copiar `src`.

## ¿Por qué 5 réplicas en una sola máquina no dan alta disponibilidad?
Las cinco réplicas comparten la misma máquina, el mismo motor de Docker y el mismo Traefik. Protegen contra la caída de un contenedor: el healthcheck lo marca como no saludable y Traefik deja de enviarle peticiones. Pero si se cae el equipo o Docker, se caen las cinco a la vez. Además, Traefik y Redis son una sola instancia cada uno, así que son puntos únicos de falla. Para alta disponibilidad se necesitan varias máquinas y componentes redundantes, no solo más contenedores. Lo que sí logré con las réplicas fue repartir la carga: en la prueba de 20 peticiones vi respuestas de distintos hostnames.

## ¿Qué riesgos de seguridad tiene una imagen que corre como root o que incluye herramientas de compilación?
Si alguien compromete una aplicación que corre como root, tiene privilegios de root dentro del contenedor, y cualquier configuración débil (volúmenes montados, sockets) puede ampliar el daño. Por eso mis imágenes usan un usuario sin privilegios y lo verifiqué con `docker exec ... id`, que dio `uid=999(app)`. Las herramientas de compilación (Maven, compiladores, gestores de paquetes) le dan al atacante más herramientas y aumentan el tamaño de la imagen y la cantidad de vulnerabilidades. Con el multi-stage de CampusFix, la imagen final solo lleva el JRE, el jar y las librerías. También noto que en el laboratorio Traefik monta `/var/run/docker.sock`, que da control amplio sobre Docker. Para un laboratorio es aceptable, pero en producción habría que limitarlo.

## Lo que aprendí en el proyecto
Al probar CampusFix con `PORT=9090` encontré que el `HEALTHCHECK` seguía consultando el puerto 8080 y el contenedor quedaba `unhealthy` aunque la aplicación funcionaba. Lo corregí para que use la variable `PORT`. Me enseñó que un healthcheck también es configuración y debe coincidir con cómo se ejecuta la app.