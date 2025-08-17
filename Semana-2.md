### EDT
### Formato Arbol:
<img width="1500" height="950" alt="EDT" src="https://github.com/user-attachments/assets/cef779fb-49d4-4751-a3e6-03a3acd5a381" />

#### Formato Tabular:
| Código  | Entregable / Paquete de trabajo                              | Descripción breve |
|---------|--------------------------------------------------------------|-------------------|
| 1       | Documentación y Diseño                                       | Preparación de documentación base y diseño del sistema |
| 1.1     | Acta de constitución y alcance                               | Documento inicial con objetivos, criterios y alcance |
| 1.2     | Requisitos funcionales y no funcionales                      | Especificación de necesidades del sistema |
| 1.3     | Épicas y features                                            | Historias gruesas y funcionalidades principales |
| 1.4     | Diseño de arquitectura y modelo de datos                     | Definición técnica de la solución |
| 1.5     | UX/UI y mockups principales                                  | Diseño visual y experiencia de usuario |
| 1.6     | Estrategia de pruebas                                        | Plan de verificación y validación |
| 1.7     | Planificación y estimaciones iniciales                       | Cronograma y distribución de recursos |
| 2       | Desarrollo                                                   | Construcción de los componentes del sistema |
| 2.1     | Infraestructura y ambientes                                  | Preparación de entornos de desarrollo |
| 2.1.1   | Configuración de repositorios y control de versiones         | Git y flujo de trabajo |
| 2.1.2   | Configuración de entornos locales y remotos                  | Preparación de entornos de trabajo |
| 2.2     | Backend                                                      | Desarrollo de la capa de servicios y lógica de negocio |
| 2.3     | Aplicación Web                                               | Desarrollo de la interfaz web |
| 2.4     | Aplicación Móvil                                             | Desarrollo de la interfaz móvil |
| 3       | Pruebas                                                      | Validación de calidad del sistema |
| 3.1     | Pruebas unitarias                                            | Validación a nivel de componente |
| 3.2     | Pruebas de integración                                       | Verificación de comunicación entre módulos |
| 3.3     | Pruebas E2E                                                  | Validación de flujos completos |
| 4       | Despliegue                                                   | Puesta en marcha de la solución |
| 4.1     | Instalación de ambiente de producción                        | Preparación de infraestructura |
| 4.2     | Publicación en producción                                    | Lanzamiento de la aplicación |
| 5       | CI/CD y Automatización                                       | Automatización de integración y entrega |
| 5.1     | Integración continua (CI)                                    | Pipelines automáticos de construcción y prueba |
| 5.1.1   | Configuración para servicios backend                         | CI para backend y otros servicios |
| 5.1.2   | Configuración para interfaz web                              | CI para frontend web |
| 5.1.3   | Configuración para interfaz móvil                            | CI para frontend móvil |
| 5.2     | Entrega continua (CD)                                        | Deploy automatizado |
| 5.2.1   | Deploy a producción                                          | Pipeline de prod |
| 5.3     | Automatización de pruebas en pipeline                        | Ejecución automática de pruebas |
| 6       | Gerencia de Proyecto                                         | Gestión y supervisión del proyecto |
| 6.1     | Inicio del proyecto                                          | Arranque del proyecto |
| 6.2     | Planeación detallada                                         | Organización y fases |
| 6.3     | Estimación y priorización                                    | Valoración de esfuerzo y orden de ejecución |
| 6.4     | Ejecución y seguimiento                                      | Control de avance |
| 6.5     | Control de cambios y gestión de riesgos                      | Administración de variaciones |
| 6.6     | Cierre y lecciones aprendidas                                | Finalización del proyecto |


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


## Estrategia de pruebas

### Aplicación bajo pruebas
**Nombre Aplicación:** MediSupply  
**Versión:** 1.0  
**Descripción:** MediSupply es una plataforma web y móvil para la gestión integral de compras, inventarios y distribución de insumos médicos, enfocada en optimizar rutas, reducir pérdidas por vencimiento y mejorar la eficiencia operativa.

