# Contexto del Proyecto – logistics-service

## 1. Visión General
El `logistics-service` es un microservicio de la suite **NeoPlus Business Suite** (plataforma financiera/core bancario en .NET 10).  
Cubre el proceso completo de logística para **bienes**: desde la solicitud de compra hasta el despacho de mercadería, incluyendo maestros, cotizaciones, órdenes de compra, recepción (NEA), stock, salidas (PECOSA) y guías de remisión.

**Importante:** Si una Orden de Compra/Servicio es de tipo **Servicio**, no se generan NEA, PECOSA ni Guía de Remisión. El flujo termina en la OC.

## 2. Arquitectura y Stack
- **.NET 10 / C# / ASP.NET Core**
- **Arquitectura hexagonal** (API, Core, Infrastructure, Tests) – misma estructura que `humanresources-service`.
- **Base de datos:** PostgreSQL con múltiples esquemas por dominio (`wms`, `sourcing`, `procurement`, `receiving`, `ims`, `dispatch`, `master_data`, `logistics`).
- **Multi-tenancy:** resuelta por header `X-Tenant-Token` y factory pattern.
- **Mensajería:** RabbitMQ (opcional para eventos, no implementado aún).
- **Frontend:** Blazor WebAssembly con librería de componentes propia `NeoPlus.UiKit.Web`.
- **Microservicio de referencia:** `humanresources-service` (misma estructura de capas, multi-tenencia, UnitOfWork).

## 3. Flujo de Negocio (resumen)
1. **Requerimiento (Purchase Request):** un área detecta una necesidad y solicita productos con texto libre. Puede adjuntar imágenes de referencia.
2. **Cotización (Quotation):** logística pide hasta 3 cotizaciones por línea del requerimiento. Luego evalúa y aprueba una.
3. **Orden de Compra (Purchase Order):** nace de UNA cotización aprobada. Puede ser de **Bien** o **Servicio**.
   - Si es **Bien**: continúa el flujo normal (NEA, PECOSA, Guía).
   - Si es **Servicio**: el flujo termina aquí.
4. **Recepción – NEA:** el almacén recibe los bienes, cruza contra la OC y la guía del proveedor (puede subir XML). Se crea la Nota de Entrada al Almacén y se actualiza el stock.
5. **Salidas – PECOSA:** un área solicita bienes al almacén. Si hay stock se descuenta y se entrega; si no, se genera un pendiente de reposición que dispara un nuevo requerimiento.
6. **Guía de Remisión (Delivery Receipt):** se emite para traslados externos (1:1 con PECOSA). Estados: DRAFT → IN_TRANSIT → DELIVERED.
7. **Stock y Kardex:** movimientos de entrada/salida con trazabilidad completa.

## 4. Documentos de Referencia
Estos archivos contienen información detallada que debe consultarse durante la implementación:
- **NEA.md:** plantilla detallada de la Nota de Entrada al Almacén (secciones A-H).
- **PECOSA.md:** plantilla detallada del Pedido Comprobante de Salida (secciones A-H).
- **Logistica-db.md (v2):** esquema SQL unificado de todas las tablas (internas y externas) del sistema de logística.
- **Fase-0.md:** informe del análisis del ecosistema (frontend, componentes, microservicio de referencia).

**Nota sobre la prefactura:** Originalmente se contempló una prefactura de compras en logística, pero el cliente decidió postergarla. El `logistics-service` solo expone endpoints para consultar una NEA, de modo que otro módulo (contabilidad) pueda vincularla a una factura. No se implementa gestión de prefactura.

