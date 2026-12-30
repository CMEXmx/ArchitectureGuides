# Observabilidad (Prometheus + Grafana + alertas por correo)

| | |
|---|---|
| Para qué | Ver **qué hace cada máquina y para qué es** (CPU, RAM, disco, contenedores), saber si **cada app responde** y cuándo **vence su certificado**, y **avisar por correo** cuando algo falla |
| Dirección | **https://grafana.corp.cmex.canon.com:8089** · tablero principal: **«Mapa de VMs»** (carpeta *canonapps*) |
| Dónde vive | VM `observabilidad` · 10.10.0.12 · 2 vCPU · 6 GB · disco 100 GB (LV de 96 GB) · usuario `observer-admin` |
| Instalación | Este repositorio, clonado en la VM en `/opt/guias` (deploy key de solo lectura). El stack corre desde `/opt/guias/herramientas/observabilidad/stack` |
| Certificado | `/etc/canonapps/tls/` (CA interna, `CN=grafana.corp.cmex.canon.com`), vence **2028-12-29** ([04-tls-certificados.md](../infraestructura/04-tls-certificados.md)) |
| Correo | Relay `VA-App-Mail.cusa.canon.com:25` con STARTTLS obligatorio · remitente `observabilidad@cusa.canon.com` |
| Estado | ✅ En uso desde 2026-12-30 |

