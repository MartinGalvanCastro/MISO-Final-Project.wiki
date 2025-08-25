# A-01: SLA Disponibilidad (99.95% mensual)

## Escenario A-01.1: Falla de Infraestructura en Horario Crítico
| Elemento | Descripción |
|----------|-------------|
| Fuente de Estímulo | Servidor principal de aplicación |
| Estímulo| Falla de hardware durante horario pico (9:00-11:00 AM) |
| Artefacto | Plataforma web completa de MediSupply |
| Entorno | 200 usuarios activos procesando pedidos urgentes |
| Respuesta | Failover automático a servidor secundario |
| Medida de Respuesta | Downtime ≤ 26.4 minutos/mes, recuperación ≤ 3 minutos |
| Validación ASR | Monitoreo continuo demuestra uptime ≥ 99.95% mensual |


## Escenario A-01.2: Mantenimiento Programado Crítico
| Elemento | Descripción |
|----------|-------------|
| Fuente de Estímulo | Equipo DevOps |
| Estímulo| Despliegue de parche crítico de seguridad |
| Artefacto | Toda la infraestructura (web + móvil + API) |
| Entorno | Martes 3:00 AM, baja concurrencia (≤ 50 usuarios) |
| Respuesta | Despliegue blue-green sin interrupción |
| Medida de Respuesta | Interrupción ≤ 30 segundos, sin pérdida de sesiones activas |
| Validación ASR | Contribuye < 1 minuto al budget mensual de downtime |


## Escenario A-02.1: Consulta Inventario en Carga Normal
| Elemento | Descripción |
|----------|-------------|
| Fuente de Estímulo | Usuario web (analista de compras) |
| Estímulo| Búsqueda con filtros: producto + bodega + fechas |
| Artefacto | Módulo de consulta de inventario (W-03) |
| Entorno | 100 requests/min, base datos con 50,000 productos |
| Respuesta | Query a BD, aplicación de filtros, renderizado de resultados |
| Medida de Respuesta | P95 ≤ 2s, resultados exactos y ordenables |
| Validación ASR | Test de carga automático confirma P95 bajo 2s |


## Escenario A-02.2: Búsqueda de Catálogo Móvil
| Elemento | Descripción |
|----------|-------------|
| Fuente de Estímulo | Cliente móvil |
| Estímulo| Búsqueda con filtros simples en catálogo (M-04) |
| Artefacto | API de búsqueda de productos |
| Entorno | 50 búsquedas concurrentes, conexión 4G |
| Respuesta | Consulta optimizada con paginación y cache |
| Medida de Respuesta | Respuesta ≤ 2s, resultados relevantes |
| Validación ASR | Métricas de APM muestran P95 consistente |


## Escenario A-03.1: Pico de Demanda por Emergencia Sanitaria
| Elemento | Descripción |
|----------|-------------|
| Fuente de Estímulo | Múltiples hospitales simultáneamente |
| Estímulo| Brote epidémico requiere pedidos masivos urgentes |
| Artefacto | Sistema completo de procesamiento pedidos (W-05, M-02) |
| Entorno | 30 minutos de pico, 4 países, 300 clientes activos |
| Respuesta | Auto-escalado horizontal, balanceador de carga activo |
| Medida de Respuesta | ≥ 400 pedidos/min procesados, tasa éxito ≥ 99% |
| Validación ASR | Dashboard muestra throughput sostenido durante pico |


## Escenario A-03.2: Campaña de Vacunación Nacional
| Elemento | Descripción |
|----------|-------------|
| Fuente de Estímulo | Ministerios de Salud (4 países) |
| Estímulo| Pedidos coordinados de vacunas y suministros |
| Artefacto | Pipeline completo: pedido → validación → despacho |
| Entorno | Evento programado, 48 horas de alta demanda |
| Respuesta | Recursos pre-escalados, queue management |
| Medida de Respuesta | Pico de 600 pedidos/min, degradación < 5% |
| Validación ASR | Logs de sistema confirman throughput objetivo |
