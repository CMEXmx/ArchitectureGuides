# Business Trip (Viajes Canon) — por desplegar

| Dato | Valor planeado |
|---|---|
| Qué es | Solicitud, aprobación, compra y comprobación de viajes de trabajo |
| Dirección | **https://viajes.corp.cmex.canon.com:8088** |
| Repositorio | `CMEXmx/BusinessTrip` (privado: clonar con deploy key, no por HTTPS) |
| VM | `viajes` · 10.10.0.13 · **4 vCPU · 8 GB** (ClamAV usa hasta 3 GB) · 100 GB · usuario `viajes-admin` |
| Carpeta | **`/srv/bt`** (obligatoria: sus scripts de respaldo la usan) |
| Puertos | Dentro de la VM `HTTP_PORT=80`; afuera **8088** → NAT `8088 → 10.10.0.13:80` |
| Firewall | Servidor: regla `Viajes 8088` (Domain) · VM: `ufw` 22 desde 10.10.0.0/24 y 80 |
| DNS | CNAME `viajes` → canonapps |
| Guía de la app | `business-trip/DEPLOY.md` (secciones 6–11) |

## Pendientes antes de desplegar

| # | Pendiente | Detalle |
|---|---|---|
| 1 | **Employee (SQL 2012)** | Business Trip **rechaza `OPENSSL_CONF` en producción** (`api/app/core/config.py`). Aplicar el mismo cambio que la analítica (aceptación explícita `EMP_TLS_HEREDADO_ACEPTADO=si` + solo el archivo del repo) o que TI parche `LNMEXDB1` |
| 2 | **`APP_BASE_URL`** | En `.env.produccion` dice `http://192.168.3.58:8086`: cambiar a `https://viajes.corp.cmex.canon.com:8088` (va en los enlaces de los correos) |
| 3 | **Cuenta de la app en SQL** | Crear `svc_businesstrip` (la crea el DBA); mientras, `APP_DB_PERMITIR_DUENO=true` (riesgo aceptado) |
| 4 | **HTTPS** | Revisar cómo el nginx de Business Trip monta el certificado; llevarlo al patrón `modo-http`/`modo-https` + `TLS_DIR` ([estándar nginx](../../infraestructura/03-estandar-nginx.md)) y pedir el certificado de `viajes` |
| 5 | **Comando de instalación** | Hoy: `docker compose -f docker-compose.yml build api web nginx db-init && docker compose up -d` (DEPLOY 7.5). Ideal: un `instalar.sh` con modo `revisar` ([requisitos](../04-requisitos-de-una-app.md)) |
| 6 | **Imagen de ClamAV** | Fijada por digest: si falla al bajar, etiqueta concreta + digest vigente |

## Salidas extra de red

- `database.clamav.net:443` (firmas del antivirus).
- Relay SMTP interno (correos del flujo).
- API de Maestros Contables (centros de costo).

## Respaldos

- La app: DEPLOY sección 9 (archivos subidos y `.env`).
- La VM: Arcserve la incluye sola por estar en H:.

## Pasos

Guía [01-app-nueva-en-hyper-v.md](../01-app-nueva-en-hyper-v.md) con estos valores; el registro en Jenkins usa la
llave `deploy_viajes` y el script `/usr/local/bin/desplegar-viajes` (sección 14).