#### Componentes para probar (Funcionalidades Core)

**Aplicación web:**
- Registro y autenticación de usuarios.
- Gestión de inventario y consulta en tiempo real.
- Registro y validación de lotes con fechas de vencimiento.
- Creación, validación y seguimiento de pedidos.
- Generación y asignación de rutas de distribución.
- Visualización de ubicación y estado de entregas.
- Carga masiva de productos y proveedores.
- Exportación de reportes en formatos estándar.
- Gestión de usuarios y roles con control de acceso.

**Aplicación móvil (fuerza de ventas y clientes):**
- Autenticación de usuario.
- Creación de pedidos con validación de stock.
- Consulta del estado de pedidos y entregas programadas.
- Navegación fluida entre secciones sin recargas completas.

**API y Backend:**
- Endpoints REST para consumo desde web y móvil.
- Validación de datos y reglas de negocio.
- Gestión transaccional con PostgreSQL.
- Auditoría y trazabilidad de operaciones críticas.

#### Diagrama de Arquitectura
Ver apartado 4, Visión de arquitectura.

#### Diagrama de Contexto
Ver apartado 4, Visión de arquitectura.

### Contexto de la estrategia de pruebas

#### Objetivo principal
Ejecutar pruebas continuas durante el desarrollo del proyecto, incluyendo pruebas manuales y automatizadas sobre las funcionalidades core, verificando la calidad, disponibilidad, rendimiento y correctitud de la aplicación para cumplir con los objetivos de negocio y requisitos no funcionales establecidos.

#### Objetivos específicos
- Ejecutar pruebas unitarias, de integración y E2E sobre los módulos principales.
- Validar el cumplimiento de requisitos funcionales y no funcionales.
- Automatizar pruebas en web y móvil para optimizar tiempos y repetibilidad.
- Evaluar la capacidad de la plataforma en escenarios de alta carga.
- Garantizar la disponibilidad y correcto funcionamiento en despliegues sin interrupción.

#### Duración de la iteración de pruebas

| Sprint | Objetivo | Duración | Semana | Esfuerzo |
|--------|----------|----------|--------|----------|
| 1 | Diseño de pruebas y casos de prueba | 4 h | 1 | 1 h por tester |
| 1 | Definición de casos positivos y negativos | 4 h | 1 | 1 h por tester |
| 2 | Creación de pruebas unitarias (Pytest, Jest) | 8 h | 2 | 2 h por tester |
| 3 | Pruebas de integración API | 8 h | 3 | 2 h por tester |
| 3 | Pruebas de performance (k6) | 8 h | 3 | 2 h por tester |
| 4 | Pruebas E2E web (Playwright) | 8 h | 4 | 2 h por tester |
| 5 | Pruebas E2E web (Playwright) | 8 h | 5 | 2 h por tester |
| 6 | Pruebas de integración pipeline CI/CD | 8 h | 6 | 2 h por tester |
| 6 | Pruebas E2E móvil (Detox) | 8 h | 6 | 2 h por tester |
| 7 | Pruebas E2E móvil (Detox) | 8 h | 7 | 2 h por tester |
| 7 | Pruebas de aceptación | 8 h | 7 | 2 h por tester |

### Presupuesto de pruebas

#### Recursos Humanos
4 testers internos, con disponibilidad total de **64 horas** durante el proyecto, distribuidas según la planificación por sprint.

#### Recursos Computacionales
- 3 estaciones con Windows 11, 16 GB RAM, SSD 1 TB, Intel Core i7 o superior, navegadores Chrome, Firefox.
- 1 estación Mac (Apple M1 Pro, 16 GB RAM) con navegadores Chrome y Safari.
- Dispositivos móviles Android e iOS para pruebas físicas y emuladas.

