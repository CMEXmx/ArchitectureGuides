# <Herramienta>

> Copia este archivo como `<herramienta>.md` y llénalo **antes** de instalar. Borra estas notas al terminar.

| | |
|---|---|
| Para qué | <qué problema resuelve y quién la usa> |
| Dirección | https://<nombre>.corp.cmex.canon.com:<puerto> |
| Dónde vive | VM `<vm>` · 10.10.0.<X> · <vCPU> · <RAM> · <disco> · usuario `<vm>-admin` |
| Instalación | `/opt/<herramienta>/docker-compose.yml` · imagen `<imagen>:<versión>@sha256:<digest>` |
| Datos | Volumen `<nombre>` |
| Responsable | <persona o equipo> |
| Estado | 💡 Propuesta / 🛠 Instalando / ✅ En uso |

## 1. Cómo funciona

<Diagrama corto: qué recibe, de dónde lee, a quién habla. Qué accesos necesita y por qué son los mínimos.>

## 2. Requisitos (antes de instalar)

- [ ] IP y puerto asignados en [infraestructura/01](../infraestructura/01-servidor-y-red.md).
- [ ] Imagen con versión concreta + digest; contenedor sin root y endurecido ([estándar Docker](../infraestructura/02-estandar-docker.md)).
- [ ] Sin acceso anónimo; usuarios nominales o Directorio Activo.
- [ ] HTTPS con certificado de la CA interna ([TLS](../infraestructura/04-tls-certificados.md)).
- [ ] Qué datos guarda y cómo se respaldan.
- [ ] Qué accesos pide a otras VMs o servicios, y por qué.

## 3. Instalación

1. VM: [despliegues/01](../despliegues/01-app-nueva-en-hyper-v.md), secciones 3–7.
2. Compose:
   ```yaml
   services:
     <herramienta>:
       image: <imagen>:<versión>@sha256:<digest>
       restart: unless-stopped
       ports: ["<puerto>:<interno>"]
       volumes: [<datos>:/<ruta>]
   volumes:
     <datos>:
   ```
3. Puerto, firewall y DNS: despliegues/01, secciones 11–12.
4. Primer acceso y seguridad: <pasos>.

## 4. Operación

| Tarea | Cómo |
|---|---|
| Ver si está viva | |
| Reiniciar | |
| Logs | |

## 5. Mantenimiento

<Frecuencia de actualización, cómo actualizar, cómo revertir.>

## 6. Respaldo y restauración

| Qué | Dónde | Cuándo |
|---|---|---|
| | | |

## 7. Pendientes

-
