# Herramientas compartidas

Servicios que no son una app de negocio, sino que ayudan a construir, desplegar u observar las apps. Viven en su
propia VM (no en la de una app) y cada una tiene su guía.

| Herramienta | Para qué | Estado | Guía |
|---|---|---|---|
| **Jenkins** | Desplegar las apps con un botón (manual, controlado) | ✅ En uso | [jenkins.md](jenkins.md) |
| **Observabilidad** (Grafana + Prometheus + blackbox + Alertmanager; node-exporter, cAdvisor y windows_exporter en cada máquina) | Qué hace cada VM, si cada app responde, cuándo vencen los certificados y **alertas por correo** | ✅ En uso | [observabilidad.md](observabilidad.md) |
| **Loki** | Juntar los logs de todos los contenedores en un solo lugar | 💡 Propuesta | — |

## Agregar una herramienta

1. Copiar [_plantilla.md](_plantilla.md) como `<herramienta>.md` y llenarla **antes** de instalar.
2. Revisar que cumpla los estándares de [infraestructura/](../infraestructura/README.md): Docker endurecido, versión
   fija, HTTPS, sin acceso anónimo, respaldo.
3. Pedir puerto y nombre DNS, y anotarlos en el inventario.
4. Al terminar, cambiar su estado en esta tabla.