#### Recursos Económicos
No se asigna presupuesto adicional para subcontratación; todo el proceso se ejecutará internamente dado que el presupuesto para las pruebas está asignado dentro del presupuesto global del proyecto. 

### Tipos de pruebas

| Nivel | Tipo | Técnica | Objetivo |
|-------|------|---------|----------|
| Unitario | Funcionales y caja blanca | Pytest, Jest | Validar el correcto funcionamiento de componentes individuales. |
| Integración | Funcionales y caja negra | Playwright API testing | Verificar la comunicación y flujo de datos entre módulos. |
| Performance | No funcionales | k6 | Validar tiempos de respuesta y resistencia bajo carga. |
| Aceptación | E2E | Playwright, Detox | Validar flujos completos en web y móvil antes de release. |

### Distribución de esfuerzo
Se aplicará el modelo piramidal de automatización: **60% pruebas unitarias**, **25% de integración**, **15% E2E**.  
La ejecución será continua, alineada con el ciclo de desarrollo, para detectar y corregir defectos lo antes posible.


## Visión de Arquitectura
### Problema a resolver
Las pérdidas por vencimiento de productos, los pedidos rechazados y los cuellos de botella en la operación (inventario, preparación y distribución) afectan ingresos, servicio y reputación. Se requiere una plataforma que orqueste compras, inventario, pedidos y logística para reducir mermas, mejorar tiempos y soportar picos de demanda (campañas y emergencias).

### Objetivos:
El proyecto MediSupply tiene como finalidad desarrollar una plataforma integral para la gestión eficiente de pedidos, inventarios y distribución de insumos médicos, garantizando altos niveles de disponibilidad, seguridad y rendimiento.

#### Objetivos estratégicos

* **Operaciones y logística:** Optimizar los procesos de gestión de inventarios, rutas de distribución y coordinación logística para asegurar la entrega oportuna de insumos médicos en todas las regiones de cobertura.
* **Clientes institucionales:** Facilitar la relación y colaboración con hospitales, clínicas, centros médicos y entidades de salud pública, asegurando que la plataforma responda a sus necesidades operativas y de abastecimiento.
* **Tecnología:** Proveer una infraestructura tecnológica escalable, segura y de alta disponibilidad que soporte las operaciones críticas, manteniendo la capacidad de respuesta en contextos de alta demanda como campañas sanitarias o emergencias.

#### Objetivos específicos

* Incrementar los ingresos anuales en un 10 % año a año durante los próximos 4 años, alcanzando 42,4 millones en el año 4.
* Reducir en un 60 % las pérdidas por vencimiento de productos y en un 30 % los pedidos rechazados en menos de dos años.
* Mejorar la eficiencia operativa mediante la optimización de inventarios y rutas de distribución.
* Garantizar la disponibilidad y el rendimiento de la plataforma para soportar picos de demanda en campañas sanitarias y emergencias.

### Restricciones
#### Restricciones de Negocio:
- El equipo de trabajo no podrá ser de más de 4 personas para arquitectura (8 semanas) y 4 personas para desarrollo (8 semanas).
- La fecha de entrega del prototipo al finalizar las 16 semanas no es modificable, ya que está ligada al recaudo de inversión de riesgo.
- El presupuesto asignado para el desarrollo y despliegue inicial no puede exceder el monto aprobado por la gerencia.

#### Restricciones de Tecnologia:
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


