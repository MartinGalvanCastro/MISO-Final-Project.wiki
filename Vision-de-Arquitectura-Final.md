## Problema del Negocio a Resolver
Las pérdidas por vencimiento de productos, los pedidos rechazados y los cuellos de botella en la operación (inventario, preparación y distribución) afectan ingresos, servicio y reputación. Se requiere una plataforma que orqueste compras, inventario, pedidos y logística para reducir mermas, mejorar tiempos y soportar picos de demanda (campañas y emergencias).

### Objetivos

#### Objetivos estratégicos

* **Operaciones y logística:** Optimizar los procesos de gestión de inventarios, rutas de distribución y coordinación logística para asegurar la entrega oportuna de insumos médicos en todas las regiones de cobertura.
* **Clientes institucionales:** Facilitar la relación y colaboración con hospitales, clínicas, centros médicos y entidades de salud pública, asegurando que la plataforma responda a sus necesidades operativas y de abastecimiento.
* **Tecnología:** Proveer una infraestructura tecnológica escalable, segura y de alta disponibilidad que soporte las operaciones críticas, manteniendo la capacidad de respuesta en contextos de alta demanda como campañas sanitarias o emergencias.

#### Objetivos específicos

- Incrementar los ingresos anuales en un 10% año a año durante los próximos 4 años, alcanzando $142,4 millones en el año 4.
- Reducir en un 60% las pérdidas por vencimiento de productos y en un 30% los pedidos rechazados en menos de dos años.
- Aumentar el número de clientes activos en un 5% anual, pasando de 800 clientes activos/mes a 972 en el año 4
- Reducir en un 30% los pedidos rechazados en menos de 2 años


## Restricciones de Negocio y Tecnología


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
* **Disponibilidad de la infraestructura**: Interrupciones o fallos en servicios de nube que afecten la operación continua.
#### Riesgos operativos
* **Falta de recursos especializados**: Limitaciones en la cantidad y especialización del personal de arquitectura y desarrollo asignado al proyecto.
* **Gestión de inventarios y trazabilidad**: Errores en el registro o seguimiento de productos que puedan generar pérdidas o incumplimientos regulatorios.
* **Capacitación de usuarios**: Riesgo de baja adopción si no se capacita adecuadamente a los usuarios finales e institucionales en el uso de la plataforma.


## Esfuerzo estimado para construir la solución

## Vista de Contexto

<img width="990" height="797" alt="image" src="https://github.com/user-attachments/assets/08d7337d-934e-4d96-b45e-9b483bedfc05" />

Para nuestra vista de contexto, se contemplan tres actores principales en el sistema. El administrador web, que interactúa con MeddiSupply a través de un portal web. Un Usuario Vendedor, que interactúa con el sistema a través de una aplicación móvil, y un usuario cliente (Hospital, Centro Médico, etc.)

## Modelo de Componente

Para la solución de los requerimientos planteados, se propone una arquitectura basada en microservicios que permite abordar de manera efectiva los desafíos técnicos y operacionales críticos de MediSupply:
- Escalabilidad independiente: Permite escalar componentes específicos según su carga particular. Por ejemplo, durante campañas sanitarias, el módulo de procesamiento de pedidos puede escalar automáticamente de 100 a 400 pedidos/minuto sin escalar todo el sistema, optimizando recursos y costos mientras garantiza la continuidad del servicio en momentos críticos.
- Despliegue independiente: Cada microservicio se actualiza sin afectar otros componentes, cumpliendo con los requisitos de mantenibilidad donde las actualizaciones deben completarse en tiempos acotados (≤20 horas/hombre para rutas, ≤30 horas/hombre para compras), eliminando ventanas de mantenimiento y permitiendo operación continua 7x24x365.
- Alta disponibilidad y resiliencia: El aislamiento de fallos garantiza disponibilidad ≥99.95%. Si un servicio falla, los servicios críticos continúan operando, fundamental para una cadena de suministro médica donde interrupciones tienen consecuencias clínicas y financieras significativas.