**Índice:** [1. Cómo funciona](#1-cómo-funciona) · [2. Qué se vigila hoy](#2-qué-se-vigila-hoy) ·
[3. Archivos](#3-archivos-de-este-repositorio) · [4. Agregar una VM nueva de canonapps](#4-agregar-una-vm-nueva-de-canonapps) ·
[5. Agregar una app o dirección](#5-agregar-una-app-o-una-dirección-a-vigilar) ·
[6. Agregar un servidor de otra parte](#6-agregar-un-servidor-que-no-vive-en-canonapps) ·
[7. Alertas](#7-alertas-por-correo) · [8. Grafana: usuarios y tableros](#8-grafana-usuarios-y-tableros) ·
[9. Operación](#9-operación) · [10. Instalación desde cero](#10-instalación-desde-cero) ·
[11. Respaldo](#11-respaldo-y-restauración) · [12. Problemas conocidos](#12-problemas-conocidos) ·
[13. Pendientes](#13-pendientes)

---

## 1. Cómo funciona

```
                          Navegador ──https :8089──▶ obs-nginx (TLS) ──▶ Grafana (tableros, usuarios)
                                                                            │ consulta
VM observabilidad (10.10.0.12) ─ red Docker «obs» 172.30.0.0/24             ▼
  ┌───────────────────────────────────────────────────────────────── Prometheus ──alertas──▶ Alertmanager ──correo──▶ relay VA-App-Mail
  │ cada 30 s lee:                                                      │                                            (STARTTLS)
  │                                                                     │
  ├─ «desde adentro» (exportadores, hay que instalarlos en la máquina):  │
  │    VM central-analitica  10.10.0.10 ─ node-exporter :9100 · cAdvisor :8081
  │    VM jenkins            10.10.0.11 ─ node-exporter :9100 · cAdvisor :8081
  │    VM observabilidad     10.10.0.12 ─ node-exporter :9100 · cAdvisor :8081
  │    SIS-3007 (Hyper-V)    10.10.0.1  ─ windows_exporter :9182 (CPU, RAM, discos, Hyper-V)
  │
  └─ «desde afuera» (blackbox, no se instala nada en la máquina vigilada):
       abre cada dirección como un navegador del dominio: ¿responde? ¿en cuánto? ¿cuándo vence el certificado?
```

**Dos maneras de vigilar** — la diferencia más importante de esta guía:

| | Desde adentro (exportadores) | Desde afuera (blackbox) |
|---|---|---|
| Qué sabes | CPU, RAM, disco, red de la máquina; memoria y CPU **de cada contenedor** | Si la página responde, código HTTP, tiempo de respuesta, días para que venza el certificado |
| Qué se instala allá | node-exporter + cAdvisor (Linux) o windows_exporter (Windows) | **Nada** |
| Qué se necesita | Abrir 9100/8081 (o 9182) **solo** hacia Prometheus | Que desde canonapps se llegue a esa dirección |
| Cuándo usarlo | Máquinas que administramos | Cualquier app, incluso de otros equipos o servidores |

**Componentes y por qué cada uno:**

| Contenedor | Imagen (fija por digest) | Tope RAM | Para qué |
|---|---|---|---|
| `obs-prometheus` | `prom/prometheus:v3.17.0` | 2 GB | Lee las métricas cada 30 s, las guarda **30 días o 30 GB** (lo que llegue primero) y evalúa las alertas |
| `obs-blackbox` | `prom/blackbox-exporter:v0.30.0` | 128 MB | Prueba las direcciones de `sitios.yml` |
| `obs-alertmanager` | `prom/alertmanager:v0.35.1` | 128 MB | Agrupa las alertas y manda el correo (y el «Resuelto») |
| `obs-grafana` | `grafana/grafana:13.4.1` | 1 GB | Tableros y usuarios. Sin registro libre, sin anónimos, sin telemetría |
| `obs-nginx` | `nginx:1.30.8` | 128 MB | Único puerto publicado (8089, HTTPS). HSTS solo para el nombre `grafana` |
| `node-exporter` (cada VM) | `prom/node-exporter:v1.13.1` | 128 MB | Sistema de la VM |
| `cadvisor` (cada VM) | `ghcr.io/google/cadvisor:v0.62.0` | 256 MB | Cada contenedor de la VM |
| windows_exporter (SIS-3007) | MSI 0.32.2 (servicio de Windows) | — | Servidor físico y Hyper-V |

**Seguridad aplicada:** todos los contenedores con `cap_drop: ALL` (salvo cAdvisor, que necesita leer Docker),
`no-new-privileges`, sistema de archivos de solo lectura donde se puede y logs con rotación. Prometheus, Grafana,
blackbox y Alertmanager **no** publican puertos: solo nginx. Los exportadores escuchan **solo en la IP interna** y
`ufw` deja entrar al 9100 solo desde la VM de observabilidad. No se expone nada a internet.

---

## 2. Qué se vigila hoy

| Máquina / dirección | Desde adentro | Desde afuera |
|---|---|---|
| SIS-3007 (servidor físico) | ✅ windows_exporter | — |
| VM central-analitica | ✅ | `https://analitica…:8086/login`, `https://analitica…:8087/health` (Superset) |
| VM jenkins | ✅ | `https://jenkins…:8090/login` |
| VM observabilidad | ✅ | `https://grafana…:8089/api/health` |
| 192.168.3.58 (otro servidor) | ❌ (no es nuestro) | Maestros `http://…:8087/salud`, Business Trip `http://…:8086/login` |
| VM viajes (10.10.0.13) | Pendiente: líneas ya escritas y comentadas en `vms.yml` y `contenedores.yml` | Pendiente |

**Alertas** (detalle en la [sección 7](#7-alertas-por-correo)): máquina o sitio sin responder, certificado por vencer,
disco, RAM, CPU, contenedores reiniciándose o cerca de su tope de memoria.

---

## 3. Archivos de este repositorio

```
herramientas/observabilidad/
├─ stack/                                  ← corre en la VM observabilidad
│  ├─ docker-compose.yml                   ← los 5 contenedores
│  ├─ .env.example                         ← usuario/contraseña del admin de Grafana (el .env real NUNCA va a git)
│  ├─ nginx.conf                           ← HTTPS :8089
│  ├─ blackbox/blackbox.yml                ← módulos https_2xx (valida con la CA interna) y http_2xx
│  ├─ prometheus/
│  │  ├─ prometheus.yml                    ← qué lee y a dónde manda las alertas
│  │  ├─ objetivos/                        ← ★ LO QUE MÁS SE EDITA ★ (Prometheus los relee solo)
│  │  │  ├─ vms.yml                        ←   VMs Linux: node-exporter :9100
│  │  │  ├─ contenedores.yml               ←   VMs Linux: cAdvisor :8081
│  │  │  ├─ windows.yml                    ←   servidores Windows: windows_exporter :9182
│  │  │  └─ sitios.yml                     ←   direcciones que prueba blackbox
│  │  ├─ reglas/alertas.yml                ← las 11 alertas
│  │  └─ pruebas/alertas.test.yml          ← pruebas de las alertas (promtool)
│  ├─ alertmanager/
│  │  ├─ alertmanager.yml                  ← relay, agrupación y DESTINATARIOS
│  │  └─ plantillas/correo.tmpl            ← cómo se ve el correo (español)
│  └─ grafana/provisioning/
│     ├─ datasources/prometheus.yml        ← Prometheus y Alertmanager como fuentes
│     └─ dashboards/                       ← tablero «Mapa de VMs» (json/mapa-vms.json)
└─ exportadores/                           ← corre en CADA máquina vigilada
   ├─ docker-compose.yml                   ← node-exporter + cAdvisor (VMs de canonapps)
   └─ docker-compose.externo.yml           ← variante para servidores fuera de canonapps
```

**Etiquetas obligatorias** de cada objetivo (alimentan el tablero, los correos y las alertas):

| Etiqueta | Ejemplo | Para qué |
|---|---|---|
| `vm` | `jenkins` | Nombre corto de la máquina. **Debe ser igual** en `vms.yml`, `contenedores.yml` y `sitios.yml` para que el tablero junte todo en un renglón |
| `app` | `Jenkins` | Nombre que ve la gente |
| `funcion` | `Despliegues con un botón` | Para qué sirve (responde «¿qué hace esta VM?») |
| `responsable` | `Desarrollo` | Quién atiende si falla. Sale en el correo |
| `ambiente` | `produccion` / `pruebas` | Separar lo que importa de madrugada |

**Cómo llega un cambio a la VM** (siempre igual):

```
Tu PC: editar → commit → push   ─▶   VM observabilidad: cd /opt/guias && git pull --ff-only   ─▶   aplicar (tabla)
```

| Cambiaste | Cómo se aplica después del `git pull` |
|---|---|
| `objetivos/*.yml` | **Nada**: Prometheus los relee solo (en segundos; a lo más 5 min) |
| `reglas/*.yml` o `prometheus.yml` | `docker compose kill -s SIGHUP prometheus` (relee sin reiniciar) |
| `alertmanager/*` | `docker compose kill -s SIGHUP alertmanager` |
| Tablero `json/*.json` | Nada: Grafana lo relee solo |
| `datasources/*`, `docker-compose.yml`, `blackbox.yml`, `nginx.conf` | `docker compose up -d --force-recreate <servicio>` |

Todos los comandos de la VM se corren en `/opt/guias/herramientas/observabilidad/stack`.

---

## 4. Agregar una VM nueva de canonapps

Ejemplo: la VM `viajes` (10.10.0.13) de Business Trip, con la app en `https://viajes.corp.cmex.canon.com:8088`.
Se hace **al terminar** [despliegues/01](../despliegues/01-app-nueva-en-hyper-v.md) (VM creada, Docker instalado y
app funcionando). Tiempo: ~20 minutos.

### Paso 1. Abrir el puerto de node-exporter solo hacia observabilidad (dentro de la VM nueva)

```bash
sudo ufw allow from 10.10.0.12 to any port 9100 proto tcp comment 'node-exporter -> observabilidad'
sudo ufw status numbered | grep 9100
```
Debe salir **una** regla `9100/tcp ALLOW IN 10.10.0.12`.
*Revertir:* `sudo ufw status numbered` y `sudo ufw delete <número>`.

> cAdvisor (:8081) no necesita regla: Docker lo publica en la IP interna 10.10.0.X (Docker no pasa por `ufw`), que
> no se alcanza desde la red corporativa porque el NAT del servidor no reenvía ese puerto.

### Paso 2. Copiar los exportadores (PowerShell del servidor SIS-3007)

La VM nueva no tiene este repositorio; se copia el compose desde la VM de observabilidad:

```powershell
scp observer-admin@10.10.0.12:/opt/guias/herramientas/observabilidad/exportadores/docker-compose.yml $env:TEMP\exportadores.yml
scp $env:TEMP\exportadores.yml viajes-admin@10.10.0.13:~/
```

### Paso 3. Levantar los exportadores (dentro de la VM nueva)

Cambia `10.10.0.13` por la IP de **esta** VM:

```bash
sudo mkdir -p /opt/exportadores && sudo chown "$USER": /opt/exportadores
mv ~/exportadores.yml /opt/exportadores/docker-compose.yml
cd /opt/exportadores && echo "IP_VM=10.10.0.13" > .env
docker compose up -d
sleep 5
curl -s 10.10.0.13:9100/metrics | grep -c ^node_                       # un número grande (cientos): OK
curl -s -o /dev/null -w "%{http_code}\n" 10.10.0.13:8081/metrics       # 200: OK
docker compose ps                                                      # node-exporter y cadvisor «Up»
```
*Revertir:* `cd /opt/exportadores && docker compose down`.

### Paso 4. Comprobar que observabilidad llega (dentro de la VM observabilidad)

```bash
curl -s -o /dev/null -w "9100: %{http_code}\n" 10.10.0.13:9100/metrics
curl -s -o /dev/null -w "8081: %{http_code}\n" 10.10.0.13:8081/metrics
```
Ambos `200`. Si el 9100 se queda esperando: falta la regla del paso 1.

### Paso 5. Dar de alta la VM en Prometheus (tu PC, en este repositorio)

**a) `stack/prometheus/objetivos/vms.yml`** — agregar (o descomentar, si ya está escrita):
```yaml
- targets: [10.10.0.13:9100]
  labels: { vm: viajes, app: Business Trip, funcion: "Solicitud, aprobación y compra de viajes", responsable: Desarrollo, ambiente: produccion }
```

**b) `stack/prometheus/objetivos/contenedores.yml`** — lo mismo, con `:8081` y **las mismas etiquetas**:
```yaml
- targets: [10.10.0.13:8081]
  labels: { vm: viajes, app: Business Trip, funcion: "Solicitud, aprobación y compra de viajes", responsable: Desarrollo, ambiente: produccion }
```

**c) `stack/prometheus/objetivos/sitios.yml`** — la dirección de la app (una página que responda 200 **sin**
iniciar sesión: `/login`, `/health`, `/salud`…), con el puerto **interno** de la VM (ver la nota de abajo). Business
Trip publica 8088 hacia fuera, pero su nginx escucha HTTPS en el **80** dentro de la VM:
```yaml
- targets: [https://viajes.corp.cmex.canon.com:80/login]
  labels: { app: Business Trip, vm: viajes }
```

**d) `stack/docker-compose.yml`** — en `blackbox › extra_hosts`, el nombre de la app hacia la IP **interna** de la VM
(desde una VM no se puede llegar a 192.168.3.83:puerto: el NAT no hace «hairpin»; ver [12](#12-problemas-conocidos)):
```yaml
      - "viajes.corp.cmex.canon.com:10.10.0.13"
```
> **Ojo con el puerto:** blackbox llega **directo** a la VM (sin pasar por el NAT), así que la URL lleva el puerto
> **interno**, el que escucha nginx dentro de la VM. Si el NAT traduce puertos (Business Trip: externo 8088 → interno
> 80), en `sitios.yml` va el interno. Si son iguales (8086, 8087, 8089, 8090) no hay que pensar en esto. Para no
> tener esta diferencia, en apps nuevas conviene usar el **mismo** número dentro y fuera.

**e) Revisar antes de subir** (tu PC, Docker Desktop abierto; Git Bash):
```bash
cd herramientas/observabilidad/stack
MSYS_NO_PATHCONV=1 docker run --rm -v "$(pwd -W)/prometheus:/etc/prometheus" --entrypoint promtool \
  prom/prometheus:v3.17.0 check config /etc/prometheus/prometheus.yml
```
Debe terminar en `SUCCESS`.

**f) Subir:**
```powershell
cd C:\Users\J02111\Documents\CanonProjects\ArchitectureGuides
git add herramientas/observabilidad
git commit -m @'
Observabilidad: vigilar la VM viajes (Business Trip)
'@
git push
```

### Paso 6. Aplicar (dentro de la VM observabilidad)

```bash
cd /opt/guias && git pull --ff-only
cd herramientas/observabilidad/stack
docker compose up -d --force-recreate blackbox      # solo si cambiaste extra_hosts (paso 5d)
```
`vms.yml`, `contenedores.yml` y `sitios.yml` se aplican solos.

### Paso 7. Verificar en Grafana

1. **Mapa de VMs:** aparece el renglón `viajes` con estado «Arriba», CPU, RAM, disco y número de contenedores; y en
   la tabla de sitios, Business Trip con código 200 y los días del certificado. Espera 1–2 minutos.
2. **Explore** (menú › Explore › fuente *Prometheus*), consulta: `up{vm="viajes"}` → dos series con valor **1**
   (job `node` y job `contenedores`). Y `probe_success{vm="viajes"}` → **1**.
3. Si algo sale en **0**: [sección 12](#12-problemas-conocidos).

Las alertas aplican solas a la VM nueva (las reglas usan etiquetas, no nombres).

### Paso 8. Anotar

- [ ] Inventario local (`infraestructura/01-INVENTARIO.md`): exportadores de la VM, regla `ufw` 9100.
- [ ] [infraestructura/01-servidor-y-red.md](../infraestructura/01-servidor-y-red.md): nada nuevo (9100/8081 no se publican).
- [ ] Sección 2 de esta guía (tabla «Qué se vigila hoy»).

### Retirar una VM

Al revés: quitar sus líneas de `vms.yml`, `contenedores.yml`, `sitios.yml` y su `extra_hosts` → commit → `git pull`
(y `--force-recreate blackbox`). **Hazlo antes de apagarla**, o llegará «🔴 La máquina … no responde».
En la VM: `cd /opt/exportadores && docker compose down` y quitar la regla `ufw` del 9100.

---

## 5. Agregar una app o una dirección a vigilar

Para una app nueva **en una VM que ya se vigila**, o una segunda dirección (otra pantalla, la API, Superset…). Solo
blackbox: no se instala nada.

1. Elegir una dirección que responda **200 sin iniciar sesión**. Probar desde tu PC:
   ```powershell
   curl.exe -s -o NUL -w "%{http_code}\n" https://<nombre>.corp.cmex.canon.com:<puerto>/<ruta>
   ```
   Si da 302 o 401, busca otra ruta (`/login`, `/health`, `/salud`, `/api/health`).
2. Agregarla a `stack/prometheus/objetivos/sitios.yml` con `app` y `vm` (la misma `vm` que en `vms.yml`, para que el
   tablero la ponga en su renglón):
   ```yaml
   - targets: [https://<nombre>.corp.cmex.canon.com:<puerto>/<ruta>]
     labels: { app: <Nombre de la app>, vm: <vm> }
   ```
   - Con **HTTPS**: no agregues nada más. Se valida el certificado con la CA interna y se miden sus días de vida.
   - **Sin HTTPS** (solo `http://`): agrega `__param_module: http_2xx` a las etiquetas.
3. Si es un **nombre nuevo** que apunta a canonapps, agregarlo a `extra_hosts` de blackbox (paso 5d de la sección 4).
4. Commit, push, `git pull` en la VM (y `--force-recreate blackbox` si tocaste `extra_hosts`).
5. Verificar en el **Mapa de VMs › Sitios**: código 200 y estado «Arriba».

---

## 6. Agregar un servidor que NO vive en canonapps

Ejemplo real: `192.168.3.58`, donde viven Maestros Contables y la versión actual de Business Trip.
Prometheus sale a la red corporativa por el NAT con la IP **192.168.3.83**: todo lo que abras en otro servidor, ábrelo
**solo** para esa IP.

### Nivel 1 — Solo saber si sus apps responden (recomendado para servidores de otros equipos)

No se instala ni se abre nada allá. Es la [sección 5](#5-agregar-una-app-o-una-dirección-a-vigilar) con dos diferencias:

- `vm` = la IP o nombre del servidor entre comillas (`vm: "192.168.3.58"`).
- **No** se agrega a `extra_hosts` (no está detrás del NAT de canonapps).

Requisito: que desde canonapps se llegue. Pruébalo en la VM observabilidad:
```bash
curl -s -o /dev/null -w "%{http_code}\n" http://192.168.3.58:8087/salud
```

### Nivel 2 — Ver también CPU, RAM, disco y contenedores

Requiere **permiso de quien administra ese servidor**: hay que instalar los exportadores y abrir puertos.

#### 2-A. Servidor Linux con Docker

1. **Copiar** a ese servidor `exportadores/docker-compose.yml` y `exportadores/docker-compose.externo.yml` en
   `/opt/exportadores/` (por `scp`, igual que el paso 2 de la sección 4).
2. **Levantar** con la variante externa. Cambia la IP por la de **ese** servidor:
   ```bash
   cd /opt/exportadores && echo "IP_VM=192.168.3.58" > .env
   docker compose -f docker-compose.yml -f docker-compose.externo.yml up -d
   ```
   **¿Por qué la variante?** En canonapps, cAdvisor publica su puerto por Docker en una IP interna que nadie más
   alcanza. En un servidor con IP corporativa, ese puerto quedaría abierto a **toda la red**, porque Docker se salta
   `ufw`. La variante pone cAdvisor en la red del host, así el firewall sí lo filtra.
3. **Firewall** de ese servidor (con `ufw`):
   ```bash
   sudo ufw allow from 192.168.3.83 to any port 9100 proto tcp comment 'node-exporter -> observabilidad canonapps'
   sudo ufw allow from 192.168.3.83 to any port 8081 proto tcp comment 'cadvisor -> observabilidad canonapps'
   ```
   Si usa otro firewall (firewalld, el de la red), la regla equivalente: entrada TCP 9100 y 8081 **solo** desde
   192.168.3.83.
4. **Comprobar** desde la VM observabilidad: `curl -s -o /dev/null -w "%{http_code}\n" 192.168.3.58:9100/metrics` y
   `…:8081/metrics` → `200`. Desde **tu PC** deben **fallar** (si responden, el firewall no está filtrando).
5. **Dar de alta** en `vms.yml` y `contenedores.yml` (sección 4, pasos 5a y 5b) con `vm: "192.168.3.58"` y su
   `responsable` real (el equipo dueño del servidor). Commit, push, `git pull`.

#### 2-B. Servidor Windows

En ese servidor, PowerShell **de administrador**:

1. **Descargar y comprobar** el instalador (la misma versión que SIS-3007):
   ```powershell
   $msi = "$env:TEMP\windows_exporter-0.32.2-amd64.msi"
   Invoke-WebRequest https://github.com/prometheus-community/windows_exporter/releases/download/v0.32.2/windows_exporter-0.32.2-amd64.msi -OutFile $msi -UseBasicParsing
   (Get-FileHash $msi -Algorithm SHA256).Hash -eq '03978BE4BA62FCC3577E8C30E7DEDC6F97FDAE0DC2D65CD09ABA5B1DB8B26719'
   ```
   Debe decir `True`. Si dice `False`, **no instales**: el archivo no es el esperado.
2. **Instalar** escuchando en la IP del servidor y aceptando solo a canonapps (agrega `,hyperv` a los colectores si
   tiene Hyper-V; `,iis` si tiene IIS; `,mssql` si tiene SQL Server):
   ```powershell
   msiexec /i $msi /qn --% ENABLED_COLLECTORS=[defaults] LISTEN_ADDR=<IP de este servidor> ADDLOCAL=FirewallException REMOTE_ADDR=192.168.3.83
   ```
3. **Comprobar:**
   ```powershell
   Start-Sleep 10; Get-Service windows_exporter | ft Name, Status, StartType -Auto        # Running / Automatic
   Get-NetFirewallRule -DisplayName '*windows_exporter*' | Get-NetFirewallAddressFilter | ft RemoteAddress -Auto   # 192.168.3.83
   ```
4. **Dar de alta** en `stack/prometheus/objetivos/windows.yml`:
   ```yaml
   - targets: [<IP>:9182]
     labels: { vm: <nombre>, app: <qué aloja>, funcion: "<para qué>", responsable: <equipo>, ambiente: produccion }
   ```
   Commit, push, `git pull`. Aparece en el Mapa de VMs (CPU, RAM, disco); los contenedores no aplican.

*Revertir (Windows):* Panel de control › Programas › desinstalar *windows_exporter* (quita también su regla de firewall).

### Qué NO hacer

- No abras 9100/8081/9182 a toda la red «para probar». Siempre solo desde 192.168.3.83.
- No instales exportadores en servidores de otros equipos sin su permiso por escrito.
- No uses el módulo `http_2xx` en algo que tiene HTTPS: perderías la alerta de vencimiento del certificado.

---

## 7. Alertas por correo

### 7.1 Cuáles hay

| Alerta | Se dispara cuando | Severidad | Recordatorio |
|---|---|---|---|
| `MaquinaSinResponder` | Prometheus no lee una VM o servidor por **3 min** | 🔴 crítico | cada 2 h |
| `SitioSinResponder` | Una dirección falla (sin respuesta, error HTTP o certificado inválido) por **3 min** | 🔴 crítico | cada 2 h |
| `CertificadoPorVencer` | Faltan **< 30 días** | 🟡 aviso | diario |
| `CertificadoPorVencerUrgente` | Faltan **< 7 días** | 🔴 crítico | cada 2 h |
| `DiscoCasiLleno` / `DiscoLleno` | **> 85 %** por 15 min / **> 95 %** por 5 min | 🟡 / 🔴 | diario / 2 h |
| `MemoriaAlta` | RAM **> 90 %** por 15 min | 🟡 aviso | diario |
| `CpuAlta` | VMs **> 85 %**, servidor físico **> 70 %**, por 15 min | 🟡 aviso | diario |
| `ContenedorReiniciandose` | Más de 2 reinicios en 15 min | 🟡 aviso | diario |
| `ContenedorCercaDelTope` | Usa **> 90 %** de su `mem_limit` por 10 min | 🟡 aviso | diario |
| `ContenedoresSinDatos` | cAdvisor no responde por 10 min | 🟡 aviso | diario |

**Cómo llegan:**
- Un correo por **tipo de alerta y máquina** (si caen 3 sitios de la misma VM, llega uno).
- Cuando se arregla, llega **«✅ Resuelto»** con hora de inicio y fin (puede tardar hasta ~10 min tras arreglarse).
- Si una **máquina** no responde, no se mandan además las alertas de sus sitios y contenedores.
- Asunto: `🔴 CRÍTICO · …`, `🟡 Aviso · …` o `✅ Resuelto · …`. Trae enlace al Mapa de VMs.
- También se ven en Grafana: **Alertas › Alertas activas** (fuente *Alertmanager*).

### 7.2 Cambiar quién las recibe

Hoy: mtrejo, albertogarcia, oscardelao y dromero (`@cusa.canon.com`).

1. Editar `stack/alertmanager/alertmanager.yml`, bloque `to:` (una dirección por línea, separadas por coma).
2. Revisar (tu PC, Git Bash):
   ```bash
   cd herramientas/observabilidad/stack
   MSYS_NO_PATHCONV=1 docker run --rm -v "$(pwd -W)/alertmanager:/etc/alertmanager" --entrypoint amtool \
     prom/alertmanager:v0.35.1 check-config /etc/alertmanager/alertmanager.yml
   ```
3. Commit, push. En la VM: `git pull` y `docker compose kill -s SIGHUP alertmanager`.

> Mejor a futuro: pedir a TI una **lista de distribución** (p. ej. `alertas-canonapps@…`) y poner solo esa. Así altas
> y bajas de personas no tocan el servidor.

### 7.3 Silenciar (mantenimiento planeado)

Antes de apagar o actualizar algo a propósito, silencia para no alarmar a todos:

- **Grafana:** Alertas › Silencios › *Nuevo silencio* › elegir **Alertmanager** › etiqueta `vm` = `<vm>` › duración y
  comentario (qué y quién).
- **Terminal** (VM observabilidad):
  ```bash
  docker exec obs-alertmanager amtool silence add vm=jenkins --duration=2h \
    --comment="Actualización de Jenkins" --author="<tu número de empleado>" --alertmanager.url=http://localhost:9093
  docker exec obs-alertmanager amtool silence query --alertmanager.url=http://localhost:9093     # ver silencios
  docker exec obs-alertmanager amtool silence expire <id> --alertmanager.url=http://localhost:9093   # quitarlo antes
  ```

### 7.4 Agregar o cambiar una alerta

1. Editar `stack/prometheus/reglas/alertas.yml`. Cada regla lleva `expr` (la condición en PromQL), `for` (cuánto
   tiempo debe cumplirse), `labels.severidad` (`critico` o `aviso`) y `annotations.resumen` / `detalle` (texto del correo).
2. Probar la condición primero en Grafana › **Explore**: si la consulta devuelve algo, la alerta se dispararía.
3. Agregar una prueba en `stack/prometheus/pruebas/alertas.test.yml` y correr (Git Bash, desde `stack/prometheus`):
   ```bash
   MSYS_NO_PATHCONV=1 docker run --rm -v "$(pwd -W):/p" -w /p --entrypoint promtool prom/prometheus:v3.17.0 check rules reglas/alertas.yml
   MSYS_NO_PATHCONV=1 docker run --rm -v "$(pwd -W):/p" -w /p --entrypoint promtool prom/prometheus:v3.17.0 test rules pruebas/alertas.test.yml
   ```
   Ambos `SUCCESS`.
4. Commit, push. En la VM: `git pull` y `docker compose kill -s SIGHUP prometheus`.
5. Ver que cargó: Grafana › Alertas › *Reglas de alerta* (fuente Prometheus).

### 7.5 Correo de prueba

Llega a **todos** los destinatarios: avísales antes.
```bash
docker exec obs-alertmanager amtool alert add PruebaDeCorreo severidad=aviso vm=observabilidad \
  --annotation=resumen="Prueba de correo de la observabilidad" \
  --annotation=detalle="Si te llegó, las alertas funcionan. No hay que hacer nada." \
  --end="$(date -u -d '+5 min' +%Y-%m-%dT%H:%M:%SZ)" --alertmanager.url=http://localhost:9093
sleep 75; docker logs obs-alertmanager --since 3m 2>&1 | grep -iE "notify|error|smtp" || echo "sin errores"
```

### 7.6 El relay de correo

`VA-App-Mail.cusa.canon.com` (10.68.3.185) acepta por IP de origen, sin usuario. Ofrece STARTTLS con el certificado
**público** de `smtp-relay.gmail.com` (Google Trust Services), no uno de la CA interna. Alertmanager lo valida con ese
nombre y las CAs públicas de la imagen, y **exige** cifrado: si el relay deja de ofrecerlo, el correo falla (se ve en
`docker logs obs-alertmanager`) en lugar de salir en claro. Comprobado 2026-12-30.

**Limitación:** si la VM de observabilidad se apaga, **no llega ningún correo** (nadie vigila al que vigila). Ver
[pendientes](#13-pendientes).

---

## 8. Grafana: usuarios y tableros

**Usuarios.** No hay registro libre ni acceso anónimo. El administrador (cuenta local, número de empleado, contraseña
en el gestor) los crea en **Administración › Usuarios y acceso › Usuarios › Nuevo usuario**:

| Rol | Para quién | Puede |
|---|---|---|
| Viewer | La mayoría | Ver tableros |
| Editor | Quien arma tableros | Crear y editar tableros propios (no los provisionados) |
| Admin | 1–2 personas | Usuarios, fuentes, silencios |

Contraseña inicial generada (`openssl rand -base64 24`), entregada por el gestor, nunca por chat o correo; pedir
cambiarla al entrar. Conectar Grafana al Directorio Activo (LDAP, incluido en la versión gratuita) está en pendientes.

**Tableros.**
- **«Mapa de VMs»** (carpeta *canonapps*) está **provisionado**: vive en `grafana/provisioning/dashboards/json/mapa-vms.json`
  y no se puede guardar desde la pantalla (así nadie lo rompe por accidente). Para cambiarlo: editarlo en Grafana,
  **Exportar › JSON**, reemplazar el archivo en el repo, commit y `git pull`.
- Tableros personales o de prueba: en otra carpeta, desde la pantalla. Se guardan en el volumen `grafana_data`.
- Tablero de la comunidad con más detalle de Linux (opcional): *Dashboards › New › Import* › ID **1860**
  («Node Exporter Full») › fuente *Prometheus*. Requiere que Grafana llegue a grafana.com; si no, descargar el JSON en
  tu PC e importarlo como archivo.

---

## 9. Operación

En la VM observabilidad, carpeta `/opt/guias/herramientas/observabilidad/stack`:

| Tarea | Cómo |
|---|---|
| ¿Está todo arriba? | `docker compose ps` (5 contenedores «Up») · `https://grafana…:8089/api/health` |
| ¿Qué objetivos fallan? | Grafana › Explore: `up == 0` y `probe_success == 0` |
| Logs | `docker compose logs --tail 100 <servicio>` (`prometheus`, `alertmanager`, `grafana`, `blackbox`, `nginx`) |
| Reiniciar uno | `docker compose restart <servicio>` |
| Releer reglas / alertmanager | `docker compose kill -s SIGHUP prometheus` · `… alertmanager` |
| Espacio usado por Prometheus | `docker system df -v \| grep prometheus_data` y `df -h /` |
| Exportadores de una VM | En esa VM: `cd /opt/exportadores && docker compose ps` (en observabilidad: `…/observabilidad/exportadores`) |
| windows_exporter | En SIS-3007: `Get-Service windows_exporter` |

### Actualizar versiones

1. Elegir la versión nueva y obtener su digest (tu PC):
   `docker pull prom/prometheus:v3.X.Y` → la línea `Digest: sha256:…`.
2. Cambiar **etiqueta y digest juntos** en `docker-compose.yml` (o en `exportadores/docker-compose.yml`).
3. Probar config con la versión nueva (`promtool check config`, `amtool check-config`).
4. Commit, push. En la VM: `git pull` y `docker compose pull <servicio> && docker compose up -d <servicio>`.
   Exportadores de otras VMs: copiar el compose otra vez (sección 4, pasos 2–3) y `docker compose up -d`.
5. *Revertir:* `git revert` del commit, `git pull` y `docker compose up -d <servicio>`.

Grafana: leer las notas de versión antes de un cambio de versión mayor (13 → 14). Prometheus guarda formato
compatible entre versiones 3.x.

### Renovar el certificado de Grafana

Igual que cualquier app ([04-tls-certificados.md](../infraestructura/04-tls-certificados.md), sección 4), usuario
`observer-admin`, nombre `grafana.corp.cmex.canon.com`. Al final:
`docker compose up -d --force-recreate nginx` (un `restart` no basta). La alerta `CertificadoPorVencer` avisa 30 días antes.

---

## 10. Instalación desde cero

Lo que se hizo el 2026-12-30, en orden, para reconstruirla si hiciera falta.

1. **VM** — [despliegues/01](../despliegues/01-app-nueva-en-hyper-v.md) secciones 3–7 con: nombre `observabilidad`,
   10.10.0.12, **2 vCPU, 6 GB estáticos, disco 100 GB**, usuario `observer-admin`. Si el instalador de Ubuntu dejó el
   volumen lógico a la mitad del disco:
   ```bash
   sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv && df -h /
   ```
2. **ufw** (dentro de la VM):
   ```bash
   sudo ufw default deny incoming && sudo ufw default allow outgoing
   sudo ufw allow from 10.10.0.0/24 to any port 22 proto tcp
   sudo ufw allow 8089/tcp
   sudo ufw allow from 172.30.0.0/24 to any port 9100 proto tcp   # Prometheus (red Docker «obs») → node-exporter de esta misma VM
   sudo ufw --force enable
   ```
3. **NAT, firewall y DNS** (servidor, PowerShell admin):
   ```powershell
   Add-NetNatStaticMapping -NatName NATRed -Protocol TCP -ExternalIPAddress 0.0.0.0 -ExternalPort 8089 -InternalIPAddress 10.10.0.12 -InternalPort 8089
   New-NetFirewallRule -DisplayName 'Observabilidad 8089' -Direction Inbound -Protocol TCP -LocalPort 8089 -Action Allow -Profile Domain
   Add-DnsServerResourceRecordCName -ComputerName 192.168.3.164 -ZoneName 'corp.cmex.canon.com' -Name 'grafana' -HostNameAlias 'canonapps.corp.cmex.canon.com'
   ```
4. **Certificado** de `grafana.corp.cmex.canon.com` en `/etc/canonapps/tls/` ([04-tls-certificados.md](../infraestructura/04-tls-certificados.md), sección 3).
5. **Raíz de la CA interna** (la usa blackbox para validar los sitios). Servidor:
   ```powershell
   certutil -config "SIS-1526.corp.cmex.canon.com\cmex-corp-SIS-1526-CA" '-ca.cert' C:\tls-canonapps\cmex-ca.cer
   certutil -f -encode C:\tls-canonapps\cmex-ca.cer C:\tls-canonapps\cmex-ca.pem
   scp C:\tls-canonapps\cmex-ca.pem observer-admin@10.10.0.12:~/
   ```
   (`'-ca.cert'` va **entre comillas**: sin ellas PowerShell lo parte.) En la VM:
   ```bash
   sudo mkdir -p /etc/canonapps/ca && sudo mv ~/cmex-ca.pem /etc/canonapps/ca/
   sudo chown -R root:root /etc/canonapps/ca && sudo chmod 755 /etc/canonapps/ca && sudo chmod 644 /etc/canonapps/ca/cmex-ca.pem
   ```
6. **Este repositorio** con deploy key de solo lectura (VM):
   ```bash
   ssh-keygen -t ed25519 -C "deploy observabilidad" -f ~/.ssh/github_guias -N ""
   cat > ~/.ssh/config <<'EOF'
   Host github.com
     Hostname ssh.github.com
     Port 443
     User git
     IdentityFile ~/.ssh/github_guias
     IdentitiesOnly yes
   EOF
   chmod 600 ~/.ssh/config && cat ~/.ssh/github_guias.pub
   ```
   GitHub › `CMEXmx/ArchitectureGuides` › Settings › Deploy keys › *Add* (sin permiso de escritura). Luego:
   ```bash
   sudo mkdir -p /opt/guias && sudo chown "$USER": /opt/guias
   git clone git@github.com:CMEXmx/ArchitectureGuides.git /opt/guias
   ```
7. **Exportadores de esta VM:**
   ```bash
   cd /opt/guias/herramientas/observabilidad/exportadores && echo "IP_VM=10.10.0.12" > .env && docker compose up -d
   ```
8. **Stack:**
   ```bash
   cd /opt/guias/herramientas/observabilidad/stack
   cp .env.example .env && chmod 600 .env
   sed -i "s|^GF_SECURITY_ADMIN_PASSWORD=.*|GF_SECURITY_ADMIN_PASSWORD=$(openssl rand -base64 24)|" .env
   nano .env          # GF_SECURITY_ADMIN_USER = tu número de empleado; copia la contraseña al gestor
   docker compose up -d && docker compose ps
   ```
9. **Exportadores de las demás VMs** (sección 4, pasos 1–4) y **windows_exporter en SIS-3007** (sección 6, 2-B, con
   `ENABLED_COLLECTORS=[defaults],hyperv LISTEN_ADDR=10.10.0.1 REMOTE_ADDR=10.10.0.12`).
10. **Comprobar:** Grafana abre con candado, el Mapa de VMs muestra todas las máquinas y sitios, y el correo de
    prueba (7.5) llega.

---

## 11. Respaldo y restauración

| Qué | Dónde | Si se pierde |
|---|---|---|
| Configuración (todo lo de `stack/` y `exportadores/`) | **Este repositorio** | Nada: se vuelve a clonar |
| `.env` (admin de Grafana) | `stack/.env` en la VM (600) | Contraseña en el gestor; se recrea con `.env.example` |
| Usuarios, preferencias y tableros no provisionados | Volumen `stack_grafana_data` | Se recrean usuarios a mano |
| Historial de métricas (30 días) | Volumen `stack_prometheus_data` | Se pierde la historia; lo nuevo se junta solo |
| Silencios activos | Volumen `stack_alertmanager_data` | Se vuelven a poner |

La VM entera está en H: y la respalda **Arcserve** cada noche. No hace falta respaldo propio: lo único difícil de
rehacer son los usuarios de Grafana.

---

## 12. Problemas conocidos

| Síntoma | Causa | Solución |
|---|---|---|
| Un sitio de canonapps sale caído pero desde tu PC abre | Desde una VM no se llega a `192.168.3.83:<puerto>` (el NAT no hace «hairpin») | Agregar `nombre:IP interna` a `extra_hosts` de blackbox y `--force-recreate blackbox` (sección 4, paso 5d) |
| Sitio con `probe_success 0` y código 0, con HTTPS | Certificado inválido para blackbox: nombre distinto o no firmado por la CA interna | `docker compose logs blackbox`; revisar el certificado de la app |
| Una VM sale «Abajo» y el exportador está «Up» | Falta la regla `ufw` del 9100 desde 10.10.0.12 | Sección 4, paso 1 |
| El node-exporter de **observabilidad** sale «Abajo» | Prometheus le llega desde la red Docker, no desde 10.10.0.12 | Regla `ufw` desde `172.30.0.0/24` al 9100 (sección 10, paso 2) |
| SIS-3007 sale «Abajo» | Servicio `windows_exporter` detenido, o su regla de firewall perdió `RemoteAddress 10.10.0.12` | `Get-Service windows_exporter`; reinstalar con `REMOTE_ADDR` |
| Cambié `objetivos/*.yml` y no aparece | Error de formato en el YAML (Prometheus conserva la versión anterior) | `docker compose logs prometheus \| grep -i error`; revisar sangría y comillas |
| Cambié `nginx.conf` o `extra_hosts` y no aplica | Un `restart` no recrea el contenedor ni vuelve a leer el archivo montado | `docker compose up -d --force-recreate <servicio>` |
| No llegan correos | Relay caído, o dejó de ofrecer STARTTLS, o rechaza la IP | `docker logs obs-alertmanager --since 30m \| grep -i error`; desde la VM: `openssl s_client -starttls smtp -connect VA-App-Mail.cusa.canon.com:25 -verify_hostname smtp-relay.gmail.com </dev/null \| grep Verify` |
| Al reiniciar Ubuntu: «failed unmounting» / «failed to execute shutdown binary» | Ocurrió una vez al quitar el ISO tras instalar | Servidor: `Stop-VM observabilidad -TurnOff; Start-VM observabilidad` (**solo** en ese caso: nunca con una VM sana) |
| `certutil … -ca.cert` falla en PowerShell | PowerShell parte el argumento por el punto | Escribirlo `'-ca.cert'` |

---

## 13. Pendientes

- **Vigilar al que vigila:** si la VM observabilidad cae, no hay correo. Opciones: una prueba simple desde Jenkins o
  desde otra VM que avise si Grafana no responde.
- **Grafana con el Directorio Activo** (LDAP, gratis en la versión libre): grupos de AD → Viewer/Admin, por LDAPS
  validando con la CA interna. Necesita los grupos de AD y confirmar el 636 del controlador de dominio.
- **Lista de distribución** de TI para las alertas (sección 7.2).
- **VM viajes:** descomentar sus líneas al desplegarla (sección 4).
- **Política de RAM de las VMs:** medir 1–2 semanas con el Mapa de VMs y ajustar (propuesta: analítica 16 → 10 GB,
  jenkins 8 → 4 GB con `mem_limit` de 3 GB a Jenkins).
- **Logs centralizados (Loki):** opcional, si hace falta buscar errores entre VMs.
- **Relay en las apps:** la analítica y Business Trip usan el mismo relay «cifrando sin verificar»; podrían validarlo
  como Alertmanager (nombre `smtp-relay.gmail.com`).