## 5. Modelos de Dominio (contra Logistica-db.md v2)
- **Requisition** (tabla `sourcing.requisition`): cabecera + `sourcing.requisition_detail` (líneas con `description` texto libre + `product_id` opcional + `unit_of_measure_id` + `status_code`). Puede tener archivos adjuntos en `sourcing.requisition_attachment`.
- **Quotation** (tabla `sourcing.quotation`): cabecera con `quotation_code`, `supplier_id`, `currency_id`, `validity_until`. Líneas en `sourcing.quotation_detail`. Máximo 3 por `requisition_detail_id`.
- **PurchaseOrder** (tabla `procurement.purchase_order`): una OC = una cotización aprobada. Sin snapshot JSONB. Campo `purchase_order_type_code` (GOODS/SERVICES).
- **NEA** (tabla `receiving.nea`): entrada al almacén vinculada a `receiving.inbound_shipment`. Líneas en `receiving.nea_detail` con cantidades ordered/shipped/received/accepted/rejected.
- **PECOSA** (tabla `dispatch.pecosa`): salida de almacén. Tipos de entrega: INTERNAL/EXTERNAL vía `dispatch.pecosa_delivery_type`.
- **DeliveryReceipt** (tabla `dispatch.delivery_receipt`): guía de remisión 1:1 con PECOSA.
- **InboundShipment** (tabla `receiving.inbound_shipment`): despacho entrante del proveedor vinculado a OC. Líneas en `receiving.inbound_shipment_detail`.
- **Stock** (tabla `ims.inventory_stock`): stock consolidado por organización/almacén/producto con `quantity_on_hand`, `quantity_reserved`, `quantity_available`.
- **StockMovement** (tablas `ims.inventory_movement` + `ims.inventory_movement_detail`): kardex con movimientos de entrada/salida.
- **SourcingAward** (tabla `sourcing.sourcing_award`): adjudicación formal de cotización a proveedor. Se crea al generar la OC.
- **PurchaseOrderDetail** (tabla `procurement.purchase_order_detail`): líneas de la OC, vinculadas a `sourcing_award`.
- **PurchaseOrderTerm** (tabla `procurement.purchase_order_term`): cláusulas y condiciones de la OC.
- **QuotationAttachment** (tabla `sourcing.quotation_attachment`): archivos adjuntos a la cotización.
- **RequisitionDetailAttachment** (tabla `sourcing.requisition_detail_attachment`): archivos adjuntos a nivel de línea de requerimiento.

## 6. Estados de los Documentos (Catálogos de Logistica-db.md)

Cada documento tiene una tabla de estados (`_status`) y una de transiciones (`_status_transition`) en la BD que validan las FK.

### 6.1 `sourcing.requisition_status` — Requerimiento

```
DRAFT ──→ SUBMITTED ──→ IN_PROGRESS ──→ COMPLETED
   │          │               │
   └── CANCELED         └── CANCELED    └── (terminal)
```

| Código | Descripción | ¿Terminal? |
|--------|-------------|:----------:|
| `DRAFT` | Borrador | No |
| `SUBMITTED` | Enviado | No |
| `IN_PROGRESS` | En proceso | No |
| `COMPLETED` | Completado | **Sí** |
| `CANCELED` | Cancelado | **Sí** |

### 6.2 `sourcing.quotation_status` — Cotización

```
REGISTERED ──→ APPROVED (terminal)
          ──→ REJECTED  (terminal)
          ──→ CANCELED  (terminal)
```

| Código | Descripción | ¿Terminal? |
|--------|-------------|:----------:|
| `REGISTERED` | Registrada | No |
| `APPROVED` | Aprobada | **Sí** |
| `REJECTED` | Rechazada | **Sí** |
| `CANCELED` | Cancelada | **Sí** |

> **Nota:** No existe estado `SUBMITTED` ni `EXPIRED`. El flujo va directo de REGISTERED a APPROVED/REJECTED/CANCELED.  
> `CANCELED` reemplaza al anterior `EXPIRED` (cuando `validity_until < today`).

### 6.3 `procurement.purchase_order_status` — Orden de Compra

```
DRAFT ──→ APPROVED ──→ SENT ──→ PARTIALLY_RECEIVED ──→ RECEIVED ──→ CLOSED
   │          │           │            │                  │
   └── CANCELED      └── CANCELED └── CANCELED       └── CANCELED    └── (terminal)
                            │
                            └── DELIVERED
```

| Código | Descripción | ¿Terminal? |
|--------|-------------|:----------:|
| `DRAFT` | Borrador | No |
| `APPROVED` | Aprobada | No |
| `SENT` | Enviada a proveedor | No |
| `PARTIALLY_RECEIVED` | Recepción parcial | No |
| `RECEIVED` | Recepción completa | **Sí** |
| `CANCELED` | Cancelada | **Sí** |
| `CLOSED` | Cerrada | **Sí** |

> **Nota:** Todos los códigos en INGLÉS (no `EMITIDA`, `ENVIADA`, `ANULADA` como en especificaciones anteriores).

### 6.4 `receiving.nea_status` — NEA (Inspección)

```
DRAFT ──→ INSPECTED ──→ APPROVED (terminal)
   │          │            │
   └── CANCELED       └── REJECTED (terminal)
```

| Código | Descripción | ¿Terminal? |
|--------|-------------|:----------:|
| `DRAFT` | Borrador | No |
| `INSPECTED` | Inspeccionado | No |
| `APPROVED` | Aprobado (actualiza stock) | **Sí** |
| `REJECTED` | Rechazado | **Sí** |
| `CANCELED` | Cancelado | **Sí** |

### 6.5 `dispatch.pecosa_status` — PECOSA

```
DRAFT ──→ SUBMITTED ──→ APPROVED ──→ DELIVERED (terminal)
   │          │            │
   └── CANCELED       └── CANCELED └── CANCELED
```

