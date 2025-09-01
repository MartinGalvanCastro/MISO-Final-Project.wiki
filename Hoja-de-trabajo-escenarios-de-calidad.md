# Escenarios de Calidad de Arquitectura ASR

## Escenarios Disponibilidad:
### Escenario A-01.1 (Corrección): Falla en Microservicio por Cambio de Código en horario critico

| Elemento              | Descripción                                                                 |
|-----------------------|-----------------------------------------------------------------------------|
| **Fuente de Estímulo**| Equipo de desarrollo                                                        |
| **Estímulo**          | Despliegue de un cambio de código provoca que un contenedor del microservicio falle |
| **Artefacto**         | Microservicio de MediSupply                                                 |
| **Ambiente**          | Operación normal en horario pico (9:00–11:00 AM) con 200 usuarios activos   |
| **Respuesta**         | El sistema detecta el fallo, retira el contenedor defectuoso y lanza automáticamente una nueva instancia saludable del microservicio. El tráfico continúa dirigiéndose a instancias disponibles. |
| **Medida de Respuesta** | Tiempo de restauración ≤ 3 minutos; pérdida de solicitudes ≤ 0.1% durante la transición |
| **Validación ASR**    | Prueba de inyección de fallas demuestra que ante un despliegue erróneo, el sistema reemplaza el contenedor defectuoso en ≤ 3 min y mantiene disponibilidad ≥ 99.95% mensual |

### Escenario A-01.2 (Detección): Anomalía durante Mantenimiento Programado
| Elemento              | Descripción                                                                 |
|-----------------------|-----------------------------------------------------------------------------|
| **Fuente de Estímulo**| Equipo DevOps                                                    |
| **Estímulo**          | Ejecución de despliegue de parche crítico de seguridad                      |
| **Artefacto**         | Plataforma completa (web + móvil + API)                                     |
| **Ambiente**          | Mantenimiento programado en baja concurrencia (martes 3:00 AM, ≤ 50 usuarios activos) |
| **Respuesta**         | El sistema de monitoreo detecta incrementos anómalos en latencia o error rate durante el despliegue en paralelo (*blue-green*). |
| **Medida de Respuesta** | Tiempo de detección ≤ 60 segundos; precisión ≥ 95%; sin falsos negativos en pruebas controladas |
| **Validación ASR**    | Ensayos de despliegue demuestran detección de anomalías en ≤ 1 min con ≥ 95% de precisión |


## Escenarios Desempeño
### Escenario A-02.1: Consulta Inventario en Carga Normal
| Elemento              | Descripción                                                                 |
|-----------------------|-----------------------------------------------------------------------------|
| **Fuente de Estímulo**| Usuario web (analista de compras)                                           |
| **Estímulo**          | Búsqueda con filtros: producto + bodega + fechas                           |
| **Artefacto**         | Módulo de consulta de inventario (W-03)                                    |
| **Ambiente**          | Operación normal, 100 requests/min, base de datos con 50,000 productos     |
| **Respuesta**         | El sistema procesa la consulta aplicando filtros y devuelve la lista de resultados |
| **Medida de Respuesta** | P95 ≤ 2 segundos para la entrega de resultados; desviación estándar ≤ 0.5s |
| **Validación ASR**    | Test de carga automatizado confirma P95 ≤ 2s en consultas de inventario     |

### Escenario A-02.2: Búsqueda de Catálogo Móvil
| Elemento              | Descripción                                                                 |
|-----------------------|-----------------------------------------------------------------------------|
| **Fuente de Estímulo**| Cliente móvil                                                               |
| **Estímulo**          | Búsqueda con filtros simples en catálogo (M-04)                             |
| **Artefacto**         | API de búsqueda de productos                                                |
| **Ambiente**          | 50 búsquedas concurrentes desde red 4G                                      |
| **Respuesta**         | El sistema procesa la consulta y retorna los resultados en páginas (paginación con cache) |
| **Medida de Respuesta** | Tiempo de respuesta ≤ 2 segundos (P95); jitter ≤ 200 ms                    |
| **Validación ASR**    | Métricas de APM confirman P95 ≤ 2s bajo condiciones de prueba   


## Escenario Escalabilidad:
### Escenario A-03.1: Pico de Demanda por Emergencia Sanitaria
| Elemento              | Descripción                                                                 |
|-----------------------|-----------------------------------------------------------------------------|
| **Fuente de Estímulo**| Autoridades sanitarias y hospitales                                         |
| **Estímulo**          | Solicitudes masivas de pedidos incrementan la carga de 100 pedidos/min a 400 pedidos/min |
| **Artefacto**         | Sistema completo de procesamiento de pedidos (W-05, M-02)                   |
| **Ambiente**          | Operación normal                                                           |
| **Respuesta**         | El sistema escala automáticamente capacidad de cómputo y balanceo para sostener el incremento de carga |
| **Medida de Respuesta** | El sistema pasa de procesar 100 pedidos/min a 400 pedidos/min en ≤ 2 minutos |
| **Validación ASR**    | Prueba de carga demuestra escalado de 100→400 pedidos/min en ≤ 2 minutos    |