Adicionalmente, se implementará un patrón Backend for Frontend como API Gateway, proporcionando un único punto de entrada para las aplicaciones cliente. Este patrón simplifica la integración al ofrecer endpoints específicos optimizados para cada tipo de cliente, reduciendo la complejidad de comunicación directa con múltiples microservicios, mejorando la seguridad mediante autenticación centralizada, y permitiendo adaptar las respuestas según las necesidades particulares de cada plataforma. Para mantener la transaccionalidad en el sistema distribuido, se utilizará el patrón Saga con Orquestación, que garantiza la consistencia en operaciones de negocio que abarcan múltiples microservicios con bases de datos independientes.

### Vista Funcional - Diagrama C&C - Portal Web
<img width="1378" height="1125" alt="image" src="https://github.com/user-attachments/assets/4ca11b92-0698-4137-aad4-d50762d9e952" />

Este diagrama representa la vista de componentes del sistema para cumplir con los requerimientos del portal web. Para la comunicación entre microservicios se utiliza una aproximación híbrida que combina comunicación síncrona y asíncrona según las características de cada operación. Las operaciones síncronas (mediante REST) se reservan para transacciones que requieren respuesta inmediata y tienen tiempos de ejecución predecibles y cortos. Por otro lado, la comunicación asíncrona (mediante eventos) se implementa para tareas de larga duración o que no requieren respuesta inmediata, como la generación de reportes consolidados, u optimización de rutas complejas. En estos casos, el BFF suscribe a los tópicos relevantes del message broker y actualiza la interfaz gráfica del usuario en tiempo real mediante WebSockets o Server-Sent Events (SSE), proporcionando retroalimentación continua sin bloquear la experiencia del usuario mientras se completan las operaciones en segundo plano.


### Vista Funcional - Diagrama C&C - Aplicación Vendedores
<img width="1480" height="1125" alt="image" src="https://github.com/user-attachments/assets/08144552-18d5-4e36-a6cc-348f2c830299" />

Este diagrama representa la vista de componentes del sistema para cumplir con los requerimientos de la aplicación móvil utilizada por vendedores. La comunicación entre microservicios utiliza una aproximación híbrida síncrona y asíncrona según las características de cada operación. Las operaciones síncronas (mediante REST) se usan para transacciones que requieren respuesta inmediata. La comunicación asíncrona (mediante eventos) se implementa para tareas de mayor duración como procesamiento de videos con generación de recomendaciones o sincronización de catálogos de productos.
Para garantizar el requerimiento de creación de pedidos con consulta de inventario en tiempo real (≤2 segundos), el BFF se suscribe a eventos de órdenes creadas. Cuando otro vendedor crea un pedido que reduce el stock disponible, el BFF notifica inmediatamente a todos los vendedores con sesiones activas, actualizando el inventario en sus pantallas.


### Vista Funcional - Diagrama C&C - Aplicación Clientes
<img width="2000" height="1061" alt="image" src="https://github.com/user-attachments/assets/e363512a-d1b6-459f-849e-c0b8d45b37a6" />
Este diagrama representa la vista de componentes del sistema para cumplir con los requerimientos de la aplicación móvil utilizada por clientes. Para este escenario solo nos centramos en operaciones sincronas (mediante REST) ya que son operaciones transacciones que requieren respuesta inmediata y de corta duracion.

### Vista Funcional - Diagrama de Modulos - Backend
<img width="994" height="1125" alt="image" src="https://github.com/user-attachments/assets/27b5b68f-4fff-40fd-a897-fb0c37d1d9c6" />

# Estructura de Paquetes y Patrones de Diseño

Para la estructura de paquetes del proyecto, decidimos aplicar principios del **Domain-Driven Design** y **Arquitectura Hexagonal**, lo cual nos da como resultado la aplicación de patrones detallados de diseño como:

