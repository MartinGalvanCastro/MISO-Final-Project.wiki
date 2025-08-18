## Objetivos, Restricciones y Requisitos de Calidad.

### Objetivos
- Incrementar los ingresos anuales en un 10% año a año durante los próximos 4 años, alcanzando $142,4 millones en el año 4.
- Reducir en un 60% las pérdidas por vencimiento de productos y en un 30% los pedidos rechazados en menos de dos años.
- Mejorar la eficiencia operativa mediante la optimización de inventarios y rutas de distribución.
- Garantizar la disponibilidad y el rendimiento de la plataforma para soportar picos de demanda en campañas sanitarias y emergencias.

### Restricciones de Negocio
- El equipo de trabajo no podrá ser de más de 4 personas para arquitectura (8 semanas) y 4 personas para desarrollo (8 semanas).
- La fecha de entrega del prototipo al finalizar las 16 semanas no es modificable, ya que está ligada al recaudo de inversión de riesgo.
- El presupuesto asignado para el desarrollo y despliegue inicial no puede exceder el monto aprobado por la gerencia.

### Restricciones de Tecnología
Como restricciones tecnológicas, el equipo definió el siguiente stack de desarrollo:
| Tecnología                         | Descripción |
|------------------------------------|-------------|
| Python 3.12 o superior             | Lenguaje de programación principal para el backend. |
| FastAPI                            | Framework web para construir APIs rápidas y eficientes en Python. |
| SQLAlchemy                         | ORM para mapear objetos a bases de datos SQL y simplificar operaciones. |
| Marshmallow                        | Biblioteca de serialización y deserialización de objetos en Python. |
| Pydantic                           | Librería para validación de datos y manejo de modelos en Python. |
| Pytest                             | Framework para la creación y ejecución de pruebas unitarias en el backend. |
| PostgreSQL                         | Motor de base de datos relacional open source. |
| Boto3                              | Librería de Python para interactuar con servicios de AWS. |
| AWS                                | Proveedor de servicios en la nube para infraestructura y despliegue. |
| Kubernetes                         | Orquestador de contenedores para despliegue y escalabilidad. |
| TypeScript                         | Lenguaje para el desarrollo del frontend web y móvil con tipado estático. |
| React (Next.js)                    | Framework de JavaScript/TypeScript para el desarrollo del frontend web. |
| ShadCN                             | Librería de componentes para React con diseño accesible y personalizable. |
| TailwindCSS                        | Framework de CSS para diseño responsivo y estilización rápida. |
| React Native                       | Framework de JavaScript/TypeScript para desarrollo de aplicaciones móviles nativas. |
| Jest                               | Framework de pruebas para JavaScript y TypeScript. |
| React Testing Library              | Librería para pruebas unitarias y de integración en componentes React. |
| React Native Testing Library       | Librería para pruebas unitarias y de integración en componentes React Native. |
| Detox                              | Framework para pruebas end-to-end en aplicaciones móviles. |
| SwaggerUI                          | Herramienta para documentar y probar APIs interactivamente. |
| Playwright                         | Herramienta para pruebas end-to-end en frontend web. |



### Requisitos de Calidad

Teniendo en cuenta el contexto de la aplicación y el planteamiento del problema, los atributos de calidad que se proyectan para el diseño detallado de la arquitectura y el desarrollo de la aplicación son:

* Disponibilidad – Nivel mínimo de 99,95% mensual para todos los componentes (web, API, BD y móvil).
* Rendimiento y Escalabilidad – Capacidad para procesar hasta 400 pedidos por minuto en picos de demanda y mantener un tiempo de respuesta máximo de 2 segundos en operaciones críticas.
* Seguridad – Autenticación multifactor, cifrado de datos sensibles y trazabilidad de operaciones críticas.
* Confiabilidad – Garantizar la correcta operación continua, con mecanismos de recuperación ante fallos.
* Usabilidad – Interfaz intuitiva y adaptable a distintos perfiles de usuario.
* Mantenibilidad – Código modular, documentación actualizada y facilidad de actualización.

