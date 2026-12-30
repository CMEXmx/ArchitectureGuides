# Estándar Docker

Cómo se arma el Docker de una app para que sea segura, reproducible y se despliegue igual que las demás.
Ejemplo vivo: el repositorio **HistoricalSalesNZ** (Central de Analítica).

## 1. Dos archivos de compose

| Archivo | Para qué |
|---|---|
| `docker-compose.yml` | **Base** y desarrollo: servicios, redes, endurecimiento, puertos de desarrollo |
| `docker-compose.prod.yml` | **Producción**, se aplica encima: imágenes construidas, sin código montado, puertos de producción, logs con rotación |

En producción siempre se usan los dos:
```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml <comando>
```
Atajo recomendado en la VM (`~/.bashrc`):
```bash
alias ca='docker compose -f /opt/<app>/docker-compose.yml -f /opt/<app>/docker-compose.prod.yml'
```
El compose de producción usa `!override` y `!reset` para quitar lo de desarrollo: requiere **Docker Compose ≥ 2.24**.
Fija `name:` en producción (prefijo de contenedores y volúmenes) y **no lo cambies** después de instalar: los
volúmenes quedarían atrás.

## 2. Endurecimiento de cada contenedor

Bloque común, reutilizado con un ancla YAML:
```yaml
x-seguro: &seguro
  read_only: true                          # disco del contenedor en solo lectura
  cap_drop: [ALL]                          # sin capacidades de Linux
  security_opt: ["no-new-privileges:true"] # no puede ganar privilegios
  pids_limit: 256                          # tope de procesos

services:
  web:
    <<: *seguro
    tmpfs: [/tmp, "/app/.next/cache:uid=10001,gid=10001"]   # lo que necesite escribir va a memoria
    mem_limit: 512m
```

| Regla | Cómo |
|---|---|
| **Nadie corre como root** | `USER` en cada `Dockerfile` (p. ej. `USER app`, nginx `USER 101:101`); imágenes de terceros con `user: "70:70"` |
| Solo lectura | `read_only: true` + `tmpfs` para las carpetas que escriben |
| Sin capacidades | `cap_drop: [ALL]`; si algo de verdad necesita una, agregar **solo esa** con `cap_add` y comentario |
| Memoria acotada | `mem_limit` en cada servicio (una fuga no tumba la VM) |
| Base de datos | Solo con volumen con nombre; nunca carpetas del sistema |

## 3. Imágenes con versión fija

```dockerfile
# Versión exacta + digest: builds reproducibles. Para actualizar, cambiar ambos a propósito.
FROM python:3.12.16-slim-trixie@sha256:5b5fe805d3…
```
```yaml
image: mcr.microsoft.com/mssql/server:2022-CU28-GDR1-ubuntu-22.04@sha256:aa8b3d8c…
```

- **Nunca `latest`** ni etiquetas flotantes (`2022-latest`): el proveedor las mueve y, a veces, **borra el digest
  viejo** — la instalación deja de bajar la imagen (nos pasó con SQL Server).
- Etiqueta **concreta + digest**. Para obtener el digest vigente: `docker buildx imagetools inspect <imagen:etiqueta>`.
- Actualizar una imagen es un cambio de código revisado, no algo que pasa solo.

## 4. Redes: solo nginx da la cara

```yaml
networks:
  borde:                 # nginx y lo que nginx publica
  app:                   # web, api, bases
  superset_meta:
    internal: true       # sin salida a internet
```

| Servicio | Redes | Puerto publicado |
|---|---|---|
| nginx | `borde` | **El único**: el de la app |
| web | `borde`, `app` | Ninguno |
| api | `app` | Ninguno (la llama el web por `http://api:8000`) |
| base de datos | `app` | **Ninguno** |

- En producción **solo nginx** tiene `ports:`. Los demás se quitan con `ports: !reset []`.
- Docker publica sus puertos **por fuera de `ufw`**: no publicar es la verdadera protección.
- Redes que no necesitan internet: `internal: true`.

## 5. Arranque ordenado y salud

```yaml
  db:
    healthcheck:
      test: ["CMD-SHELL", "…consulta mínima…"]
      interval: 10s
      retries: 10
  api:
    depends_on:
      db:
        condition: service_healthy
      migraciones:
        condition: service_completed_successfully
```

- Cada servicio con estado tiene `healthcheck`; quien depende de él espera `service_healthy`.
- Migraciones y tareas de una vez: servicio aparte que termina (`service_completed_successfully`).
- `restart: unless-stopped` en los servicios de larga vida.

## 6. Logs con rotación

En `docker-compose.prod.yml`, para todos:
```yaml
x-logs: &logs
  logging:
    driver: json-file
    options: { max-size: "20m", max-file: "5" }
```
Sin esto, los logs llenan el disco de la VM.

## 7. Configuración y secretos

| Regla | Detalle |
|---|---|
| Todo secreto en `.env` | Nunca en el código, en el compose ni en la imagen |
| `.env` no se versiona | En el repo va `.env.example` con todas las variables vacías y comentadas |
| Permisos | `chmod 600 .env`, dueño el usuario de la VM |
| Llegar a producción | Copiando el **archivo** `.env.produccion` (nunca pegando su texto) — ver despliegues/01, sección 9 |
| Variables obligatorias | El instalador revisa que existan y se detiene con un mensaje claro si falta alguna |
| Valores por omisión | Seguros: p. ej. `COOKIE_SECURE` por omisión `false` solo en desarrollo; el instalador exige coherencia con HTTPS |

## 8. Volúmenes y datos

- Datos persistentes solo en **volúmenes con nombre** (`mssql_data`, `superset_db`). `docker compose down` los
  conserva; **`down -v` los borra**: nunca en producción.
- Para detener sin perder nada: `ca stop` / `ca up -d`.
- Los volúmenes viven en el disco de la VM y salen del servidor con Arcserve; además, la app los respalda con su
  script ([06-respaldos.md](06-respaldos.md)).

## 9. El instalador (`instalar.sh`)

Toda app trae un instalador que se puede **repetir sin romper nada**. El de la analítica es la referencia:

1. Revisa el servidor y el `.env` (variables, coherencia de URLs, puertos libres) y se **detiene antes de tocar nada**
   si algo está mal (`[ALTO] …`).
2. Construye las imágenes y prueba la configuración (p. ej. `nginx -t`) antes de reemplazar lo que corre.
3. Corre migraciones (siguiendo donde se quedó).
4. Enciende y comprueba que cada servicio responda.
5. Termina con `LISTO` y las direcciones.

Además trae un **modo de revisión** (`bash instalar.sh revisar`) que comprueba conexiones y pendientes sin cambiar nada.

## 10. Checklist de una app nueva

- [ ] `docker-compose.yml` + `docker-compose.prod.yml`, con `name:` fijo.
- [ ] Ancla de endurecimiento en todos los servicios; `USER` no root en cada `Dockerfile`.
- [ ] Imágenes con etiqueta concreta + digest.
- [ ] Solo nginx publica puerto en producción.
- [ ] `healthcheck` + `depends_on` con condición.
- [ ] `mem_limit` y logs con rotación.
- [ ] `.env.example` completo; `.env` fuera de git.
- [ ] `instalar.sh` repetible con modo `revisar`, y `DEPLOY.md`.
