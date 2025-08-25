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
## Backlog de Arquitectura (Corregido)

| Identificador | Atributo de Calidad              | Nombre                             | Descripción                                                                                                        | Responsable            |
|---------------|----------------------------------|------------------------------------|--------------------------------------------------------------------------------------------------------------------|------------------------|
| ARQ-01        | Disponibilidad                   | SLA de plataforma                   | Como usuario de compras, quiero que la plataforma web tenga una disponibilidad mínima del **99.95% mensual**, para garantizar acceso continuo a pedidos. | Usuario de compras      |
| ARQ-02        | Desempeño (sincronización)       | Actualización de estado de pedido   | Como operador logístico, quiero que al actualizar el estado de un pedido, este cambio se refleje en los usuarios autorizados en **≤ 2 segundos**. | Operador logístico      |
| ARQ-03        | Desempeño (latencia)             | Consulta de inventario              | Como cliente institucional, quiero que las consultas de inventario respondan en **≤ 2 segundos**, para tomar decisiones rápidas. | Cliente institucional   |
| ARQ-04        | Escalabilidad / Throughput       | Procesamiento en campañas           | Como sistema, quiero que durante campañas sanitarias se puedan procesar **≥ 400 pedidos por minuto**, sin degradación significativa. | Sistema                |
| ARQ-05        | Seguridad                        | Cifrado de datos sensibles          | Como usuario autenticado, quiero que los datos de mis pedidos se almacenen y transmitan cifrados con **AES-256 y TLS 1.3**, para proteger mi información. | Usuario autenticado     |
| ARQ-06        | Tolerancia a fallos              | Conmutación automática              | Como administrador, quiero que si un servicio backend falla, las funciones críticas se recuperen mediante conmutación automática en **≤ 30 segundos**. | Administrador           |
| ARQ-07        | Seguridad / Usabilidad           | Autenticación segura y rápida       | Como cliente, quiero que el inicio de sesión con MFA tome **≤ 5 segundos**, para acceder de forma segura y ágil. | Cliente                 |
| ARQ-08        | Desempeño (latencia tiempo real) | Tracking de entregas                | Como transportista, quiero que la ubicación de mis entregas se actualice en el mapa con un retraso máximo de **≤ 3 segundos**, para información confiable. | Transportista           |
| ARQ-09        | Usabilidad                       | Búsqueda eficiente                  | Como usuario, quiero que los resultados de búsquedas con filtros carguen en **≤ 2 segundos**, para encontrar rápidamente lo que necesito. | Usuario                 |
| ARQ-10        | Integridad de datos              | Validación de lotes                 | Como encargado de almacén, quiero que al registrar un lote, el sistema valide que todos los campos obligatorios estén completos y consistentes antes de guardarlo. | Encargado de almacén    |
| ARQ-11        | Confiabilidad                    | Validación en pedidos masivos       | Como responsable de compras, quiero que los pedidos masivos validen disponibilidad en todos los almacenes en **≤ 5 segundos**, para confirmar la orden. | Responsable de compras  |
| ARQ-12        | Usabilidad / Desempeño           | Navegación fluida en web            | Como usuario, quiero navegar entre secciones de la aplicación web con tiempos de carga de **≤ 1 segundo**, para una experiencia fluida. | Usuario                 |
| ARQ-13        | Interoperabilidad                | Exportación de reportes             | Como supervisor de operaciones, quiero exportar reportes en formatos estándar (CSV, PDF, XLSX) sin errores de conversión. | Supervisor de operaciones |
| ARQ-14        | Desplegabilidad / Disponibilidad | Despliegue sin downtime             | Como sistema, quiero que los despliegues de nuevas versiones no generen interrupciones mayores a **30 segundos**, para mantener disponibilidad. | Sistema                 |
| ARQ-15        | Mantenibilidad / Testabilidad    | Integración continua                | Como equipo de desarrollo, quiero que cada integración a la rama principal ejecute automáticamente pruebas unitarias y de integración con un tiempo máximo de pipeline de **≤ 10 minutos**. | Equipo de desarrollo    |

