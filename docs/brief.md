# Brief del proyecto · Feria Andina

## Contexto y pedido del cliente
- **Cliente:** Rosa Vilte · Cooperativa «Manos de la Quebrada».
- **Product Owner:** Lucía (Cardón Software).
- **Problema:** pérdida de pedidos y falta de visibilidad de stock y ventas mensuales (*«Necesitamos dejar de perder pedidos. En la última feria anotamos 40 en un cuaderno y por WhatsApp llegaron otros tantos. No sabemos qué tenemos en stock ni qué se vendió más en el mes»*).
- **Objetivo del producto:** entregar un MVP que permita publicar catálogos, controlar stock, registrar y gestionar pedidos, y consultar las ventas mensuales.

## Usuarios y roles
- **La cooperativa:** publica su catálogo, controla el stock, recibe pedidos y ve qué se vende.
- **El comprador:** mira los productos de una cooperativa, arma un pedido y lo confirma.

## Requerimientos funcionales (MVP)
| ID | Requerimiento | Origen / referencia previa |
|---|---|---|
| **RF1** | Dos roles (`cooperativa` y `comprador`) con login simple | M1–M2 (diseño de la API) |
| **RF2** | ABM de productos con stock | M3 (catálogo y `GET /productos`) |
| **RF3** | El comprador arma un pedido y lo confirma; no se puede pedir más que el stock | M4 (`POST /pedidos`, `409`) |
| **RF4** | La cooperativa cambia el estado del pedido: `recibido` → `preparado` → `entregado` | M4 (control de acceso) |
| **RF5** | Panel con ventas por producto y por mes | Nuevo en este módulo |

## Requerimientos no funcionales
- **Seguridad:** cada cooperativa ve y modifica solo lo suyo. Consultas parametrizadas. Sin secretos en el repositorio.
- **Calidad:** tests de las reglas de negocio (con casos borde) y de integración de los endpoints principales.
- **Automatización:** pipeline de CI que corre lint y tests en cada PR y bloquea el merge si fallan.
- **Usabilidad:** se usa bien en celular (muchas cooperativas trabajan desde el teléfono en la feria).
- **Mantenibilidad:** `README` reproducible para alguien nuevo, especificación OpenAPI actualizada y TypeScript sin `any`.

## Fuera de alcance en el MVP
- Pagos en línea.
- Envíos con seguimiento.
- Notificaciones.
- App nativa.

*(Principio de alcance: priorizar un MVP chico que funcione de punta a punta; si sobra tiempo, estos puntos pueden documentarse como próximos pasos en el `README`).*

## Criterios de éxito
- Se puede hacer el recorrido completo en vivo: publicar, pedir, cambiar estado y ver ventas.
- El pipeline está en verde en `main`.
- El `README` funciona en una carpeta limpia.
- La bitácora muestra cómo se usó la IA y qué impacto tuvo.
