# Requisitos del repositorio de una app

Lo que el **repositorio** de una app debe traer para desplegarse en el servidor igual que las demás. Si falta algo de
esta lista, la app no está lista para producción.

## 1. Archivos obligatorios

| Archivo | Contenido |
|---|---|
| `README.md` | Qué hace la app, quién la usa, cómo levantarla en desarrollo |
| `DEPLOY.md` | Instalación en el servidor **paso a paso**, corta, con comandos copiables (ejemplo: `HistoricalSalesNZ/DEPLOY.md`) |
| `docs/OPERACION.md` | Actualizar, regresar de versión, restaurar respaldos, riesgos aceptados vigentes |
| `docker-compose.yml` | Base y desarrollo, con el endurecimiento estándar |
| `docker-compose.prod.yml` | Producción encima de la base (`name:` fijo, solo nginx publica, logs con rotación) |
| `instalar.sh` | Instalador repetible con modo `revisar` |
| `.env.example` | **Todas** las variables, vacías y comentadas; ninguna con valor real |
| `infra/nginx/` | `Dockerfile`, `nginx.conf`, `modo-http/` y `modo-https/` |
| `infra/respaldo/respaldar.sh` | Respaldo verificado de lo que vive en la VM |
| `.gitignore` | Incluye `.env`, `.env.*` (salvo `.env.example`), llaves y certificados |

## 2. El instalador (`instalar.sh`)

| Debe | Ejemplo |
|---|---|
| Correr desde su carpeta y con `set -euo pipefail` | `cd "$(dirname "$0")"` |
| Revisar Docker y la versión de Compose | `≥ 2.24` |
| Revisar que **existan** las variables obligatorias del `.env` y su **coherencia** | URLs con el puerto correcto; `https://` + `COOKIE_SECURE=true` si hay `TLS_DIR` |
| Detenerse **antes de cambiar nada** si algo está mal, con un mensaje que diga qué corregir | `[ALTO] HSNZ_APP_URL debe terminar en :8086 (APP_PORT).` |
| Construir y **probar la configuración** antes de reemplazar lo que corre | `nginx -t` con el certificado montado |
| Correr migraciones de forma **idempotente** (sigue donde se quedó) | Servicio `db-init` |
| Pedir confirmación humana para lo peligroso | Cambios en un DW de producción → escribir `SI` |
| Encender y **comprobar** que cada servicio responde | `curl` a `/login` y `/health` |
| Terminar con `LISTO` y las direcciones | Para que Jenkins y la persona lo vean |
| Nunca imprimir contraseñas | Leer el `.env` sin mostrar valores |
| Modo `revisar` | Comprueba conexiones y pendientes **sin cambiar nada** |

## 3. Configuración por variables

- Puertos, direcciones, nombres de bases y servidores: **variables**, nunca escritos en el código.
- Direcciones públicas con el **nombre DNS** (`https://<app>.corp.cmex.canon.com:<puerto>`), no con IPs.
- Las excepciones de seguridad (p. ej. TLS heredado hacia un SQL viejo) solo se activan con una variable de
  **aceptación explícita** (`…_ACEPTADO=si`), quedan en el log como advertencia y están en `docs/OPERACION.md`.
- Modo de producción (`ENVIRONMENT=production`): la app rechaza configuraciones inseguras (cookies sin `Secure` con
  HTTPS, modos de depuración, bypass de login).

## 4. Seguridad en el código

| Requisito | Detalle |
|---|---|
| Login | Directorio Activo; nunca guardar contraseñas; límite de intentos (nginx) |
| Sesión | Cookies `HttpOnly`, `SameSite`, `Secure` con HTTPS |
| CSRF | Protección de origen en los endpoints que cambian datos |
| API interna | No publicada; el navegador solo habla con el web (BFF) |
| Base de datos | Cuenta propia con el mínimo permiso; migraciones con una cuenta distinta solo al instalar |
| Cabeceras | CSP en la app; el resto en nginx |
| Dependencias | Versiones fijas (lockfiles) e imágenes con digest |
| Bitácora | Acciones sensibles (permisos, publicaciones, cargas) con quién y cuándo |

## 5. Salud y operación

- Endpoint de salud (p. ej. `/api/v1/salud`, `/health`) usado por el `healthcheck` del compose y por el instalador.
- Logs a la salida estándar (los recoge Docker, con rotación).
- Herramientas de operación como módulos que se corren con `docker compose run --rm …` (p. ej. dar de alta el primer
  administrador, revisar conexiones, re-sincronizar datos).
- Respaldo que **verifica** lo que genera y conserva N días.

## 6. Checklist antes del primer despliegue

- [ ] Todos los archivos de la sección 1.
- [ ] `bash instalar.sh revisar` pasa en un servidor de prueba.
- [ ] Estándares de [Docker](../infraestructura/02-estandar-docker.md) y [nginx](../infraestructura/03-estandar-nginx.md) cumplidos.
- [ ] HTTPS probado con un certificado de prueba (modo `modo-https`).
- [ ] Respaldo probado y una restauración hecha en desarrollo.
- [ ] `docs/OPERACION.md` con riesgos aceptados al día.
- [ ] Cuentas de bases de datos pedidas al DBA con el mínimo permiso.
- [ ] Ficha de la app en [apps/](apps/README.md).
