# Servidor y red

Cómo está montado el servidor de aplicaciones y cómo se le asignan IP, puerto y nombre a una app.
Los comandos para crear todo están en [despliegues/01](../despliegues/01-app-nueva-en-hyper-v.md).

## 1. Servidor físico

| Dato | Valor |
|---|---|
| Nombre | **SIS-3007** · alias DNS **`canonapps.corp.cmex.canon.com`** |
| IP | 192.168.3.83/24 · puerta 192.168.3.1 · DNS 192.168.3.164, 192.168.3.183 |
| Hardware | Dell PowerEdge T550 · 16 hilos · 63 GB RAM · iDRAC disponible |
| Sistema | Windows Server 2022 Standard, dominio `corp.cmex.canon.com` |
| Discos | **C:** 499 GB (sistema) · **H:** 1.7 TB (VMs e instaladores) |
| Roles | Hyper-V · RSAT-DNS-Server · Arcserve UDP Agent · IIS «TSO OpCenter» (**preexistente, no es nuestro**: ocupa 80/443) |
| Acceso | Escritorio remoto con cuenta de dominio; a las VMs solo por `ssh` **desde el servidor** |

**Carpetas:**

| Ruta | Contenido |
|---|---|
| `H:\HyperV\VMs\<vm>\` | Configuración y disco de cada VM |
| `H:\HyperV\ISO\` | Instaladores (Ubuntu 24.04.5 + `SHA256SUMS`) |
| `C:\tls-canonapps\` | Solicitudes (`.csr`) y certificados (`.cer`) emitidos; **nunca llaves** |

## 2. Red interna de Hyper-V

```
Red corporativa ──▶ 192.168.3.83 ──(NAT por puerto)──▶ NATSwitch 10.10.0.0/24
                                                        ├─ 10.10.0.1   servidor (puerta de enlace)
                                                        ├─ 10.10.0.10  central-analitica
                                                        ├─ 10.10.0.11  jenkins
                                                        ├─ 10.10.0.12  observabilidad
                                                        └─ …