| Código | Descripción | ¿Terminal? |
|--------|-------------|:----------:|
| `DRAFT` | Borrador | No |
| `SUBMITTED` | Enviado | No |
| `APPROVED` | Aprobado | No |
| `DELIVERED` | Entregado | **Sí** |
| `CANCELED` | Cancelado | **Sí** |

### 6.6 `dispatch.delivery_receipt_status` — Guía de Remisión

```
DRAFT ──→ IN_TRANSIT ──→ DELIVERED (terminal)
   │          │
   └── CANCELED      └── CANCELED
```

| Código | Descripción | ¿Terminal? |
|--------|-------------|:----------:|
| `DRAFT` | Borrador | No |
| `IN_TRANSIT` | En tránsito | No |
| `DELIVERED` | Entregado | **Sí** |
| `CANCELED` | Cancelado | **Sí** |

### 6.7 `ims.inventory_movement_status` — Movimiento de Stock

```
DRAFT ──→ POSTED (terminal)
     ──→ CANCELED
```

| Código | Descripción | ¿Terminal? |
|--------|-------------|:----------:|
| `DRAFT` | Borrador | No |
| `POSTED` | Contabilizado | **Sí** |
| `CANCELED` | Cancelado | **Sí** |

### 6.8 Modelos Creados: `SourcingAward` + `PurchaseOrderDetail` + `RequisitionDetailAttachment`

| Modelo | Esquema | Tabla | Estado |
|--------|---------|-------|--------|
| `SourcingAward` | `sourcing` | `sourcing_award` | ✅ Creado, sin service que lo use |
| `PurchaseOrderDetail` | `procurement` | `purchase_order_detail` | ✅ Creado, sin service que lo use |
| `RequisitionDetailAttachment` | `sourcing` | `requisition_detail_attachment` | ✅ Creado, sin service que lo use |

### 6.9 `receiving.inbound_shipment` — Pendiente de Modelar

> ⚠️ Las tablas `receiving.inbound_shipment` y `receiving.inbound_shipment_detail` existen en la BD pero **no tienen modelo C#**.  
> `receiving.nea.inbound_shipment_id` es FK NOT NULL a `receiving.inbound_shipment(id)`. Necesario para precarga real de NEA.

## 6.10 Resumen de Endpoints vs Transiciones

| Servicio | Endpoint | Ruta | Transición |
|----------|----------|------|------------|
| Requisition | Approve | `PATCH /pecosa/{id}/approve` | DRAFT → SUBMITTED |
| Requisition | UpdateStatus | `PATCH /pecosa/{id}/status` | Cualquier transición válida |
| Quotation | Submit | `PATCH /quotations/{id}/submit` | Solo valida REGISTERED (no cambia estado) |
| Quotation | Evaluate | `PATCH /quotations/{id}/evaluate` | REGISTERED → APPROVED / REJECTED |
| PurchaseOrder | Emit | `PATCH /purchase-orders/{id}/emit` | DRAFT → APPROVED |
| PurchaseOrder | Send | `PATCH /purchase-orders/{id}/send` | APPROVED → SENT |
| PurchaseOrder | Cancel | `PATCH /purchase-orders/{id}/cancel` | Cualquiera → CANCELED (excepto RECEIVED/CLOSED) |
| NEA | Approve | `PATCH /nea/{id}/approve` | DRAFT/INSPECTED → APPROVED (actualiza stock) |
| NEA | Cancel | `PATCH /nea/{id}/cancel` | Cualquiera → CANCELED (excepto APPROVED) |
| PECOSA | Approve | `PATCH /pecosa/{id}/approve` | DRAFT → APPROVED |
| PECOSA | Attend | `PATCH /pecosa/{id}/attend` | Descuenta stock (no cambia estado) |
| PECOSA | Deliver | `PATCH /pecosa/{id}/deliver` | APPROVED → DELIVERED |
| PECOSA | Cancel | `PATCH /pecosa/{id}/cancel` | Cualquiera → CANCELED (excepto DELIVERED) |
| DeliveryReceipt | Transit | `PATCH /delivery-receipts/{id}/transit` | DRAFT → IN_TRANSIT |
| DeliveryReceipt | Deliver | `PATCH /delivery-receipts/{id}/deliver` | IN_TRANSIT → DELIVERED |
| DeliveryReceipt | Cancel | `PATCH /delivery-receipts/{id}/cancel` | Cualquiera → CANCELED (excepto DELIVERED) |

