# Central de Analítica (HistoricalSalesNZ)

| Dato | Valor |
|---|---|
| Qué es | Ventas históricas y presupuesto de Canon NZ sobre el DW, con tableros de Superset incrustados |
| Dirección | **https://analitica.corp.cmex.canon.com:8086** · Estudio (Superset de autores) **https://estudio.corp.cmex.canon.com:8087** (`.env`: `SUPERSET_ESTUDIO_URL`) |
| Repositorio | `CMEXmx/HistoricalSalesNZ`, rama `main` |
| VM | `central-analitica` · 10.10.0.10 · 6 vCPU · 16 GB fija · 200 GB · usuario `data-admin` |
| Carpeta | `/opt/central-analitica` |
| Puertos | 8086 → nginx :80 (app) · 8087 → nginx :8091 (Superset). Nada más publicado |
| Firewall | Servidor: regla `Central Analitica 8086-8087` (Domain) · VM: `ufw` 22 desde 10.10.0.0/24, 8086, 8087 |
| HTTPS | Certificado de la CA interna (analitica + canonapps + estudio), vence **2028-12-29**, en `/etc/canonapps/tls`; `.env`: `TLS_DIR`, `COOKIE_SECURE=true`, URLs `https://` |
| Despliegue | Jenkins › job de Central Analitica › **Construir ahora** (llave `deploy_central`, script `/usr/local/bin/desplegar-central-analitica`) |
| Instalar a mano | `cd /opt/central-analitica && bash instalar.sh` · prueba en seco: `bash instalar.sh revisar` |
| Guías de la app | `DEPLOY.md` (instalar) · `docs/OPERACION.md` (actualizar, restaurar) · `docs/VISTAS_DEL_DW.md` |
| Atajo | `ca` = `docker compose -f docker-compose.yml -f docker-compose.prod.yml` (alias en `~/.bashrc` de `data-admin`, desde 2026-12-30) |

## Servicios

| Contenedor | Qué hace | Redes |
|---|---|---|
| nginx | Única puerta (app y Superset), HTTPS | borde |
| web | Next.js (BFF) | borde, app |
| api | FastAPI | app |
| db | SQL Server 2022 **Express** (base `CentralAnalitica`: borradores, cargas, bitácora) | app |
| superset | Tableros (autores y tableros incrustados) | borde, app, superset_meta |
| superset-db | PostgreSQL de metadatos de Superset | superset_meta (sin internet) |
| db-init | Migraciones (corre y termina) | app |

## Datos externos

| Qué | Dónde | Cuenta |
|---|---|---|
| DW (lectura, esquema `bi`) | 192.168.3.44 | `cmex_dw_powerbi` (app y Superset) |
| DW (escritura: carga mensual, presupuesto) | 192.168.3.44 | `cmex_dw` **temporal** (dueña del DW) → pasar a `hs_dw_carga` |
| Seguridad (usuarios, roles, espacios) | 192.168.3.44, base `cmex_analytics_iam` | Cuenta propia de la app |
| Empleados (RH) | `LNMEXDB1.corp.cmex.canon.com\MSSQLSERVERDEV` (producción pese al nombre; SQL 2012) | Cuenta de lectura; **TLS heredado aceptado** (`EMP_TLS_HEREDADO_ACEPTADO=si`) hasta que TI parche el SQL |
| Directorio Activo | `corp.cmex.canon.com:389` | Login con usuario de Windows |
| Correo | Relay SMTP interno | Avisos al compartir |

## Particularidades

- **Vistas del DW:** si una versión cambia las vistas del esquema `bi`, el instalador pide escribir `SI`; desde
  Jenkins no se puede, así que ese despliegue se hace **a mano** en la VM.
- **Tableros incrustados:** Superset guarda la dirección de la app autorizada para incrustar cada tablero. El
  instalador la actualiza sola al final (`app.herramientas.dominio_tableros`). Si cambia la dirección de la app y
  un tablero da *403*, correr:
  `docker compose -f docker-compose.yml -f docker-compose.prod.yml run --rm -T --no-deps api python -m app.herramientas.dominio_tableros`
- **Rentabilidad:** costo, utilidad y margen solo con el rol **«Ver rentabilidad»** en el espacio (se suma a los otros
  roles). Tras asignarlo, la persona recarga la app o vuelve a entrar a «Estudio».
- **Estudio con su propio nombre:** el iframe de los tableros (pase de invitado) y el Estudio (sesión de autor) son
  el mismo Superset; si comparten nombre, la cookie de uno pisa la del otro → «Acceso denegado» y, por los reintentos
  de login, *429*. Por eso el Estudio usa `estudio.corp…` y el límite de nginx solo cuenta el `POST` de login.
- **Datasets de los tableros:** solo **físicos** (una vista en el esquema `bi`). Un dataset virtual (SQL) aparece
  vacío en la app: Superset filtra la vista de abajo, que no está en el pase del tablero.
- **Administradores iniciales:** J00853, J02111, J02076.
- **Aviso esperado:** `The "BI_DB_PASSWORD" variable is not set` (opcional, sin efecto).

## Respaldos

| Qué | Dónde | Cuándo |
|---|---|---|
| Base de la app, Superset y `.env` | `/respaldos/central-analitica` (30 días) · log `~/respaldo-analitica.log` | Diario 02:30 |
| VM completa | Arcserve → `\\SIS-2171` | Diario 21:00 |
