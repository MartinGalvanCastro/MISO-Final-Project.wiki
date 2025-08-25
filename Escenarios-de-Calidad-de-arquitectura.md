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


## Escenario A-04.1: Pull Request con Cambios Críticos
| Elemento | Descripción |
|----------|-------------|
| Fuente de Estímulo | Desarrollador |
| Estímulo| PR con cambios en módulo de pedidos |
| Artefacto | Pipeline CI/CD completo |
| Entorno | Repositorio con 50,000 líneas de código, 500 tests |
| Respuesta | Ejecución paralela: lint + unit + integration + e2e |
| Medida de Respuesta | Pipeline completo ≤ 10 min, todos los gates verdes |
| Validación ASR | Dashboard CI muestra tiempo promedio < 10 min |


## Escenario A-04.2: Hotfix de Seguridad Urgente
| Elemento | Descripción |
|----------|-------------|
| Fuente de Estímulo | Equipo de seguridad |
| Estímulo | Parche crítico para CVE de alta severidad |
| Artefacto | Pipeline de release acelerado |
| Entorno | Emergencia, necesita llegar a producción en < 2 horas |
| Respuesta | Pipeline optimizado con tests críticos únicamente |
| Medida de Respuesta | Build + test + deploy ≤ 15 min total |
| Validación ASR | Pipeline de emergencia cumple SLA de tiempo |


## Escenario A-05.1: Error 500 en Endpoint Crítico
| Elemento | Descripción |
|----------|-------------|
| Fuente de Estímulo | Usuario web intentando crear pedido |
| Estímulo | Error interno del servidor (500) |
| Artefacto | Sistema de logging centralizado |
| Entorno | Producción, horario de alta actividad |
| Respuesta | Log estructurado captura contexto completo |
| Medida de Respuesta | Log disponible en ≤ 30s, traceabilidad completa |
| Validación ASR | Dashboard muestra contadores de errores actualizados |


## Escenario A-05.2: Monitoreo de Latencia de API
| Elemento | Descripción |
|----------|-------------|
| Fuente de Estímulo | Múltiples clientes consumiendo API |
| Estímulo | 200 requests/min a endpoint de inventario |
| Artefacto | Sistema de métricas APM |
| Entorno | Carga normal de producción |
| Respuesta | Captura métricas de latencia por endpoint |
| Medida de Respuesta | Métricas P95/P99 visibles en dashboard en tiempo real |
| Validación ASR | Panel muestra trends y alertas automáticas |


## Escenario A-06.1: Release Defectuoso Detectado
| Elemento | Descripción |
|----------|-------------|
| Fuente de Estímulo | Equipo de operaciones |
| Estímulo | Nueva versión causa errores 500 en 10% de requests |
| Artefacto | Sistema de deployment automatizado |
| Entorno | Producción, usuarios reportando problemas |
| Respuesta | Rollback automático a versión estable anterior |
| Medida de Respuesta | Rollback ejecutado en ≤ 5 min, errores se detienen |
| Validación ASR | Métricas muestran recuperación en ventana objetivo |


## Escenario A-06.2: Rollback Manual por Decisión de Negocio
| Elemento | Descripción |
|----------|-------------|
| Fuente de Estímulo | Product Owner |
| Estímulo | Nueva feature causa confusión en usuarios críticos |
| Artefacto | Sistema de feature flags y deployment|
| Entorno | Feedback negativo de clientes key |
| Respuesta | Rollback manual coordinado por DevOps |
| Medida de Respuesta | Feature desactivada/revertida ≤ 5 min |
| Validación ASR | Tiempo documentado en logs de deployment |


## Escenario A-07.1: Registro de Lote con Datos Incompletos
| Elemento | Descripción |
|----------|-------------|
| Fuente de Estímulo | Usuario de almacén |
| Estímulo | Intento de guardar lote sin fecha de vencimiento |
| Artefacto | Validador server-side de lotes (W-04) |
| Entorno | Formulario web de alta de lotes |
| Respuesta | Sistema bloquea guardado y muestra errores específicos |
| Medida de Respuesta | Validación inmediata, mensaje claro de campos faltantes |
| Validación ASR | 0% de lotes inválidos persisten en BD |


