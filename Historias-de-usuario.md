## Backlog de Historias de Arquitectura

| ID   | Épica | Tipo | Historia (Arquitectura) | Criterios de aceptación | Pri | Pts |
|------|-------|------|--------------------------|--------------------------|-----|-----|
| A-01 | E8    | A    | **SLA disponibilidad**: definir y cumplir 99.95% mensual. | Dado el SLA, Cuando se monitorea uptime, Entonces disponibilidad mensual ≥99.95%. | M | 3 |
| A-02 | E8    | A    | **Desempeño consultas**: garantizar P95 ≤2s en inventario/búsqueda. | Dado test de carga de 100 req/min, Cuando se mide, Entonces P95 ≤2s. | M | 8 |
| A-03 | E8    | A    | **Throughput campañas**: soportar ≥400 pedidos/min en pico. | Dado escenario pico de 30 min, Cuando se mide, Entonces tasa éxito ≥99%. | M | 13 |
| A-04 | E7    | A    | **CI/CD**: pipeline con lint, unit, integration, e2e web smoke. | Dado PR, Cuando corre pipeline, Entonces tiempo total ≤10 min y gates verdes. | M | 8 |
| A-05 | E7    | A    | **Logging y métricas básicas**: app logs + contadores de requests/errores. | Dado endpoint, Cuando monitoreo, Entonces veo métricas y logs consultables. | S | 5 |
| A-06 | E8    | A    | **Rollback rápido**: ejecutar rollback en ≤5 min. | Dado release fallido, Cuando se detecta, Entonces rollback manual ≤5 min. | S | 8 |
| A-07 | E8    | A    | **Validación de lotes (integridad)**: asegurar reglas server-side. | Dado esquema, Cuando registro lote, Entonces bloquea campos obligatorios faltantes. | M | 3 |
| A-08 | E7    | A    | **Monitoreo tiempos de respuesta**: instrumentar métricas de latencia P95. | Dado test de carga, Cuando ejecuto, Entonces métricas visibles en panel y P95 ≤2s. | M | 5 |
| A-09 | E7    | A    | **Gestión de logs centralizados**: unificar logs de API, frontend y DB. | Dado error 5xx, Cuando consulto logs, Entonces encuentro traza en ≤1 min. | S | 8 |
| A-10 | E8    | A    | **Pruebas de regresión en pipeline**: unitarias + integración en cada merge. | Dado PR, Cuando se ejecuta pipeline, Entonces pruebas completan en <10 min y bloquean defectos críticos. | M | 8 |

## Backlog de Historias de Usuario — Web

| ID   | Épica | Tipo | Historia | Criterios de aceptación | Pri | Pts |
|------|-------|------|----------|--------------------------|-----|-----|
| W-01 | E1    | F    | **Autenticación**: como usuario, quiero iniciar sesión para acceder a la plataforma. | Dado credenciales válidas, Cuando inicio sesión, Entonces entro al dashboard en ≤2s y veo mi nombre. | M | 3 |
| W-02 | E1    | F    | **Gestión de roles**: como admin, quiero asignar roles (admin, compras, logística) para controlar permisos. | Dado un usuario, Cuando asigno rol, Entonces permisos se aplican en la próxima sesión. | M | 5 |
| W-03 | E2    | F    | **Consulta de inventario**: como analista, quiero filtrar por producto/bodega/lote. | Dado filtros, Cuando busco, Entonces obtengo resultados en ≤2s y los puedo ordenar. | M | 5 |
| W-04 | E2    | F    | **Alta de lotes**: como almacén, quiero registrar lotes con vencimiento validado. | Dado campos obligatorios, Cuando guardo, Entonces el sistema bloquea datos incompletos. | M | 5 |
| W-05 | E3    | F    | **Crear pedido**: como compras, quiero crear pedidos con validación de stock. | Dado un carrito, Cuando confirmo, Entonces se valida stock y recibo confirmación si hay disponibilidad. | M | 8 |
| W-06 | E3    | F    | **Editar/Cancelar pedido (antes de despacho)** | Dado pedido en estado “preparación”, Cuando edito/cancelo, Entonces queda auditado el cambio. | S | 5 |
| W-07 | E4    | F    | **Generar ruta**: como logística, quiero generar rutas (batch) y asignar vehículo. | Dado pedidos preparados, Cuando genero rutas, Entonces obtengo plan y hoja de ruta descargable. | S | 8 |
| W-08 | E4    | F    | **Seguimiento básico**: como logística, quiero ver estado de entrega con refresco manual. | Dado pedido despachado, Cuando consulto, Entonces veo estado actualizado al refrescar página. | S | 3 |
| W-09 | E5    | F    | **Carga masiva** (productos/proveedores vía CSV). | Dado CSV válido, Cuando importo, Entonces veo resumen de registros creados/omitidos. | M | 8 |
| W-10 | E5    | F    | **Exportación** (CSV/PDF/XLSX) de reportes estándar. | Dado filtros, Cuando exporto, Entonces descarga archivo sin errores de formato. | S | 5 |

## Backlog de Historias de Usuario — Móvil