```

| Objeto | Nombre | Valor |
|---|---|---|
| Switch virtual | `NATSwitch` | Tipo *Internal* (no toca la tarjeta física) |
| Adaptador del servidor | `vEthernet (NATSwitch)` | 10.10.0.1/24 |
| Red NAT | `NATRed` | 10.10.0.0/24 — Windows admite **una sola** red NAT por servidor |

**Por qué NAT y no IPs propias en la red corporativa:** no requiere pedir IPs a TI, las VMs no quedan expuestas a la
red (solo los puertos reenviados) y el escritorio remoto no se cae al configurarlo. Costo: cada app usa un **puerto**
distinto del servidor, y el NAT no funciona desde el propio servidor hacia su IP («hairpin»): se prueba desde otra PC.

Configuración de red de cada VM (estática): IP `10.10.0.X/24` · puerta `10.10.0.1` · DNS `192.168.3.164,192.168.3.183`
· dominio de búsqueda `corp.cmex.canon.com`.

## 3. Asignaciones

| IP | VM | vCPU · RAM · disco | Puertos externos → internos | Nombre DNS | Estado |
|---|---|---|---|---|---|
| 10.10.0.10 | central-analitica | 6 · 16 GB · 200 GB | 8086→8086 (app), 8087→8087 (Superset) | analitica | ✅ Producción |
| 10.10.0.11 | jenkins | 4 · 8 GB · 100 GB | 8090→8090 | jenkins | ✅ En uso |
| 10.10.0.12 | observabilidad | 2 · 6 GB · 100 GB | 8089→8089 (Grafana) | grafana | ✅ En uso |
| 10.10.0.13 | *viajes (Business Trip)* | *4 · 8 GB · 100 GB* | *8088→80* | *viajes* | 💡 Reservada |

**Puertos del servidor que no se usan nunca:** 80, 443 (IIS), 135, 139, 445 (Windows/SMB), 2179 (Hyper-V), 3389 (RDP),
5985, 47001 (WinRM).

**Capacidad:** de 63 GB de RAM, hoy las VMs usan 30 GB (38 GB con la VM viajes). Deja siempre ≥ 16 GB para Windows y Hyper-V.

### Cómo pedir una IP y un puerto

1. Toma la siguiente IP libre de la tabla y un puerto externo libre en el rango **8086–8099**.
2. Comprueba en el servidor que el puerto no esté en uso (`Get-NetTCPConnection -LocalPort <p> -State Listen` vacío).
3. Agrégala a esta tabla **en el mismo cambio** que crea la VM.

## 4. DNS

Zona `corp.cmex.canon.com` en 192.168.3.164.

| Nombre | Tipo | Apunta a |
|---|---|---|
| `canonapps` | A | 192.168.3.83 — **si el servidor cambia de IP, solo se cambia este** |
| `analitica` | CNAME | canonapps.corp.cmex.canon.com |
| `estudio` | CNAME | canonapps.corp.cmex.canon.com — Estudio (Superset de autores) de la Central de Analítica, `:8087` |
| `jenkins` | CNAME | canonapps.corp.cmex.canon.com |
| `grafana` | CNAME | canonapps.corp.cmex.canon.com |

Regla: **un CNAME por app hacia `canonapps`**. Es solo un nombre interno; no abre puertos ni publica nada a internet.
Excepción: si una app muestra **dos sitios con sesiones distintas** (por ejemplo, la app con tableros incrustados y
el editor de Superset), cada uno lleva **su propio nombre**. Las cookies del navegador se separan por nombre, no por
puerto: con el mismo nombre, una sesión pisa a la otra (nos pasó con «Acceso denegado» y 429 en el Estudio).

## 5. Firewall

Tres capas que deben coincidir para cada app:

| Capa | Dónde | Regla |
|---|---|---|
| NAT | Servidor | `192.168.3.83:<externo>` → `<IP VM>:<interno>` |
| Firewall de Windows | Servidor | Regla `<App> <puertos>`, entrada TCP, **perfil Domain** |
| `ufw` | VM | Entrada denegada; SSH solo desde `10.10.0.0/24`; puerto interno de la app abierto |

Reglas actuales del servidor creadas por nosotros: `Central Analitica 8086-8087`, `Jenkins 8090` y
`Observabilidad 8089` (perfil Domain), más la de **windows_exporter** (9182, creada por su instalador, que solo
acepta a 10.10.0.12: Prometheus lee las métricas del servidor físico).

**Puertos internos de observabilidad** (no se publican en el NAT): en cada VM, node-exporter `:9100` (`ufw`: solo
desde 10.10.0.12) y cAdvisor `:8081` (en la IP interna). Detalle: [herramientas/observabilidad.md](../herramientas/observabilidad.md). Estándar completo y comandos: [despliegues/01, sección 17](../despliegues/01-app-nueva-en-hyper-v.md#17-reglas-de-firewall-el-estándar-completo).

## 6. Salidas de las VMs

Salen por el NAT con la IP 192.168.3.83:

| Destino | Para qué |
|---|---|
| SQL Server corporativos (p. ej. 192.168.3.44:1433, `LNMEXDB1`) | DW, seguridad, RH (Employee) |
| Directorio Activo `corp.cmex.canon.com:389` | Inicio de sesión con usuario de Windows |
| Relay SMTP interno `VA-App-Mail.cusa.canon.com:25` (STARTTLS con el certificado público de `smtp-relay.gmail.com`) | Correos de las apps y alertas de la observabilidad |
| Apps de otros servidores (p. ej. `192.168.3.58`) | La observabilidad prueba que respondan (llegan desde 192.168.3.83) |
| `ssh.github.com:443` | Código (el puerto 22 a internet está bloqueado) |
| Repositorios de Ubuntu, Docker, imágenes (443) | Actualizaciones y construcción |