**Puertos y Adaptadores (Arquitectura Hexagonal)**: Separa el núcleo de dominio mediante puertos (interfaces) y adaptadores (implementaciones concretas), permitiendo que la lógica de negocio permanezca independiente de la tecnología.

**Inversión de Dependencias**: Los módulos de alto nivel dependen de abstracciones en lugar de implementaciones concretas, facilitando pruebas y flexibilidad tecnológica.

**Patrón Repository**: Abstrae la persistencia de datos mediante interfaces específicas por agregado, permitiendo cambiar tecnologías de base de datos sin afectar el dominio.

**Responsabilidad Única**: Cada clase maneja una única preocupación bien delimitada, reduciendo el acoplamiento y facilitando el mantenimiento.

**Abierto/Cerrado**: Los servicios se extienden mediante nuevas implementaciones sin modificar código existente, minimizando riesgos en cambios.

**Controller/Facade**: El BFF coordina operaciones multi-servicio y proporciona una interfaz simplificada para las aplicaciones cliente.

**Creador**: Los servicios de aplicación crean entidades de dominio porque poseen el contexto y conocimiento necesario de las reglas de negocio.

**Bajo Acoplamiento/Alta Cohesión**: Organiza la estructura interna en capas con responsabilidades definidas, agrupando funcionalidades por razones de cambio similares.



## Modelo de Dominio
### Modelo Entidad Relación
<img width="1040" height="805" alt="ER Final Final" src="https://github.com/user-attachments/assets/67f048c6-123c-4565-b786-5fa17c54a507" />

Este modelo representa la estructura de datos distribuida entre los microservicios del sistema MediSupply, diseñado para gestionar la cadena de suministro de productos médicos.
Microservicios y sus Entidades
Servicio de Vendedores
Gestiona la fuerza comercial y sus actividades:

VENDEDOR: Representa a los 150 representantes comerciales con su información básica y territorio asignado
PLAN_VENTAS: Define metas trimestrales/anuales por vendedor (ventas en USD o cantidad de pedidos)
VISITA: Registra cada visita a clientes con notas, recomendaciones y evidencia fotográfica
REPORTE: Almacena reportes de desempeño generados (ventas, visitas, cumplimiento)

Servicio de Clientes
Administra los clientes institucionales:

CLIENTE: Instituciones de salud (hospitales, clínicas, laboratorios) con información tributaria y contacto. Cada cliente está asignado a un vendedor específico (20-30 clientes por vendedor)

Servicio de Órdenes
Gestiona el ciclo de vida de los pedidos:

PEDIDO: Pedido realizado por un cliente (creado por vendedor durante visita o directamente por el cliente vía móvil/web) con estados desde "pendiente" hasta "entregado"
ITEM_PEDIDO: Líneas individuales de cada pedido con producto, cantidad y precio

Servicio de Catálogo de Productos
Mantiene el catálogo de 5,500 productos activos:

PROVEEDOR: Red de más de 400 proveedores certificados
PRODUCTO: Productos categorizados (medicamentos especiales, insumos quirúrgicos, reactivos, equipos biomédicos) con precio estándar

Servicio de Inventario
Controla el stock en los 25 centros de distribución:

BODEGA: Centros de distribución ubicados en los 4 países
INVENTARIO: Stock específico por producto, bodega y lote, incluyendo cantidad total, reservada, número de lote y fecha de vencimiento

Servicio de Entregas
Planifica y ejecuta la logística:

RUTA_ENTREGA: Rutas diarias optimizadas para la flota de 90 vehículos con múltiples pedidos agrupados

**Características Importantes del Diseño**

