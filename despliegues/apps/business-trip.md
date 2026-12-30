# Business Trip (Viajes Canon) — lista para desplegar

El código quedó preparado el 2026-12-30: instalador, HTTPS y configuración de producción. Falta lo del servidor y lo
que hay que pedir (abajo).

| Dato | Valor |
|---|---|
| Qué es | Solicitud, aprobación, compra y comprobación de viajes de trabajo |
| Dirección | **https://viajes.corp.cmex.canon.com:8088** |
| Repositorio | `CMEXmx/BusinessTrip` (privado: clonar con deploy key, no por HTTPS) |
| VM | `viajes` · 10.10.0.13 · **4 vCPU · 8 GB** (ClamAV usa hasta 3 GB) · 100 GB · usuario `viajes-admin` |
| Carpeta | **`/srv/bt`** (obligatoria: sus scripts de respaldo la usan), del usuario `viajes-admin` |
| Puertos | Dentro de la VM `HTTP_PORT=80`; afuera **8088** → NAT `8088 → 10.10.0.13:80` |
| Firewall | Servidor: regla `Viajes 8088` (Domain) · VM: `ufw` 22 desde 10.10.0.0/24 y 80 |
| DNS | CNAME `viajes` → canonapps |
| Certificado | CA interna, `CN=viajes.corp.cmex.canon.com`, en `/etc/canonapps/tls` de la VM ([04-tls-certificados.md](../../infraestructura/04-tls-certificados.md)) |
| Instalar / actualizar | `bash instalar.sh` (prueba en seco: `bash instalar.sh revisar`) |
| Jenkins | Llave `deploy_viajes`, script `/usr/local/bin/desplegar-viajes` con `bash instalar.sh` (guía, sección 14) |
| Guía de la app | `business-trip/DEPLOY.md` (secciones 6, 7.2–7.5, 8–13) |

## Configuración (`/srv/bt/.env`)

Desarrollo tiene un `.env.produccion` casi lleno (no está en git): se copia a la VM como `/srv/bt/.env` por un canal
seguro, nunca por correo ni chat. Valores de esta instalación:

| Variable | Valor |
|---|---|
| `BT_VERSION` | Vacía: la llena `instalar.sh` con el commit |
| `COMPOSE_PATH_SEPARATOR` / `COMPOSE_FILE` | `:` / `docker-compose.yml:docker-compose.prod.yml` |
| `HTTP_PORT` | `80` |
| `TLS_DIR` / `COOKIE_SECURE` | `/etc/canonapps/tls` / `true` |
| `APP_BASE_URL` | `https://viajes.corp.cmex.canon.com:8088` |
| `DB_HOST` / `DB_NAME` | `192.168.3.44` / `cmex_businesstrip` |
| `EMP_DB_SERVER` / `EMP_DB_PORT` | `LNMEXDB1.corp.cmex.canon.com\MSSQLSERVERDEV` / `1433` |
| `OPENSSL_CONF` / `EMP_TLS_HEREDADO_ACEPTADO` | `/app/tls/openssl-legacy-qa.cnf` / `si` (Employee en SQL 2012 sin TLS 1.2; riesgo aceptado) |
| `MAESTROS_API_URL` | `http://192.168.3.58:8087/v1` (Maestros ya está desplegado ahí) |

`instalar.sh` no avanza mientras quede un valor con `<…>` (hoy: `EMP_DB_USER` y `EMP_DB_PASSWORD`).

## Pendientes antes de desplegar (fuera del código)

| # | Pendiente | Quién |
|---|---|---|
| 1 | **Usuario de solo lectura de Employee** (`EMP_DB_USER`/`EMP_DB_PASSWORD`): puede ser el mismo de la Central de Analítica; sale del gestor de contraseñas | Responsable / DBA de RH |
| 2 | **Cuenta `svc_businesstrip`** (solo rol `bt_app`). Mientras, `APP_DB_PERMITIR_DUENO=true` (riesgo aceptado) | DBA |
| 3 | **Base `cmex_businesstrip` vacía** en 192.168.3.44 (la actual tiene datos de prueba) | DBA |
| 4 | **Llave pública de BT** en `CONSUMIDORES` del `.env` de Maestros (192.168.3.58): `bt:lectura+escritura:<pública>` (la pública está al final del `.env.produccion`) | Responsable de Maestros |
| 5 | **Certificado** de `viajes.corp.cmex.canon.com` | Quien despliega (guía, sección 13) |
| 6 | **Relay SMTP** autorizado para la IP de salida del servidor (192.168.3.83) | TI (correo) |
| 7 | Decidir `SMTP_BYPASS_TO` para las primeras pruebas (vacío = correos reales) | Responsable |

## Salidas de red de la VM

| Hacia | Puerto |
|---|---|
| 192.168.3.44 (SQL Server de la app) | 1433 |
| LNMEXDB1 (Employee) | 1433 |
| corp.cmex.canon.com (Active Directory) | 389 |
| VA-App-Mail.cusa.canon.com (correo) | 25 |
| 192.168.3.58 (API de Maestros) | 8087 |
| database.clamav.net (firmas del antivirus) | 443 |
| GitHub (`ssh.github.com`), Docker Hub, PyPI, npm, Debian | 443 (al construir) |

`bash instalar.sh revisar` las prueba todas menos las de construir.

## Riesgos aceptados de esta instalación

- TLS heredado hacia Employee (SQL Server 2012 RTM).
- Maestros por HTTP (llamadas firmadas, datos sin cifrar en la red interna). Se cierra con HTTPS en Maestros o con un
  API gateway.
- La app entra con la cuenta `db_owner` hasta tener `svc_businesstrip`.
- Active Directory por LDAP 389.

## Respaldos

- La app: `DEPLOY.md` sección 9 (archivos subidos y `.env`; cron `infra/scripts/cron` → `/etc/cron.d/`).
- La base: el DBA de 192.168.3.44.
- La VM: Arcserve la incluye sola por estar en H:.

## Pasos

1. Guía [01-app-nueva-en-hyper-v.md](../01-app-nueva-en-hyper-v.md), secciones 1–12, con los valores de arriba
   (VM, red, `ufw`, Docker, deploy key de GitHub, clonar en `/srv/bt`, `.env`).
2. Certificado: sección 13 de la guía.
3. `cd /srv/bt && bash instalar.sh revisar` → todo `OK`.
4. `bash instalar.sh` → `LISTO`.
5. Jenkins: sección 14 de la guía con `bash instalar.sh` como comando de instalación.
6. Respaldo de la app: `DEPLOY.md` sección 9.
7. Primer día dentro de la app: `DEPLOY.md` sección 8.
8. Desde otra PC: `https://viajes.corp.cmex.canon.com:8088` abre sin aviso y `http://…` redirige a `https://`.
