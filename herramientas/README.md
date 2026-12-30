# Herramientas compartidas

Servicios que no son una app de negocio, sino que ayudan a construir, desplegar u observar las apps. Viven en su
propia VM (no en la de una app) y cada una tiene su guía.

| Herramienta | Para qué | Estado | Guía |
|---|---|---|---|
| **Jenkins** | Desplegar las apps con un botón (manual, controlado) | ✅ En uso | [jenkins.md](jenkins.md) |
| **Grafana** | Tableros de salud: CPU, memoria, disco, contenedores, errores | 💡 Propuesta | — |
| **Prometheus** + node-exporter + cAdvisor | Juntar las métricas que muestra Grafana | 💡 Propuesta | — |
| **Loki** | Juntar los logs de todos los contenedores en un solo lugar | 💡 Propuesta | — |
| **Uptime Kuma** | Avisar si una app deja de responder | 💡 Propuesta | — |

## Agregar una herramienta

1. Copiar `_plantilla.md` (por escribir) como `<herramienta>.md` y llenarla **antes** de instalar.
2. Revisar que cumpla los estándares de [infraestructura/](../infraestructura/README.md): Docker endurecido, versión
   fija, HTTPS, sin acceso anónimo, respaldo.
3. Pedir puerto y nombre DNS, y anotarlos en el inventario.
4. Al terminar, cambiar su estado en esta tabla.
