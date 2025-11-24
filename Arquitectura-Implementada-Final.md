# Reporte Final de Arquitectura - MediSupply

## Problema del Negocio a Resolver

Las pérdidas por vencimiento de productos, los pedidos rechazados y los cuellos de botella en la operación (inventario, preparación y distribución) afectaban ingresos, servicio y reputación. Se requirió una plataforma que orquestara compras, inventario, pedidos y logística para reducir mermas, mejorar tiempos y soportar picos de demanda (campañas y emergencias).

### Objetivos

#### Objetivos estratégicos

* **Operaciones y logística:** Optimizar los procesos de gestión de inventarios, rutas de distribución y coordinación logística para asegurar la entrega oportuna de insumos médicos en todas las regiones de cobertura.
* **Clientes institucionales:** Facilitar la relación y colaboración con hospitales, clínicas, centros médicos y entidades de salud pública, asegurando que la plataforma respondiera a sus necesidades operativas y de abastecimiento.
* **Tecnología:** Proveer una infraestructura tecnológica escalable, segura y de alta disponibilidad que soportara las operaciones críticas, manteniendo la capacidad de respuesta en contextos de alta demanda como campañas sanitarias o emergencias.

#### Objetivos específicos

- Incrementar los ingresos anuales en un 10% año a año durante los próximos 4 años, alcanzando $142,4 millones en el año 4.
- Reducir en un 60% las pérdidas por vencimiento de productos y en un 30% los pedidos rechazados en menos de dos años.
- Aumentar el número de clientes activos en un 5% anual, pasando de 800 clientes activos/mes a 972 en el año 4.
- Reducir en un 30% los pedidos rechazados en menos de 2 años.

## Restricciones de Negocio y Tecnología

### Restricciones

#### Restricciones de Negocio

- El equipo de trabajo no pudo ser de más de 4 personas para arquitectura (8 semanas) y 4 personas para desarrollo (8 semanas).
- La fecha de entrega del prototipo al finalizar las 16 semanas no fue modificable, ya que estuvo ligada al recaudo de inversión de riesgo.
- El presupuesto asignado para el desarrollo y despliegue inicial no pudo exceder el monto aprobado por la gerencia.

#### Restricciones de Tecnología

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

* **Variaciones en la demanda**: Fluctuaciones imprevistas en los pedidos, especialmente en contextos de emergencia sanitaria, que podían impactar los niveles de servicio.
* **Restricciones presupuestales**: Posible insuficiencia de fondos para cubrir necesidades adicionales no previstas en la fase inicial.
* **Dependencia de la fecha de entrega**: El plazo de 16 semanas para el prototipo fue inamovible, lo que limitó el margen de maniobra ante retrasos.

#### Riesgos técnicos

* **Integración entre componentes**: Fallas o incompatibilidades en la comunicación entre microservicios, APIs y aplicaciones cliente.
* **Escalabilidad bajo alta demanda**: Riesgo de degradación de rendimiento en campañas sanitarias masivas o emergencias.
* **Disponibilidad de la infraestructura**: Interrupciones o fallos en servicios de nube que afectaran la operación continua.

#### Riesgos operativos

* **Falta de recursos especializados**: Limitaciones en la cantidad y especialización del personal de arquitectura y desarrollo asignado al proyecto.
* **Gestión de inventarios y trazabilidad**: Errores en el registro o seguimiento de productos que pudieran generar pérdidas o incumplimientos regulatorios.
* **Capacitación de usuarios**: Riesgo de baja adopción si no se capacitaba adecuadamente a los usuarios finales e institucionales en el uso de la plataforma.

## Vista de Contexto

