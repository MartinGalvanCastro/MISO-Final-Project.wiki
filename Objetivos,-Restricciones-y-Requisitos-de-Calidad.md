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
| ARQ-01 | Disponibilidad | Acceso continuo plataforma | **Yo como** usuario de compras, **quiero** poder acceder a la plataforma web durante las 24 horas de los 7 días de la semana, **para** realizar pedidos sin depender de horarios específicos. | Usuario de compras |
| ARQ-02 | Desempeño (sincronización) | Actualización estado pedido en tiempo real | **Yo como** operador logístico, **quiero** que al actualizar el estado de un pedido, este cambio se sincronice con todos los usuarios autorizados en menos de 2 segundos, **para** mantener la información al día. | Operador logístico |
| ARQ-03 | Desempeño (latencia) | Consulta rápida de inventario | **Yo como** cliente institucional, **quiero** que las consultas de inventario respondan en menos de 2 segundos, **para** tomar decisiones rápidas sobre disponibilidad. | Cliente institucional |
| ARQ-04 | Escalabilidad / Throughput | Procesamiento masivo en campañas | **Yo como** sistema, **quiero** poder procesar hasta 50,000 pedidos simultáneos en campañas sanitarias, **para** evitar degradación significativa del servicio. | Sistema |
| ARQ-05 | Seguridad | Protección de datos en pedidos | **Yo como** usuario autenticado, **quiero** que los datos de mis pedidos se almacenen y transmitan cifrados con AES-256, **para** garantizar la protección de mi información. | Usuario autenticado |
| ARQ-06 | Tolerancia a fallos | Continuidad en fallas parciales | **Yo como** administrador, **quiero** que si un servicio del backend falla, las funciones críticas permanezcan disponibles mediante conmutación automática en menos de 30 segundos, **para** mantener la continuidad operativa. | Administrador |
| ARQ-07 | Seguridad / Usabilidad | Login seguro y rápido | **Yo como** cliente, **cuando** inicio sesión, **quiero** que la autenticación se realice en menos de 5 segundos, **para** acceder de forma rápida y segura. | Cliente |
| ARQ-08 | Desempeño (tiempo real) | Tracking de entregas sin retraso | **Yo como** transportista, **quiero** que la ubicación de mis entregas se actualice en el mapa de seguimiento con un retraso máximo de 3 segundos, **para** tener información confiable en ruta. | Transportista |
| ARQ-09 | Usabilidad | Búsqueda con filtros aplicados | **Yo como** usuario, **quiero** que al aplicar filtros en las búsquedas de productos, los resultados reflejen exactamente los criterios seleccionados, **para** encontrar más rápido lo que necesito. | Usuario |
| ARQ-10 | Trazabilidad / Auditabilidad | Historial completo de producto | **Yo como** auditor, **quiero** acceder al historial completo de un producto (desde ingreso hasta entrega) con sello de tiempo y usuario, **para** verificar el proceso sin omisiones. | Auditor |
| ARQ-11 | Integridad de datos | Validación de registro de lotes | **Yo como** encargado de almacén, **quiero** que al registrar un nuevo lote, el sistema valide que los campos obligatorios estén completos y consistentes, **para** evitar errores en el inventario. | Encargado de almacén |
| ARQ-12 | Confiabilidad | Validación de stock en pedidos masivos | **Yo como** responsable de compras, **quiero** que al realizar un pedido masivo, el sistema verifique en menos de 5 segundos la disponibilidad de stock en todos los almacenes, **para** confirmar la orden correctamente. | Responsable de compras |
| ARQ-13 | Usabilidad / Desempeño | Navegación fluida en app web | **Yo como** usuario, **quiero** navegar entre secciones de la aplicación web con tiempos de carga menores a 1 segundo, **para** tener una experiencia fluida. | Usuario |
| ARQ-14 | Interoperabilidad | Exportación de reportes estándar | **Yo como** supervisor de operaciones, **quiero** exportar reportes en formatos estándar como CSV, PDF y XLSX, **para** analizarlos en distintas herramientas sin errores. | Supervisor de operaciones |
| ARQ-15 | Desplegabilidad / Disponibilidad | Despliegue sin tiempo de inactividad | **Yo como** sistema, **quiero** que los despliegues de nuevas versiones no superen 30 segundos de interrupción, **para** mantener la plataforma disponible para los usuarios. | Sistema |
| ARQ-16 | Mantenibilidad / Testabilidad | Integración continua con pruebas | **Yo como** equipo de desarrollo, **quiero** que cada integración a la rama principal ejecute automáticamente pruebas unitarias y de integración, **para** asegurar calidad en cada commit. | Equipo de desarrollo |
| ARQ-17 | Disponibilidad / Confiabilidad | Operación offline en móvil | **Yo como** usuario móvil, **quiero** que mis operaciones en zonas sin internet se guarden localmente y se sincronicen en menos de 1 minuto al recuperar la conectividad, **para** no perder información. | Usuario móvil |
| ARQ-18 | Observabilidad | Paneles de métricas en tiempo real | **Yo como** administrador, **quiero** consultar paneles de métricas actualizados cada 5 segundos, **para** monitorear el desempeño del sistema en tiempo real. | Administrador |
| ARQ-19 | Rendimiento (notificaciones) | Notificaciones instantáneas | **Yo como** cliente, **quiero** recibir notificaciones de entrega en mis dispositivos con un retraso máximo de 2 segundos, **para** estar informado en tiempo real. | Cliente |
| ARQ-20 | Cumplimiento / Seguridad | Registro con metadatos completos | **Yo como** regulador, **quiero** que cada transacción incluya metadatos de usuario, hora y localización, **para** verificar el cumplimiento de normativas en auditorías. | Regulador |
