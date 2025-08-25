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