### Riesgos
#### Riesgos de negocio
* **Variaciones en la demanda**: Fluctuaciones imprevistas en los pedidos, especialmente en contextos de emergencia sanitaria, que pueden impactar los niveles de servicio.
* **Restricciones presupuestales**: Posible insuficiencia de fondos para cubrir necesidades adicionales no previstas en la fase inicial.
* **Dependencia de la fecha de entrega**: El plazo de 16 semanas para el prototipo es inamovible, lo que limita el margen de maniobra ante retrasos.
#### Riesgos técnicos
* **Integración entre componentes**: Fallas o incompatibilidades en la comunicación entre microservicios, APIs y aplicaciones cliente.
* **Escalabilidad bajo alta demanda**: Riesgo de degradación de rendimiento en campañas sanitarias masivas o emergencias.
* **Disponibilidad de la infraestructura**: Interrupciones o fallos en servicios de nube o en Kubernetes que afecten la operación continua.
#### Riesgos operativos
* **Falta de recursos especializados**: Limitaciones en la cantidad y especialización del personal de arquitectura y desarrollo asignado al proyecto.
* **Gestión de inventarios y trazabilidad**: Errores en el registro o seguimiento de productos que puedan generar pérdidas o incumplimientos regulatorios.
* **Capacitación de usuarios**: Riesgo de baja adopción si no se capacita adecuadamente a los usuarios finales e institucionales en el uso de la plataforma.

### Estimado para construir la aplicación:
Basandose en el EDT desarrollado, el equipo definio que el esfuerzo estimado para desarrollar la plataforma de MeddiSupply es de 96 horas / desarrollador contando con un equipo de 4 desarolladores durante 8 semanas.

#### Modelo de Contexto

<img width="1134" height="976" alt="image" src="https://github.com/user-attachments/assets/44df2348-755f-4d30-9594-7ade4ee0b7ef" />

#### Modelo de Dominio