**Referencias entre microservicios: **Las relaciones marcadas como "SOLO REFERENCIA" (ej: cliente_id en PEDIDO) indican que el ID se almacena pero los datos completos residen en otro microservicio, manteniendo la independencia de cada servicio.
**Trazabilidad completa:** Un PEDIDO mantiene referencias a CLIENTE, VENDEDOR, VISITA y RUTA, permitiendo rastrear toda la cadena desde la visita hasta la entrega, cumpliendo requisitos regulatorios.
**Gestión de stock por lote:** INVENTARIO incluye número de lote y fecha de vencimiento, esencial para productos médicos sensibles y para reducir las pérdidas por vencimiento (objetivo: reducción del 60%).

## Vista de Despliegue
<img width="1370" height="1125" alt="image" src="https://github.com/user-attachments/assets/ecb7eba7-6456-4515-a4b8-9c2fab628133" />

Para el despliegue del sistema, se van a usar los servicios de **ECS Fargate**, creando un cluster que contenga como tasks los diferentes microservicios a desplegar. Para asegurar la comunicación entre los microservicios y que esta no sea a través del ALB, vamos a usar el servicio de **ECS Service Connect**, que actúa como un service mesh sobre el sistema (este no incluye un costo adicional sobre el consumo de ECS). 
Para la parte de monitoreo, alertas y logs vamos a usar **CloudWatch**, manteniendo el consumo sobre lo especificado en el free tier. Para la parte de autenticación y autorización sobre el sistema, vamos a usar **AWS Cognito**. 
Como capa de persistencia vamos a usar múltiples bases de datos **RDS PostgreSQL** dentro del free tier para aplicar el patrón de Database per Service. Como cola de mensajería se usará **SQS** y usaremos **S3** para almacenamiento de archivos estáticos.


## Patrones detallados 

| **Patrón** | **Aplicación en la Arquitectura** | **Relación con ASR** |
|------------|-----------------------------------|----------------------|
| **Puertos y Adaptadores (Arquitectura Hexagonal)** | Para todos nuestros microsrevicios, aplicaremos separación del núcleo de dominio mediante puertos (interfaces que definen contratos) y adaptadores (implementaciones concretas para bases de datos, APIs, colas). Permite que la lógica de negocio permanezca estable mientras las tecnologías evolucionan independientemente. | A-06: Facilita rollback rápido al permitir intercambio de adaptadores sin afectar dominio |
| **Inversión de Dependencias** | Los módulos de alto nivel dependen de abstracciones definidas como interfaces, implementadas por adaptadores específicos. Facilita pruebas unitarias y flexibilidad tecnológica. | A-04, A-10: Mejora testabilidad para pipeline CI/CD y pruebas de regresión automática |
| **Patrón Repository** | Abstrae la persistencia mediante interfaces específicas por agregado, permitiendo intercambiar tecnologías de base de datos sin impactar el dominio. | A-02: Optimiza consultas de inventario mediante implementaciones especializadas para P95 ≤2s |
| **Responsabilidad Única** | Cada clase dentro del microservicio maneja una preocupación específica y bien delimitada, evitando responsabilidades múltiples que generen acoplamiento. | A-04, A-10: Simplifica testing y debugging en pipeline CI/CD |
| **Abierto/Cerrado** | Los servicios se extienden mediante nuevas implementaciones de interfaces existentes sin modificar código establecido. | A-06: Permite agregar funcionalidades sin riesgo de rollback por cambios en código estable |
| **Patrón Strategy** | Algoritmos intercambiables para optimización de rutas y recomendaciones de productos, seleccionables dinámicamente según contexto. | A-03: Optimiza throughput mediante algoritmos adaptativos para picos de 400 pedidos/min |
| **Patrón Command** | Operaciones CQRS costosas encapsuladas para procesamiento asíncrono, proporcionando respuestas inmediatas a usuarios. | A-02: Mantiene P95 ≤2s delegando operaciones pesadas a procesamiento background |
| **Patrón Observer** | Comunicación asíncrona entre microservicios via eventos de dominio manteniendo desacoplamiento temporal. | A-03: Permite procesamiento distribuido para alcanzar throughput de 400 pedidos/min |
| **Controller/Facade** | BFF coordina operaciones complejas multi-servicio y proporciona interfaz unificada que simplifica la complejidad para aplicaciones cliente. | A-02: Optimiza latencia mediante orquestación inteligente y cache de respuestas |
| **Experto en Información** | Cada microservicio es autoridad en su dominio específico. | A-01: Reduce puntos de falla al distribuir responsabilidades, mejorando disponibilidad 99.95% |
| **Creador** | Servicios de aplicación crean entidades de dominio porque poseen el contexto y conocimiento de reglas de negocio necesarias. | A-07: Centraliza validación server-side en el punto de creación de entidades |
| **Bajo Acoplamiento/Alta Cohesión** | Estructura interna de microservicios organizada en capas con responsabilidades definidas. Funcionalidades agrupadas por razones de cambio similares. | A-04, A-06: Facilita testing aislado y rollback independiente por capa |

