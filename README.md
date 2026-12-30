# Architecture Guides — Canon México

Estándares y guías para **desarrollar, montar, desplegar y operar** las aplicaciones internas de Canon México.
Aquí está lo que hay que saber para que una app nueva quede igual que las demás: segura, respaldada, fácil de
desplegar y fácil de entender por quien llegue después.

> Este repositorio **no guarda contraseñas, llaves ni certificados**. Solo dice *dónde viven* y *cómo se usan*.
> Los secretos van en el gestor de contraseñas del equipo.

---

## 1. Cómo está armado todo (vista general)

```
                       Red corporativa (dominio corp.cmex.canon.com)
                                         │
              DNS: analitica, jenkins, … → canonapps.corp.cmex.canon.com
                                         │
   ┌─────────────────────────────────────▼──────────────────────────────────────┐
   │  Servidor físico «canonapps» — Windows Server 2022 + Hyper-V               │
   │  Firewall de Windows (perfil Domain) · NAT por puerto · Arcserve (respaldo) │
   │                                                                            │
   │   ┌──────────── VM Ubuntu (una por app) ─────────────┐   ┌── VM tools ──┐  │
   │   │ ufw · SSH con llave · Docker Compose             │   │ Jenkins      │  │
   │   │  ┌────────┐   ┌─────┐   ┌─────┐   ┌───────────┐  │   │ Grafana      │  │
   │   │  │ nginx  │──▶│ web │──▶│ api │──▶│ base/otros│  │   └──────────────┘  │
   │   │  │ HTTPS  │   └─────┘   └─────┘   └───────────┘  │                     │
   │   │  └────────┘   solo nginx publica puerto          │                     │
   │   └──────────────────────────────────────────────────┘                     │
   └────────────────────────────────────────────────────────────────────────────┘
                                         │
          SQL Server corporativos (DW, seguridad, RH) · CA interna · correo (SMTP)
```

- **Una VM por aplicación** (Ubuntu Server LTS) dentro de Hyper-V. Si una app falla o se actualiza, las demás no se enteran.
- **Una VM por herramienta** compartida: Jenkins (despliegues) y observabilidad (Grafana, Prometheus y alertas por correo).
- **Todo corre en Docker Compose.** El único contenedor que publica un puerto es **nginx**; lo demás habla por redes internas de Docker.
- **HTTPS con la CA interna** del dominio: las PCs ya confían en ella, no hay avisos en el navegador.
- **Despliegue manual y controlado** desde Jenkins: un botón, sin pegar comandos en producción.
- **Respaldos en dos capas:** la app respalda sus datos dentro de su VM; Arcserve copia el servidor completo a otro servidor cada noche.

## 2. Principios (lo que no se negocia)

| # | Principio | En la práctica |
|---|---|---|
| 1 | **Seguro por omisión** | HTTPS, contenedores sin root y de solo lectura, secretos fuera del código, firewall que niega todo salvo lo necesario |
| 2 | **Repetible** | La app se instala con **un script** (`instalar.sh`) que se puede repetir sin romper nada; nada «a mano» que no esté escrito |
| 3 | **Versiones fijas** | Imágenes de Docker con etiqueta **y** digest; nada de `latest` en producción |
| 4 | **Aislado** | Una VM por app; puertos internos sin publicar; cuentas de base de datos con el mínimo permiso |
| 5 | **Respaldado y probado** | Sin respaldo programado y una restauración probada, la app no se anuncia |
| 6 | **Documentado** | Cada cambio de red, puerto, DNS o llave se anota en el inventario el mismo día |
| 7 | **Reversible** | Todo cambio tiene su «cómo regresar» escrito antes de aplicarlo |

## 3. Las guías

| Carpeta | Para qué | Empieza por |
|---|---|---|
| [infraestructura/](infraestructura/README.md) | Cómo está montado el servidor y los **estándares**: Docker, nginx, TLS, seguridad base, respaldos | Su README |
| [despliegues/](despliegues/README.md) | **Paso a paso** para publicar una app nueva en el servidor Windows (Hyper-V), actualizarla, regresarla de versión, y los errores que ya nos salieron | [01-app-nueva-en-hyper-v.md](despliegues/01-app-nueva-en-hyper-v.md) |
| [herramientas/](herramientas/README.md) | Una guía por herramienta compartida (**Jenkins**, **observabilidad**) y la plantilla para agregar otra | Su README |

## 4. Rutas rápidas