![Modelo dominio](https://github.com/user-attachments/assets/c5d396d1-b941-495f-b973-6ce26cf0494a)

**Product**

**Qué es**: definición única del SKU.  
**Campos clave**: `productId`, `name`, `category`, `isControlled`, `unitPrice`, `storageTempRange`, `requiresColdChain`, `policiesJson`.  
**Responsabilidad**: centralizar atributos comerciales y restricciones básicas (temperatura, control sanitario) y compactar reglas tributarias/regulatorias por país en `policiesJson`.  
**Reglas**:
- Si `isControlled = true`, aplicar validaciones adicionales en compras/ventas.  
- Si `requiresColdChain = true`, solo permitir almacenes que soporten cadena de frío.  
**Relaciones**: referenciado por `PurchaseOrderItem`, `StockItem`, `OrderItem`.

**Supplier**

**Qué es**: proveedor que oferta productos.  
**Campos**: `supplierId`, `name`.  
**Responsabilidad**: origen de órdenes de compra.  
**Relaciones**: `PurchaseOrder` apunta a un `Supplier`.

**PurchaseOrder / PurchaseOrderItem**

**Qué es**: solicitud de abastecimiento al proveedor.  
**Campos**:
- `PurchaseOrder`: `poId`, `status`, `createdAt`, `supplierId`.  
- `PurchaseOrderItem`: `productId`, `quantity`, `unitCost`, `expectedDate`.  
**Responsabilidad**: registrar cantidades/costos y habilitar recepción de stock.  
**Reglas**:
- `status`: `Draft → Approved → Received/Closed`.  
- Validar cadena de frío al aprobar.  
**Relaciones**: `PurchaseOrder` 1—* `PurchaseOrderItem`.

**Warehouse**

**Qué es**: bodega o centro de distribución.  
**Campos**: `whId`, `country`, `supportsColdChain`.  
**Responsabilidad**: contexto físico para existencias y despachos.  
**Relaciones**: 1—* con `StockItem`; 1—* con `Shipment`.

**StockItem**

**Qué es**: existencia por producto y lote dentro de una bodega.  
**Campos**: `stockId`, `productId`, `warehouseId`, `batch`, `expirationDate`, `qty`, `reservedQty`.  
**Responsabilidad**: disponibilidad operativa para reserva/fulfillment; trazabilidad por lote y vencimiento.  
**Reglas**:
- `reservedQty ≤ qty`.  
- No reservar si `expirationDate` vencida.  
**Relaciones**: pertenece a un `Warehouse` y referencia un `Product`.

**Institution**

**Qué es**: cliente institucional (hospital, clínica, laboratorio).  
**Campos**: `institutionId`, `name`, `type`, `geoLocation`, `taxId`, `accountManagerId`.  
**Responsabilidad**: origen de pedidos y base para reportes comerciales.  
**Reglas**: `taxId` validado antes de permitir pedidos.

**Order / OrderItem**

**Qué es**: pedido del cliente.  
**Campos**:
- `Order`: `orderId`, `institutionId`, `status`, `createdAt`, `promisedETA`.  
- `OrderItem`: `productId`, `quantity`, `unitPrice`.  
**Responsabilidad**: registrar intención de compra y reservar stock antes de confirmar.  
**Reglas**:
- Confirmar solo si reserva de stock exitosa.  
- `promisedETA` se calcula al confirmar.  
**Relaciones**: `Institution` 1—* `Order`; `Order` 1—* `OrderItem`; `Order` 1—* `Shipment`.

**Shipment**

**Qué es**: cumplimiento del pedido.  
**Campos**: `shipmentId`, `orderId`, `warehouseId`, `status`, `eta`.  
**Responsabilidad**: estado logístico y ETA sin modelar rutas ni vehículos.  
**Reglas**: transición de estados simple (`Ready → InTransit → Delivered/Returned`).  
**Relaciones**: `Shipment` pertenece a un `Order` y se origina en un `Warehouse`.

#### Modelo de Componentes

![Modelo componentes](https://github.com/user-attachments/assets/1f3919f5-284f-4d52-8597-c57de1008615)

**Capa de Cliente**

- **Web App (Backoffice)**: usada por administrativos y supervisores. Gestionan productos, proveedores, pedidos y reportes.
- **Mobile App – Fuerza de Ventas**: usada por gerentes de cuenta en campo. Permite consultar clientes, registrar visitas y crear pedidos en tiempo real.
- **Mobile App – Clientes**: usada directamente por hospitales, clínicas o laboratorios para crear pedidos, consultar estados y recibir notificaciones de entregas.

**Capa de Perímetro**

- **API Gateway**: único punto de entrada. Hace enrutamiento de peticiones, balanceo de carga y protege de ataques (rate limiting, WAF).  
- **Auth Service**: gestiona la autenticación (MFA, JWT). Garantiza que solo usuarios válidos entren.  


**Capa de Orquestación (BFF – Backend for Frontend)**

- **BFF Web** y **BFF Mobile**: adaptan las respuestas de los microservicios al formato que necesita cada frontend (ejemplo: juntar varias consultas en una sola llamada para reducir latencia).  

**Capa de Servicios de Dominio**

- **CatalogoService**: gestiona productos y sus políticas básicas (condiciones de almacenamiento, control sanitario, impuestos por país).  
- **PurchasingService**: maneja proveedores y órdenes de compra. Se conecta con bancos si hace falta procesar pagos.  
- **InventoryService**: controla stock por bodega y lote (`StockItem`). Atiende reservas para pedidos.  
- **OrderService**: gestiona los pedidos de los clientes institucionales. Solo confirma si hay inventario reservado.  
- **ShipmentService**: se encarga de los envíos. Relaciona un pedido con la bodega de salida y mantiene estados (`Ready → InTransit → Delivered`). Puede consultar mapas y telemetría (IoT).

**Infraestructura Compartida**

- **Cache (Redis)**: acelera consultas calientes (ejemplo: disponibilidad de inventario, productos frecuentes).  
- **Event Bus / Queue**: canal para mensajes entre servicios (ejemplo: `POReceived` → actualizar inventario, `OrderConfirmed` → crear envío).  
- **Object Storage**: almacena archivos grandes (catálogos masivos, fotos de entregas, videos de evidencia).  
- **Observabilidad**: monitoreo centralizado (logs, métricas, trazas) para cumplir SLA de disponibilidad 99.95%.

#### Modelo de Despliegue