### Escenario A-03.2: Campaña de Vacunación Nacional
| Elemento              | Descripción                                                                 |
|-----------------------|-----------------------------------------------------------------------------|
| **Fuente de Estímulo**| Ministerios de Salud                                                        |
| **Estímulo**          | Pedidos coordinados incrementan la carga de 200 pedidos/min a 600 pedidos/min |
| **Artefacto**         | BE de MeddiSupply ( pedido → validación → despacho)                            |
| **Ambiente**          | Operación normal con evento programado                                      |
| **Respuesta**         | El sistema habilita recursos adicionales y mantiene el procesamiento sostenido |
| **Medida de Respuesta** | El sistema pasa de procesar 200 pedidos/min a 600 pedidos/min en ≤ 10 minutos |
| **Validación ASR**    | Ensayo controlado confirma escalado de 200→600 pedidos/min en ≤ 10 minutos  |

## Escenario Seguridad
### Escenario A-04.1: Confidencialidad en Pedidos
| Elemento | Descripción |
|----------|-------------|
| Fuente de Estímulo | Desarrollador |
| Estímulo| PR con cambios en módulo de pedidos |
| Artefacto | Pipeline CI/CD completo |
| Entorno | Repositorio con 50,000 líneas de código, 500 tests |
| Respuesta | Ejecución paralela: lint + unit + integration + e2e |
| Medida de Respuesta | Pipeline completo ≤ 10 min, todos los gates verdes |
| Validación ASR | Dashboard CI muestra tiempo promedio < 10 min |


### Escenario A-04.2: Integridad en Modificación de Inventario
| Elemento              | Descripción                                                                 |
|-----------------------|-----------------------------------------------------------------------------|
| **Fuente de Estímulo**| Usuario interno (gerente de bodega)                                         |
| **Estímulo**          | Actualiza el inventario (registro de ingreso o salida de productos)         |
| **Artefacto**         | Módulo de inventarios y logística                                           |
| **Ambiente**          | Operación normal                                                            |
| **Respuesta**         | Solo usuarios con rol autorizado pueden modificar inventario; todos los cambios quedan registrados en auditoría |
| **Medida de Respuesta** | 100% de las modificaciones son realizadas por usuarios autenticados y trazables |
| **Validación ASR**    | Revisión de logs y pruebas de auditoría demuestran integridad en 100% de los casos |

## Escenario Usabilidad
### Escenario A-05.1: Cancelación de Pedido en Progreso
| Elemento              | Descripción                                                                 |
|-----------------------|-----------------------------------------------------------------------------|
| **Fuente de Estímulo**| Usuario web (analista de compras)                                           |
| **Estímulo**          | Decide cancelar un pedido antes de confirmarlo                              |
| **Artefacto**         | Interfaz web del módulo de pedidos                                          |
| **Ambiente**          | Operación normal                                                            |
| **Respuesta**         | El sistema permite cancelar la acción de forma inmediata y muestra feedback claro de que el pedido fue cancelado |
| **Medida de Respuesta** | La cancelación se completa en ≤ 2 segundos y el usuario recibe confirmación visual inmediata (ej. mensaje de estado) |
| **Validación ASR**    | Pruebas de usabilidad muestran que ≥ 95% de usuarios logran cancelar un pedido en el primer intento |

### Escenario A-05.2: Feedback en Búsqueda de Inventario
| Elemento              | Descripción                                                                 |
|-----------------------|-----------------------------------------------------------------------------|
| **Fuente de Estímulo**| Usuario interno (operador logístico)                                        |
| **Estímulo**          | Realiza una búsqueda con filtros en el módulo de inventario                 |
| **Artefacto**         | Interfaz web de inventario                                                  |
| **Ambiente**          | Operación normal                                                            |
| **Respuesta**         | El sistema brinda feedback inmediato del estado de la búsqueda (loading, resultados parciales o mensaje de vacío) |
| **Medida de Respuesta** | El feedback aparece en ≤ 1 segundo y el 100% de las búsquedas muestran un estado claro al usuario |
| **Validación ASR**    | Pruebas con usuarios confirman que ≥ 90% identifican sin confusión el estado de la búsqueda |



## Escenario Mantenibilidad
### Escenario A-06.1:
| Elemento              | Descripción                                                                 |
|-----------------------|-----------------------------------------------------------------------------|
| **Fuente de Estímulo**| Desarrollador de MediSupply                                                 |
| **Estímulo**          | Cambia la fórmula de cálculo de descuento en pedidos institucionales         |
| **Artefacto**         | Módulo de reglas de negocio de pedidos                                      |
| **Ambiente**          | Tiempo de diseño (modificación en código fuente)                            |
| **Respuesta**         | Se modifica la regla, se prueba y se despliega en producción                 |
| **Medida de Respuesta** | El cambio se realiza y valida en ≤ 4 horas, afectando solo 1 módulo y sin introducir defectos |
| **Validación ASR**    | Registro de cambios y pruebas de regresión confirman modificación exitosa    |
 


### Escenario A-06.2:
| Elemento              | Descripción                                                                 |
|-----------------------|-----------------------------------------------------------------------------|
| **Fuente de Estímulo**| Administrador de MediSupply                                                 |
| **Estímulo**          | Ajusta el umbral mínimo de stock para alertas de inventario                 |
| **Artefacto**         | Archivo de configuración del módulo de inventario                           |
| **Ambiente**          | Tiempo de configuración (ajuste de parámetros antes o durante ejecución)     |
| **Respuesta**         | El sistema interpreta la nueva configuración sin necesidad de recompilar     |
| **Medida de Respuesta** | El parámetro se actualiza y aplica en ≤ 5 minutos                          |
| **Validación ASR**    | Pruebas en operación confirman que alertas responden al nuevo umbral         |
 