| Quiero… | Ve a |
|---|---|
| Desplegar una app nueva | [despliegues/01-app-nueva-en-hyper-v.md](despliegues/01-app-nueva-en-hyper-v.md) |
| Saber qué puerto o IP está libre | [infraestructura/01-servidor-y-red.md](infraestructura/01-servidor-y-red.md) → asignaciones |
| Registrar una app en Jenkins | [despliegues/01-app-nueva-en-hyper-v.md](despliegues/01-app-nueva-en-hyper-v.md) → sección 14 |
| Reglas de firewall (servidor y VM) | [despliegues/01-app-nueva-en-hyper-v.md](despliegues/01-app-nueva-en-hyper-v.md) → sección 17 |
| Armar el `docker-compose` de mi app | [infraestructura/02-estandar-docker.md](infraestructura/02-estandar-docker.md) y [03-estandar-nginx.md](infraestructura/03-estandar-nginx.md) |
| Ver cuándo vence un certificado | [infraestructura/04-tls-certificados.md](infraestructura/04-tls-certificados.md) |
| Revisar que corrieron los respaldos | [infraestructura/06-respaldos.md](infraestructura/06-respaldos.md) |
| Poner HTTPS o renovar un certificado | [despliegues/01-app-nueva-en-hyper-v.md](despliegues/01-app-nueva-en-hyper-v.md) → sección 13 |
| Instalar o mantener Jenkins | [herramientas/jenkins.md](herramientas/jenkins.md) |
| Ver cómo están las VMs y las apps | **https://grafana.corp.cmex.canon.com:8089** › «Mapa de VMs» |
| Vigilar una VM o servidor nuevo | [herramientas/observabilidad.md](herramientas/observabilidad.md) → secciones 4 y 6 |
| Vigilar una app o dirección nueva | [herramientas/observabilidad.md](herramientas/observabilidad.md) → sección 5 |
| Cambiar quién recibe las alertas, o silenciarlas | [herramientas/observabilidad.md](herramientas/observabilidad.md) → sección 7 |
| Agregar una herramienta | [herramientas/](herramientas/README.md) → plantilla |
| Actualizar o regresar una versión | [despliegues/02-actualizar-y-revertir.md](despliegues/02-actualizar-y-revertir.md) |
| Preparar el repositorio de una app nueva | [despliegues/04-requisitos-de-una-app.md](despliegues/04-requisitos-de-una-app.md) |
| Datos de una app ya desplegada | [despliegues/apps/](despliegues/apps/README.md) |
| Resolver un error raro | [despliegues/03-errores-comunes.md](despliegues/03-errores-comunes.md) |

## 5. Accesos que necesita quien opere el servidor

Las guías dicen **cómo**; sin estos accesos no se puede hacer nada. Cada persona con **sus propias** cuentas y llaves:
nada compartido.

| Para | Acceso | Cómo se obtiene |
|---|---|---|
| Entrar al servidor (escritorio remoto, Hyper-V, NAT, firewall, DNS) | Cuenta de dominio con permisos de administrador en SIS-3007 y para crear registros DNS | TI |
| Entrar a las VMs | **Llave SSH propia** (con frase de paso) dada de alta en cada VM | Alguien con acceso la agrega ([despliegues/01](despliegues/01-app-nueva-en-hyper-v.md), paso 5.2) |
| Consola de una VM (si falla SSH) | Contraseñas de `data-admin`, `jenkins-admin`, … | **Gestor de contraseñas del equipo** |
| Firmar certificados | Permiso de inscripción en la plantilla `WebServer` de la CA `cmex-corp-SIS-1526-CA` | TI (si no lo tiene, TI firma la solicitud) |
| Desplegar | **Usuario propio** en Jenkins | Un administrador de Jenkins |
| Crear deploy keys | Administrador del repositorio en GitHub (`CMEXmx`) | Dueño de la organización. Para desplegar no hace falta |
| Respaldos del servidor | Contacto del responsable de Arcserve (`\\SIS-2171`) | TI |

Documentos que **no** están en este repositorio (confidenciales), con el responsable de la infraestructura: el
inventario detallado y la auditoría de seguridad.

## 6. Recordatorios periódicos

Ponerlos en el calendario del equipo, con responsable:

| Cada | Qué | Guía |
|---|---|---|
| Mes | Mantenimiento de Jenkins (respaldo → imagen → plugins → despliegue de prueba) | [herramientas/jenkins.md](herramientas/jenkins.md#4-mantenimiento-mensual) |
| Mes | Revisión de cada VM con `~/auditar.sh` y del servidor (anexos A y B) | [despliegues/01](despliegues/01-app-nueva-en-hyper-v.md#anexo-a-revisión-del-servidor-solo-lee) |
| Mes | Parches del servidor físico, en ventana acordada con TI | [infraestructura/05](infraestructura/05-seguridad-base.md) |
| Semana | Revisar que corrieron los respaldos (app, Jenkins, Arcserve) | [infraestructura/06](infraestructura/06-respaldos.md#6-revisión-rápida) |
| Año | Probar una restauración (de la app y de una VM con Arcserve) | [infraestructura/06](infraestructura/06-respaldos.md#5-probar-una-restauración) |
| Mes | Revisar el «Mapa de VMs»: RAM, disco y contenedores cerca de su tope; ajustar antes de que alerten | [herramientas/observabilidad.md](herramientas/observabilidad.md#9-operación) |
| **Oct 2028** | Renovar los certificados de Central de Analítica, Jenkins y Grafana (vencen a fines de dic 2028; la alerta avisa 30 días antes) | [infraestructura/04](infraestructura/04-tls-certificados.md#4-renovar) |
| Al dar de baja a alguien | Quitar su llave de las VMs, su usuario de Jenkins y sus permisos; cambiar las contraseñas que conocía | [infraestructura/05](infraestructura/05-seguridad-base.md) |

## 7. Cómo mantener este repositorio

- **Se escribe en español**, en frases cortas y con comandos que se puedan copiar tal cual.
- Cada comando dice **dónde** se corre: *servidor (PowerShell admin)*, *VM (bash)* o *tu PC*.
- Si algo de aquí ya no es cierto, se corrige en el mismo cambio que lo hizo falso.
- Nada de contraseñas, llaves, certificados ni datos de personas. Hallazgos de seguridad abiertos **no** van aquí:
  van en la auditoría (documento confidencial, fuera de este repo).
- Una guía nueva sigue la forma de las existentes: *qué es · cuándo usarla · pasos · cómo comprobar · cómo revertir*.