### Backlog de Arquitectura
| Identificador | Atributo Calidad | Nombre | Descripción | Responsable |
|---------------|-----------------|--------|-------------|-------------|
| ARQ-01 | Disponibilidad | Acceso continuo plataforma | **Como** usuario de compras, **dado que** el sistema opera 7x24, **quiero** acceder a la plataforma web para realizar pedidos en cualquier momento, **esto debe suceder** sin interrupciones. | Usuario de compras |
| ARQ-02 | Rendimiento (sincronización) | Actualización estado pedido en tiempo real | **Como** operador logístico, **cuando** actualizo el estado de un pedido, **quiero** que la información se sincronice de inmediato con todos los usuarios autorizados, **esto debe suceder** en tiempo real. | Operador logístico |
| ARQ-03 | Rendimiento (latencia) | Consulta rápida de inventario | **Como** cliente institucional, **cuando** consulto el inventario, **quiero** obtener la respuesta rápidamente, **esto debe suceder** en tiempos definidos. | Cliente institucional |
| ARQ-04 | Escalabilidad / Throughput | Procesamiento masivo en campañas | **Como** sistema, **cuando** se presenten picos de demanda en campañas sanitarias, **quiero** procesar pedidos sin degradación significativa, **esto debe suceder** durante todo el evento. | Sistema |
| ARQ-05 | Seguridad | Protección de datos en pedidos | **Como** usuario autenticado, **cuando** accedo a datos de pedidos, **quiero** que la información esté protegida, **esto debe suceder** en todo momento. | Usuario autenticado |
| ARQ-06 | Tolerancia a fallos | Continuidad en fallas parciales | **Como** administrador, **cuando** un servicio del backend falle, **quiero** que las funciones críticas sigan disponibles, **esto debe suceder** de forma automática. | Administrador |
| ARQ-07 | Seguridad / Usabilidad | Login seguro y rápido | **Como** cliente, **cuando** inicio sesión, **quiero** que la autenticación sea rápida y segura, **esto debe suceder** en cada intento. | Cliente |
| ARQ-08 | Rendimiento (tiempo real) | Tracking de entregas sin retraso | **Como** transportista, **cuando** actualizo la ubicación de una entrega, **quiero** que el mapa de seguimiento muestre la nueva posición sin retrasos perceptibles, **esto debe suceder** mientras esté en ruta. | Transportista |
| ARQ-09 | Correctitud / Usabilidad | Búsqueda con filtros aplicados | **Como** usuario, **cuando** realizo una búsqueda de productos, **quiero** que los resultados incluyan filtros aplicados correctamente, **esto debe suceder** siempre. | Usuario |
| ARQ-10 | Trazabilidad / Auditabilidad | Historial completo de producto | **Como** auditor, **cuando** consulto el historial de un producto, **quiero** acceder a toda la traza desde ingreso hasta entrega, **esto debe suceder** sin omisiones. | Auditor |
| ARQ-11 | Integridad de datos | Validación de registro de lotes | **Como** encargado de almacén, **cuando** registro un nuevo lote, **quiero** que se valide la integridad de la información, **esto debe suceder** al momento de guardarla. | Encargado de almacén |
| ARQ-12 | Correctitud / Confiabilidad | Validación de stock en pedidos masivos | **Como** responsable de compras, **cuando** hago un pedido masivo, **quiero** que el sistema valide stock y disponibilidad en todos los almacenes, **esto debe suceder** antes de confirmarlo. | Responsable de compras |
| ARQ-13 | Usabilidad / Rendimiento | Navegación fluida en app web | **Como** usuario, **cuando** navego entre secciones de la aplicación web, **quiero** que la interfaz cargue sin recargar la página completa, **esto debe suceder** en cada navegación. | Usuario |
| ARQ-14 | Interoperabilidad | Exportación de reportes estándar | **Como** supervisor de operaciones, **cuando** se genera un reporte, **quiero** poder exportarlo en formatos estándar, **esto debe suceder** sin errores. | Supervisor de operaciones |
| ARQ-15 | Desplegabilidad / Disponibilidad | Despliegue sin tiempo de inactividad | **Como** sistema, **cuando** se despliega una nueva versión, **quiero** mantener la disponibilidad para los usuarios, **esto debe suceder** en cada release. | Sistema |
| ARQ-16 | Mantenibilidad / Testabilidad | Integración continua con pruebas | **Como** equipo de desarrollo, **cuando** integro código a la rama principal, **quiero** ejecutar pipelines automáticos de pruebas y análisis, **esto debe suceder** en cada commit. | Equipo de desarrollo |
| ARQ-17 | Disponibilidad / Confiabilidad | Operación offline en móvil | **Como** usuario móvil, **cuando** accedo a la app en zonas de baja conectividad, **quiero** que se guarden las operaciones para sincronizar luego, **esto debe suceder** sin pérdida de datos. | Usuario móvil |
| ARQ-18 | Observabilidad | Paneles de métricas en tiempo real | **Como** administrador, **cuando** consulto métricas del sistema, **quiero** obtener paneles en tiempo real, **esto debe suceder** con datos actualizados. | Administrador |
| ARQ-19 | Rendimiento (notificaciones) | Notificaciones instantáneas | **Como** cliente, **cuando** recibo una notificación de entrega, **quiero** que llegue al instante en todos mis dispositivos, **esto debe suceder** cada vez. | Cliente |
| ARQ-20 | Cumplimiento / Seguridad | Registro con metadatos completos | **Como** regulador, **cuando** reviso el cumplimiento de normativas, **quiero** que todos los registros tengan sello de tiempo y usuario, **esto debe suceder** en toda transacción. | Regulador |