## Escenario A-07.2: Validación de Integridad en Carga Masiva
| Elemento | Descripción |
|----------|-------------|
| Fuente de Estímulo | Usuario administrativo |
| Estímulo | CSV con 1000 lotes, 10% con datos inválidos |
| Artefacto | Procesador de carga masiva (W-09) |
| Entorno | Importación nocturna de inventarios |
| Respuesta | Validación por lotes, reporte de errores detallado |
| Medida de Respuesta | Procesa válidos, rechaza inválidos con detalle específico |
| Validación ASR | Integridad de datos mantenida al 100% |


## Escenario A-08.1: Test de Carga Automatizado
| Elemento | Descripción |
|----------|-------------|
| Fuente de Estímulo | Sistema de testing automatizado |
| Estímulo | Test de carga con 100 requests/min durante 10 min |
| Artefacto | Endpoints críticos (login, inventario, pedidos) |
| Entorno | Staging equivalente a producción |
| Respuesta | Instrumentación captura métricas de latencia |
| Medida de Respuesta | P95 ≤ 2s visible en dashboard, alertas si supera |
| Validación ASR | Panel de métricas actualizado en tiempo real|


## Escenario A-08.2: Monitoreo en Producción Continuo
| Elemento | Descripción |
|----------|-------------|
| Fuente de Estímulo | Tráfico real de usuarios |
| Estímulo | Operación normal con 200 usuarios concurrentes |
| Artefacto | Sistema de APM en producción |
| Entorno | Lunes 10:00 AM, carga típica de inicio de semana |
| Respuesta | Captura continua de métricas de rendimiento |
| Medida de Respuesta | Dashboards muestran P95 < 2s, alertas configuradas |
| Validación ASR | Historial de métricas confirma cumplimiento SLA|


## Escenario A-09.1: Troubleshooting Error Crítico
| Elemento | Descripción |
|----------|-------------|
| Fuente de Estímulo | Administrador de sistemas |
| Estímulo | Error 500 reportado por cliente premium |
| Artefacto | Sistema de logs centralizados (API + Frontend + DB) |
| Entorno | Producción, necesidad de resolución rápida |
| Respuesta | Búsqueda correlacionada en logs de todos los componentes |
| Medida de Respuesta | Traza completa encontrada en ≤ 1 min |
| Validación ASR | Logs estructurados permiten troubleshooting efectivo|


## Escenario A-09.2: Análisis de Patrón de Errores
| Elemento | Descripción |
|----------|-------------|
| Fuente de Estímulo | Equipo de desarrollo |
| Estímulo | Spike en errores 4xx durante 2 horas |
| Artefacto | Dashboard de logs y analytics |
| Entorno | Investigación post-incidente |
| Respuesta | Agregación y análisis de logs centralizados |
| Medida de Respuesta | Patrón identificado, root cause determinado |
| Validación ASR | Logs unifican contexto de frontend, API y BD|


## Escenario A-10.1: Merge a Branch Principal
| Elemento | Descripción |
|----------|-------------|
| Fuente de Estímulo | Desarrollador |
| Estímulo | Merge de feature branch con 15 commits |
| Artefacto | Suite completa de pruebas automatizadas |
| Entorno | Branch principal, CI environment |
| Respuesta | Ejecución paralela de tests unitarios + integración |
| Medida de Respuesta | Tests completan < 10 min, bloquean defectos críticos |
| Validación ASR | Pipeline previene regresiones en funcionalidad crítica|


## Escenario A-10.2: Release Candidate Validation
| Elemento | Descripción |
|----------|-------------|
| Fuente de Estímulo | Pipeline de release |
| Estímulo | Tag de release candidate creado |
| Artefacto | Suite extendida incluyendo tests E2E críticos |
| Entorno | Pre-producción con datos sintéticos |
| Respuesta | Ejecución completa de regresión automática |
| Medida de Respuesta | 100% tests pasan, cobertura crítica > 90% |
| Validación ASR | Release bloqueado si hay fallas en tests críticos|