## Refinamiento por los resultados de los expermientos
### Experimento 1: Experimento de Escalabilidad - Pico de Demanda Sanitaria

- Objetivo: Validar que el **Ordenes Service** puede escalar horizontalmente de 100 pedidos/min a 400 pedidos/min en menos de 2 minutos durante una emergencia sanitaria, ejecutando el experimento de forma aislada. El experimento validará que cada pedido exitoso incluye: verificación de stock con Inventario Service, aplicación de reglas de negocio, y publicación del evento "Orden Creada" en SQS.

- Resultados: https://github.com/MartinGalvanCastro/MISO-Final-Project/wiki/Evidencia-Experimento-1

- Como cambio nuestra arquitectura inicial?
Este experimento nos ayudó a refinar nuestra arquitectura en la parte de la comunicación entre los diferentes microservicios y la capa de persistencia (Base de Datos). El equipo, gracias a esto, definió usar un patrón de **Database Per Service** y aplicar estrategias de desnormalización y consistencia eventual de los datos. Esto se debe a que encontramos que al tener una base de datos singular podemos presentar problemas de vecinos ruidosos, lo cual afecta el desempeño de la aplicación, aumentando la latencia y la tasa de errores. 
Además, esto llevó al equipo al debate sobre si usar una base de datos relacional o no relacional en los diferentes microservicios. Como decisión se tomó usar una base de datos relacional como **PostgreSQL**, ya que identificamos que tenemos operaciones que frecuentemente requieren un alto componente relacional, algo que con bases de datos como DynamoDB representa un problema, ya que requiere agregar índices secundarios en algunos casos o revisar dentro de un arreglo de elementos en el documento del objeto.

### Experimento 2: Experimento de Disponibilidad - Falla en Microservicio en Despliegue  

- Objetivo: Validar que, durante un despliegue de nueva versión en AWS ECS con 2 contenedores, si una falla por error de código, el sistema la **revierte en menos de 3 minutos** y la otra tarea **no se ve afectada**, manteniendo la disponibilidad del servicio durante una alta demanda (400 usuarios).  


- Resultados: https://github.com/MartinGalvanCastro/MISO-Final-Project/wiki/Evidencia-Experimento-2

- Como cambio nuestra arquitectura inicial?
Este experimento nos ayudó a refinar nuestra arquitectura en la parte de observabilidad, detección y manejo de errores en nuestra aplicación. En la propuesta inicial no incluíamos componentes o sistemas dedicados a la observabilidad del sistema, por lo que no teníamos información de métricas clave como los percentiles de latencia, porcentaje de tasa de errores, número de instancias, etc. Con este experimento decidimos agregar el servicio de **CloudWatch** para implementar monitores sobre diferentes métricas de la aplicación y obtener estos insights. Además de esto, replanteamos completamente nuestro pipeline de CI/CD, de manera que los monitores fueran capaces de abortar despliegues y ejecutar rollbacks automáticos cuando fuera necesario.
<img width="1047" height="260" alt="image" src="https://github.com/user-attachments/assets/2c6219a5-807d-4f2b-9784-7d614744d51c" />