![Vista de Contexto](https://github.com/user-attachments/assets/08d7337d-934e-4d96-b45e-9b483bedfc05)

Para nuestra vista de contexto, se contemplaron tres actores principales en el sistema: el administrador web, que interactuó con MediSupply a través de un portal web; un Usuario Vendedor, que interactuó con el sistema a través de una aplicación móvil; y un usuario cliente (Hospital, Centro Médico, etc.).

## Modelo de Componente

Para la solución de los requerimientos planteados, se propuso una arquitectura basada en microservicios que permitió abordar de manera efectiva los desafíos técnicos y operacionales críticos de MediSupply:

- **Escalabilidad independiente:** Permitió escalar componentes específicos según su carga particular. Por ejemplo, durante campañas sanitarias, el módulo de procesamiento de pedidos pudo escalar automáticamente de 100 a 400 pedidos/minuto sin escalar todo el sistema, optimizando recursos y costos mientras garantizó la continuidad del servicio en momentos críticos.

- **Despliegue independiente:** Cada microservicio se actualizó sin afectar otros componentes, cumpliendo con los requisitos de mantenibilidad donde las actualizaciones debieron completarse en tiempos acotados (≤20 horas/hombre para rutas, ≤30 horas/hombre para compras), eliminando ventanas de mantenimiento y permitiendo operación continua 7x24x365.

- **Alta disponibilidad y resiliencia:** El aislamiento de fallos garantizó disponibilidad ≥99.95%. Si un servicio falló, los servicios críticos continuaron operando, fundamental para una cadena de suministro médica donde interrupciones tuvieron consecuencias clínicas y financieras significativas.

Adicionalmente, se implementó un patrón Backend for Frontend como API Gateway, proporcionando un único punto de entrada para las aplicaciones cliente. Este patrón simplificó la integración al ofrecer endpoints específicos optimizados para cada tipo de cliente, reduciendo la complejidad de comunicación directa con múltiples microservicios, mejorando la seguridad mediante autenticación centralizada, y permitiendo adaptar las respuestas según las necesidades particulares de cada plataforma. Para mantener la transaccionalidad en el sistema distribuido, se utilizó el patrón Saga con Orquestación, que garantizó la consistencia en operaciones de negocio que abarcaron múltiples microservicios con bases de datos independientes.

### Vista Funcional - Diagrama C&C - Portal Web

![Diagrama Portal Web](https://github.com/user-attachments/assets/4ca11b92-0698-4137-aad4-d50762d9e952)

Este diagrama representó la vista de componentes del sistema para cumplir con los requerimientos del portal web. Para la comunicación entre microservicios se utilizó una aproximación híbrida que combinó comunicación síncrona y asíncrona según las características de cada operación. Las operaciones síncronas (mediante REST) se reservaron para transacciones que requirieron respuesta inmediata y tuvieron tiempos de ejecución predecibles y cortos. Por otro lado, la comunicación asíncrona (mediante eventos) se implementó para tareas de larga duración o que no requirieron respuesta inmediata, como la generación de reportes consolidados u optimización de rutas complejas. En estos casos, el BFF se suscribió a los tópicos relevantes del message broker y actualizó la interfaz gráfica del usuario en tiempo real mediante WebSockets o Server-Sent Events (SSE), proporcionando retroalimentación continua sin bloquear la experiencia del usuario mientras se completaron las operaciones en segundo plano.

### Vista Funcional - Diagrama C&C - Aplicación Vendedores

![Diagrama Aplicación Vendedores](https://github.com/user-attachments/assets/08144552-18d5-4e36-a6cc-348f2c830299)

Este diagrama representó la vista de componentes del sistema para cumplir con los requerimientos de la aplicación móvil utilizada por vendedores. La comunicación entre microservicios utilizó una aproximación híbrida síncrona y asíncrona según las características de cada operación. Las operaciones síncronas (mediante REST) se usaron para transacciones que requirieron respuesta inmediata. La comunicación asíncrona (mediante eventos) se implementó para tareas de mayor duración como procesamiento de videos con generación de recomendaciones o sincronización de catálogos de productos.

Para garantizar el requerimiento de creación de pedidos con consulta de inventario en tiempo real (≤2 segundos), el BFF se suscribió a eventos de órdenes creadas. Cuando otro vendedor creó un pedido que redujo el stock disponible, el BFF notificó inmediatamente a todos los vendedores con sesiones activas, actualizando el inventario en sus pantallas.

### Vista Funcional - Diagrama C&C - Aplicación Clientes

![Diagrama Aplicación Clientes](https://github.com/user-attachments/assets/e363512a-d1b6-459f-849e-c0b8d45b37a6)

Este diagrama representó la vista de componentes del sistema para cumplir con los requerimientos de la aplicación móvil utilizada por clientes. Para este escenario solo nos centramos en operaciones síncronas (mediante REST) ya que fueron operaciones transaccionales que requirieron respuesta inmediata y de corta duración.

### Vista Funcional - Diagrama de Módulos - Backend

![Diagrama de Módulos Backend](https://github.com/user-attachments/assets/27b5b68f-4fff-40fd-a897-fb0c37d1d9c6)

## Estructura de Paquetes y Patrones de Diseño

Para la estructura de paquetes del proyecto, se decidió aplicar principios del **Domain-Driven Design** y **Arquitectura Hexagonal**, lo cual dio como resultado la aplicación de patrones detallados de diseño como:

**Puertos y Adaptadores (Arquitectura Hexagonal)**: Se separó el núcleo de dominio mediante puertos (interfaces) y adaptadores (implementaciones concretas), permitiendo que la lógica de negocio permaneciera independiente de la tecnología.

**Inversión de Dependencias**: Los módulos de alto nivel dependieron de abstracciones en lugar de implementaciones concretas, facilitando pruebas y flexibilidad tecnológica.

**Patrón Repository**: Se abstrajo la persistencia de datos mediante interfaces específicas por agregado, permitiendo cambiar tecnologías de base de datos sin afectar el dominio.

**Responsabilidad Única**: Cada clase manejó una única preocupación bien delimitada, reduciendo el acoplamiento y facilitando el mantenimiento.

**Abierto/Cerrado**: Los servicios se extendieron mediante nuevas implementaciones sin modificar código existente, minimizando riesgos en cambios.

**Controller/Facade**: El BFF coordinó operaciones multi-servicio y proporcionó una interfaz simplificada para las aplicaciones cliente.

**Creador**: Los servicios de aplicación crearon entidades de dominio porque poseyeron el contexto y conocimiento necesario de las reglas de negocio.

**Bajo Acoplamiento/Alta Cohesión**: Se organizó la estructura interna en capas con responsabilidades definidas, agrupando funcionalidades por razones de cambio similares.

## Modelo de Dominio

### Modelo Entidad Relación

![Modelo ER](https://github.com/user-attachments/assets/67f048c6-123c-4565-b786-5fa17c54a507)

Este modelo representó la estructura de datos distribuida entre los microservicios del sistema MediSupply, diseñado para gestionar la cadena de suministro de productos médicos.

### Microservicios y sus Entidades

#### Servicio de Vendedores
Gestionó la fuerza comercial y sus actividades:

- **VENDEDOR**: Representó a los 150 representantes comerciales con su información básica y territorio asignado
- **PLAN_VENTAS**: Definió metas trimestrales/anuales por vendedor (ventas en USD o cantidad de pedidos)
- **VISITA**: Registró cada visita a clientes con notas, recomendaciones y evidencia fotográfica
- **REPORTE**: Almacenó reportes de desempeño generados (ventas, visitas, cumplimiento)

#### Servicio de Clientes
Administró los clientes institucionales:

- **CLIENTE**: Instituciones de salud (hospitales, clínicas, laboratorios) con información tributaria y contacto. Cada cliente estuvo asignado a un vendedor específico (20-30 clientes por vendedor)

#### Servicio de Órdenes
Gestionó el ciclo de vida de los pedidos:

- **PEDIDO**: Pedido realizado por un cliente (creado por vendedor durante visita o directamente por el cliente vía móvil/web) con estados desde "pendiente" hasta "entregado"
- **ITEM_PEDIDO**: Líneas individuales de cada pedido con producto, cantidad y precio

#### Servicio de Catálogo de Productos
Mantuvo el catálogo de 5,500 productos activos:

- **PROVEEDOR**: Red de más de 400 proveedores certificados
- **PRODUCTO**: Productos categorizados (medicamentos especiales, insumos quirúrgicos, reactivos, equipos biomédicos) con precio estándar

#### Servicio de Inventario
Controló el stock en los 25 centros de distribución:

- **BODEGA**: Centros de distribución ubicados en los 4 países
- **INVENTARIO**: Stock específico por producto, bodega y lote, incluyendo cantidad total, reservada, número de lote y fecha de vencimiento

#### Servicio de Entregas
Planificó y ejecutó la logística:

- **RUTA_ENTREGA**: Rutas diarias optimizadas para la flota de 90 vehículos con múltiples pedidos agrupados

### Características Importantes del Diseño

**Referencias entre microservicios:** Las relaciones marcadas como "SOLO REFERENCIA" (ej: cliente_id en PEDIDO) indicaron que el ID se almacenó pero los datos completos residieron en otro microservicio, manteniendo la independencia de cada servicio.

**Trazabilidad completa:** Un PEDIDO mantuvo referencias a CLIENTE, VENDEDOR, VISITA y RUTA, permitiendo rastrear toda la cadena desde la visita hasta la entrega, cumpliendo requisitos regulatorios.

**Gestión de stock por lote:** INVENTARIO incluyó número de lote y fecha de vencimiento, esencial para productos médicos sensibles y para reducir las pérdidas por vencimiento (objetivo: reducción del 60%).

## Vista de Despliegue

![Vista de Despliegue](https://github.com/user-attachments/assets/7cb92e44-4b1b-4a4a-b28d-d7f28fad1d73)

Para el despliegue del sistema, se usaron los servicios de **ECS Fargate**, creando un cluster que contuvo como tasks los diferentes microservicios a desplegar. Para asegurar la comunicación entre los microservicios y que esta no fuera a través del ALB, se usó el servicio de **ECS Service Connect**, que actuó como un service mesh sobre el sistema (este no incluyó un costo adicional sobre el consumo de ECS).

Para la parte de monitoreo, alertas y logs se usó **CloudWatch**, manteniendo el consumo sobre lo especificado en el free tier. Para la parte de autenticación y autorización sobre el sistema, se usó **AWS Cognito**.

Como capa de persistencia se usaron múltiples bases de datos **RDS PostgreSQL** dentro del free tier para aplicar el patrón de Database per Service. Como cola de mensajería se usó **SQS** y se usó **S3** para almacenamiento de archivos estáticos.

De los cambios con respecto a la arquitectura propuesta, se tuvo también la inclusión del servicio de **SNS**, para los eventos que tuvieron que ser leídos por múltiples servicios, con esto se siguió un patrón de Fan Out, generando el evento en SNS, y este generando el evento en las colas de SQS requeridas. Adicional, se usó un proveedor que fue **Ably** para todas las llamadas en tiempo real que se debieron ofrecer desde el BFF a las app clientes. Con esto cada vez que el BFF recibió un evento, el BFF publicó mediante Ably un evento en un web socket y así el cliente FE reaccionó de acuerdo al evento que llegó.

## Patrones Detallados

| **Patrón** | **Aplicación en la Arquitectura** | **Relación con ASR** |
|------------|-----------------------------------|----------------------|
| **Puertos y Adaptadores (Arquitectura Hexagonal)** | Para todos nuestros microservicios, se aplicó separación del núcleo de dominio mediante puertos (interfaces que definieron contratos) y adaptadores (implementaciones concretas para bases de datos, APIs, colas). Permitió que la lógica de negocio permaneciera estable mientras las tecnologías evolucionaron independientemente. | A-06: Facilitó rollback rápido al permitir intercambio de adaptadores sin afectar dominio |
| **Inversión de Dependencias** | Los módulos de alto nivel dependieron de abstracciones definidas como interfaces, implementadas por adaptadores específicos. Facilitó pruebas unitarias y flexibilidad tecnológica. | A-04, A-10: Mejoró testabilidad para pipeline CI/CD y pruebas de regresión automática |
| **Patrón Repository** | Se abstrajo la persistencia mediante interfaces específicas por agregado, permitiendo intercambiar tecnologías de base de datos sin impactar el dominio. | A-02: Optimizó consultas de inventario mediante implementaciones especializadas para P95 ≤2s |
| **Responsabilidad Única** | Cada clase dentro del microservicio manejó una preocupación específica y bien delimitada, evitando responsabilidades múltiples que generaran acoplamiento. | A-04, A-10: Simplificó testing y debugging en pipeline CI/CD |
| **Abierto/Cerrado** | Los servicios se extendieron mediante nuevas implementaciones de interfaces existentes sin modificar código establecido. | A-06: Permitió agregar funcionalidades sin riesgo de rollback por cambios en código estable |
| **Patrón Strategy** | Algoritmos intercambiables para optimización de rutas y recomendaciones de productos, seleccionables dinámicamente según contexto. | A-03: Optimizó throughput mediante algoritmos adaptativos para picos de 400 pedidos/min |
| **Patrón Command** | Operaciones CQRS costosas encapsuladas para procesamiento asíncrono, proporcionando respuestas inmediatas a usuarios. | A-02: Mantuvo P95 ≤2s delegando operaciones pesadas a procesamiento background |
| **Patrón Observer** | Comunicación asíncrona entre microservicios vía eventos de dominio manteniendo desacoplamiento temporal. | A-03: Permitió procesamiento distribuido para alcanzar throughput de 400 pedidos/min |
| **Controller/Facade** | BFF coordinó operaciones complejas multi-servicio y proporcionó interfaz unificada que simplificó la complejidad para aplicaciones cliente. | A-02: Optimizó latencia mediante orquestación inteligente y cache de respuestas |
| **Experto en Información** | Cada microservicio fue autoridad en su dominio específico. | A-01: Redujo puntos de falla al distribuir responsabilidades, mejorando disponibilidad 99.95% |
| **Creador** | Servicios de aplicación crearon entidades de dominio porque poseyeron el contexto y conocimiento de reglas de negocio necesarias. | A-07: Centralizó validación server-side en el punto de creación de entidades |
| **Bajo Acoplamiento/Alta Cohesión** | Estructura interna de microservicios organizada en capas con responsabilidades definidas. Funcionalidades agrupadas por razones de cambio similares. | A-04, A-06: Facilitó testing aislado y rollback independiente por capa |
