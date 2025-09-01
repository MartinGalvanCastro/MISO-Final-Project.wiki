## Vista Funcional

<img width="2000" height="775" alt="image" src="https://github.com/user-attachments/assets/3cead49b-5c6c-4443-88be-1350a3ee5db1" />

En la vista funcional lo primero que destaca es el uso de microservicios; cada dominio como catálogo, inventario, órdenes, compras y envíos está separado en un servicio independiente. Esto permite aislar fallas, escalar solo donde se necesita y hacer cambios sin afectar el resto, lo que favorece disponibilidad, escalabilidad y modificabilidad. El BFF funciona como fachada y orquestador; recibe las solicitudes del cliente y coordina los servicios internos, reduciendo la complejidad del frontend, la cantidad de llamadas y la latencia percibida, con lo que se mejora la usabilidad y el desempeño.

En las interacciones distinguimos llamadas síncronas y asíncronas. En las síncronas, como entre BFF y catálogo o entre órdenes e inventario, aplicamos circuit breaker, timeouts y retries; estas tácticas evitan cascadas de fallos, controlan los tiempos de espera y permiten recuperarse de errores transitorios, reforzando la disponibilidad y confiabilidad. En las asíncronas, como órdenes con compras o envíos, usamos comandos y eventos para desacoplar procesos largos; con esto los servicios procesan a su propio ritmo, lo que absorbe picos de carga y mantiene la disponibilidad sin afectar la experiencia del usuario.

## Vista de Despliegue
<img width="2000" height="911" alt="image" src="https://github.com/user-attachments/assets/f764471a-be34-457e-ad10-a642ef575f40" />

En la vista de despliegue el tráfico entra por Route 53 hacia el BFF en Fargate que actúa como API Gateway al sistema. Cada microservicio (Catálogo, Inventario, Órdenes) se despliega en Fargate detrás de su propio ALB aplicando Load Balancers con Health Checks, lo que favorece disponibilidad y escalabilidad. Los procesos largos o diferidos se gestionan mediante SQS con consumidores en AWS Lambda, implementando el patrón CQRS, que desacopla servicios y permite absorber picos de carga. Cada servicio mantiene su propia tabla en DynamoDB siguiendo el patrón Database per Service, reforzando modificabilidad y aislamiento. El uso de S3 responde al patrón de Offloading de contenido estático, descargando al backend de cargas innecesarias.

Las llamadas síncronas aplican Timeouts y Retries, tácticas que refuerzan confiabilidad y disponibilidad. Además, se deja abierta la posibilidad de introducir el patrón CQRS en dominios como Órdenes o Inventario, separando consultas rápidas de operaciones de escritura críticas, lo que mejoraría desempeño y escalabilidad de lectura. También, al usar serverless con Lambda para procesos que no requieren ejecución continua, se aplica el patrón de Event-driven Processing, que permite un modelo de pago por demanda y reduce costos cuando la carga es baja. Todo esto se alinea con los ASR de disponibilidad, desempeño, escalabilidad, modificabilidad y eficiencia económica.

## Vista de Información


