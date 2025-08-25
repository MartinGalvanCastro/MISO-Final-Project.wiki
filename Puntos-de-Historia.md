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

### Could (C)
- Ninguna identificada en este prototipo.  

### Won’t (W)
- Tiempo real estricto, notificaciones push, offline, integraciones AWS.  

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