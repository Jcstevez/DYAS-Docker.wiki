# Caché de capas

Docker guarda cada instrucción del Dockerfile como una capa y la reutiliza (`CACHED`) mientras ese paso y los anteriores no hayan cambiado. En cuanto una capa cambia, se vuelven a construir ella y todas las que vienen después.

## Orden correcto (el del Dockerfile de `friendlyhello`)
Primero se copia `requirements.txt`, se instalan las dependencias y solo al final se copia el código. Al cambiar `app.py`, las capas de dependencias salen como `CACHED`.

![build inicial](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/04-build-friendlyhello.png)
![cache con orden correcto](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/07-cache-con-orden-correcto.png)

## Orden malo (`experimentos/Dockerfile.orden-malo`)
Aquí `COPY . .` va **antes** de `pip install`. Cualquier cambio en el código invalida esa capa y obliga a reinstalar las dependencias.

![rebuild orden malo](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/08-rebuild-orden-malo.png)
![rebuild orden correcto](https://raw.githubusercontent.com/Jcstevez/DYAS-Docker/main/docs/capturas/09-rebuild-orden-correcto.png)

## Comparación de tiempos
Cambiando el mismo texto en `app.py` en los dos casos:

| Caso | Tiempo de construcción | `pip install` |
|---|---|---|
| Primer build | 14,6 s | 7,6 s |
| Rebuild con orden correcto | **1,7 s** | `CACHED` |
| Rebuild con orden malo | **10,5 s** | 7,3 s (se reinstala) |

Con el orden correcto, el rebuild es unas 6 veces más rápido. La diferencia es casi exactamente el tiempo de `pip install`, que es lo que se reutiliza. En un proyecto donde cambia el código muchas veces al día, ese tiempo se paga en cada build.

> **Nota:** la captura 07 es de una corrida anterior (21/10, 3,86 s medidos con `Measure-Command`) y la comparación de la tabla usa las capturas 08 y 09, hechas con el mismo cambio en `app.py`.