## 7. Reglas de Negocio Críticas (Actualizadas contra Logistica-db.md v2)
- **Máximo 3 cotizaciones** por línea de requerimiento.
- Una OC se crea **exclusivamente desde una cotización aprobada** (relación 1:1).
- **Sin snapshot JSONB** — `procurement.purchase_order` no tiene columna `snapshot_data`. Los datos se obtienen en tiempo real desde `sourcing.quotation` / `sourcing.quotation_detail`.
- Las órdenes de tipo **Servicio** (purchase_order_type_code = 'SERVICES') no pueden asociarse a NEA, PECOSA ni Guía.
- La NEA se vincula a `receiving.inbound_shipment`, no directamente a OC. La cadena es: OC → inbound_shipment → NEA.
- El XML de guía de proveedor se parsea con `SupplierGuideXmlParser`. Solo se retornan los datos parseados (no se persisten en BD por falta de columna `source_xml` en `receiving.nea`).
- Al aprobar la NEA se **incrementa el stock** en `ims.inventory_stock` y se registra movimiento en `ims.inventory_movement` (tipo `INBOUND_RECEIPT`).
- Al atender la PECOSA se **descuenta el stock** y se registra movimiento (tipo `OUTBOUND_ISSUE`). Si no hay stock suficiente, la línea se reporta como pendiente de reposición.
- Los PDFs son **mock** en todas las fases actuales (solo texto plano en `Encoding.UTF8.GetBytes`).
- Los productos se consultan desde `product-catalog-service` vía HTTP; el logistics-service no los crea.
- No existen campos de firmas booleanas en las tablas `receiving.nea` ni `dispatch.pecosa` de la BD actual.
- El proveedor requiere un `party_id` válido en `identity.party`. Se usa `SupplierService` para validación.

## 8. Convenciones Técnicas (contra Logistica-db.md v2)
- **Esquemas de BD por dominio:**
  | Dominio | Esquema | Tablas |
  |---------|---------|--------|
  | Identidad | `identity` | party, organization, address, identity_document |
  | RRHH | `hr` | worker |
  | Contabilidad | `account` | cost_center |
  | Almacén | `wms` | warehouse, warehouse_type, warehouse_status |
  | Sourcing/Requerimiento | `sourcing` | requisition, requisition_detail, quotation, quotation_detail, etc. |
  | Procurement/OC | `procurement` | purchase_order, purchase_order_type, purchase_order_status, etc. |
  | Recepción | `receiving` | inbound_shipment, nea, nea_detail, etc. |
  | Inventario | `ims` | inventory_stock, inventory_movement, inventory_movement_detail |
  | Despacho | `dispatch` | pecosa, pecosa_detail, delivery_receipt, delivery_receipt_detail |
  | Datos maestros | `master_data` | unit_of_measure, location, department, currency |
  | Logística (propio) | `logistics` | supplier |
- **NO usar `HasDefaultSchema("logistics")`** — cada entidad se mapea con `ToTable("tabla", "esquema")` en `ApplicationDbContext.OnModelCreating`.
- **PK:** `id` (BIGINT, autogenerado `GENERATED BY DEFAULT AS IDENTITY`)
- **Columnas de auditoría:** `created_at` (timestamptz), `updated_at` (timestamptz), `created_by` (FK a `identity.user`)
- **FK externas:** apuntan a tablas en sus esquemas correspondientes (ej. `identity.party(id)`, `hr.worker(id)`, `account.cost_center(id)`)
- **FK status:** todos los status tienen FK a su tabla catálogo `_status(code)` — los códigos deben coincidir exactamente (inglés, mayúsculas).
- **APIs:** `api/v1/logistics/...` con controladores REST
- **Autenticación:** JWT en header `Authorization: Bearer <token>` + `X-Tenant-Token` para multi‑tenencia
- **DbContext:** se obtiene mediante factory pattern (`IApplicationDbContextFactory`) que resuelve la cadena de conexión según el token de tenant
- **Patrones:** Unit of Work + Repository genérico, transacciones explícitas para operaciones de stock

## 9. Instrucciones para el Agente
Cada fase se entrega en un archivo JSON (fase1.json a fase11.json) con tareas específicas. Al completar una fase:

1. Realiza los cambios indicados (crear/editar archivos).
2. Ejecuta `dotnet build` desde la raíz de la solución y asegura 0 errores.
3. Ejecuta las validaciones manuales descritas en cada JSON.
4. Actualiza el **Archivo de Progreso** (`progress.md`) con:
   - Estado de la fase (✅ COMPLETADA o ❌ FALLIDA)
   - Fecha de finalización
   - Tu nombre o rol
   - Un resumen de 2-3 líneas con lo realizado y las incidencias
   - Commit hash del commit principal

**Orden estricto:** no se puede avanzar a la fase N sin haber completado la fase N-1.

**Ante dudas sobre formatos o esquemas:** consulta los archivos de referencia listados en la sección 4 antes de preguntar.