| ID   | Épica | Tipo | Historia | Criterios de aceptación | Pri | Pts |
|------|-------|------|----------|--------------------------|-----|-----|
| M-01 | E6    | F    | **Login móvil**: como usuario, quiero iniciar sesión en la app. | Dado credenciales válidas, Cuando inicio, Entonces accedo a inicio en ≤2s. | M | 3 |
| M-02 | E6    | F    | **Crear pedido ligero**: como cliente, quiero crear pedidos desde catálogo. | Dado un cliente, Cuando agrego ítems, Entonces veo total y confirmo si hay stock. | M | 8 |
| M-03 | E6    | F    | **Mis pedidos**: como cliente, quiero ver listado y estado de mis pedidos. | Dado pedidos previos, Cuando abro “Mis pedidos”, Entonces veo estado actual (con refresco manual). | S | 3 |
| M-04 | E6    | F    | **Búsqueda catálogo**: como cliente, quiero aplicar filtros simples en el catálogo. | Dado filtros, Cuando busco, Entonces resultados en ≤2s. | S | 5 |
| M-05 | E6    | F    | **Detalle de pedido**: como cliente, quiero ver detalle de mis pedidos (productos, cantidades, estado). | Dado un pedido, Cuando abro el detalle, Entonces veo lista de ítems y estado en ≤2s. | S | 5 |
| M-06 | E6    | F    | **Editar perfil**: como cliente, quiero actualizar mis datos (nombre, dirección, teléfono). | Dado formulario, Cuando guardo cambios válidos, Entonces se reflejan inmediatamente en la próxima consulta. | S | 3 |
| M-07 | E6    | F    | **Historial de pedidos**: como cliente, quiero acceder a pedidos antiguos. | Dado pedidos anteriores, Cuando consulto “Historial”, Entonces se muestran en ≤2s. | S | 5 |
| M-08 | E6    | F    | **Confirmar entrega**: como cliente, quiero marcar un pedido como recibido. | Dado un pedido entregado, Cuando confirmo, Entonces queda marcado con sello de tiempo y usuario. | M | 3 |

## Priorización Global de Historias de Usuario y Arquitectura

| ID    | Historia (resumen)                        | Tipo | Pri | Pts |
|-------|-------------------------------------------|------|-----|-----|
| **Web** |
| W-01  | Autenticación web                         | F    | M   | 3   |
| W-02  | Gestión de roles                          | F    | M   | 5   |
| W-03  | Consulta de inventario                    | F    | M   | 5   |
| W-04  | Alta de lotes                             | F    | M   | 5   |
| W-05  | Crear pedido                              | F    | M   | 8   |
| W-06  | Editar/Cancelar pedido                    | F    | S   | 5   |
| W-07  | Generar ruta                              | F    | S   | 8   |
| W-08  | Seguimiento básico                        | F    | S   | 3   |
| W-09  | Carga masiva CSV                          | F    | M   | 8   |
| W-10  | Exportación reportes                      | F    | S   | 5   |
| **Móvil** |
| M-01  | Login móvil                               | F    | M   | 3   |
| M-02  | Crear pedido ligero                       | F    | M   | 8   |
| M-03  | Mis pedidos                               | F    | S   | 3   |
| M-04  | Búsqueda catálogo                         | F    | S   | 5   |
| M-05  | Detalle de pedido                         | F    | S   | 5   |
| M-06  | Editar perfil                             | F    | S   | 3   |
| M-07  | Historial de pedidos                      | F    | S   | 5   |
| M-08  | Confirmar entrega                         | F    | M   | 3   |
| **Arquitectura** |
| A-01  | SLA disponibilidad 99.95%                 | A    | M   | 3   |
| A-02  | Desempeño consultas P95 ≤2s               | A    | M   | 8   |
| A-03  | Throughput campañas ≥400 pedidos/min      | A    | M   | 13  |
| A-04  | CI/CD pipeline (≤10 min)                  | A    | M   | 8   |
| A-05  | Logging y métricas básicas                | A    | S   | 5   |
| A-06  | Rollback rápido ≤5 min                    | A    | S   | 8   |
| A-07  | Validación de lotes (integridad)          | A    | M   | 3   |
| A-08  | Monitoreo tiempos de respuesta P95        | A    | M   | 5   |
| A-09  | Logs centralizados                        | A    | S   | 8   |
| A-10  | Pruebas regresión en pipeline             | A    | M   | 8   |

---

## Resumen de Puntos y Priorización

### Must (M)
- **Web:** W-01, W-02, W-03, W-04, W-05, W-09  
- **Móvil:** M-01, M-02, M-08  
- **Arquitectura:** A-01, A-02, A-03, A-04, A-07, A-08, A-10  
**Total Must = 13 historias (pts = 81)**

### Should (S)
- **Web:** W-06, W-07, W-08, W-10  
- **Móvil:** M-03, M-04, M-05, M-06, M-07  
- **Arquitectura:** A-05, A-06, A-09  
**Total Should = 11 historias (pts = 68)**

---

## Capacidad del grupo

- **Equipo:** 4 desarrolladores.  
- **Duración:** 8 semanas (4 sprints de 2 semanas).  
- **Velocidad planeada:** ≈32 pts / sprint.  
- **Capacidad total:** ≈128 pts.  

### Comparación capacidad vs backlog
- **Total Must:** 81 pts (≈2.5 sprints).  
- **Total Should:** 68 pts (≈2 sprints).  
- **Total backlog (Must+Should):** 149 pts.  