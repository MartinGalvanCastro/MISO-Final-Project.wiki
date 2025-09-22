# Experimento de Escalabilidad - Pico de Demanda Sanitaria

## Proposito:
Validar que el Ordenes Service puede escalar horizontalmente de 100 pedidos/min a 400 pedidos/min en menos de 2 minutos durante una emergencia sanitaria, ejecutando el experimento de forma aislada. El experimento validará que cada pedido exitoso incluye: verificación de stock con Inventario Service, aplicación de reglas de negocio, y publicación del evento "Orden Creada" en SQS.


## Resultados Esperados:
- Métricas de throughput: incremento sostenido de 100 a 400 pedidos/min
- Tiempo de escalado: ≤ 5 minutos desde detección de carga hasta capacidad completa
- Latencia de respuesta: mantenerse ≤ 2 segundos durante el escalado
- Tasa de errores: ≤ 5% durante el proceso de escalado
- Evidencia de activación automática de réplicas adicionales del Ordenes Service


## Recursos Usados:
- AWS ECS Fargate para contenedores sin servidor
- Terraform para IaaC
- AWS CloudWatch
- Locust
- AWS RDS
- AWS SQS

## Elementos de Arquitectura Involucrados
ASR Asociado: A-03.1 - Escalabilidad en Pico de Demanda
Elementos Involucrados:
- Vista de Despliegue: ECS Fargate, Application Load Balancer, ECS Service Connect
- Vista de Componentes: Ordenes Service, Inventario Service
- Conectores: HTTP REST (Ordenes ↔ Inventario), Event Streaming (Ordenes → SQS), RDS PostgreSQL Connections

Puntos de Sensibilidad:
- Cold start time de contenedores ECS Fargate para Ordenes Service bajo alta carga
- Latencia de comunicación HTTP entre Ordenes Service e Inventario Service
- Throughput de publicación de eventos "Orden Creada" en SQS
- Concurrencia en connection pooling con RDS PostgreSQL

## Resultados

- Evidencia Experimento: https://youtu.be/7JxNShAVvSE

## Graficos:

### Metricas de Interes
<img width="1488" height="900" alt="number_of_users_1758507549 428" src="https://github.com/user-attachments/assets/66674435-9abb-4be5-bc37-23af7dd8e9f3" />

### Numero de instancias en el tiempo:
<img width="2368" height="846" alt="image" src="https://github.com/user-attachments/assets/fe08492e-5b2b-4477-b9d7-0b5f0d161ae3" />

### Excepciones encontradas:
<img width="1613" height="424" alt="image" src="https://github.com/user-attachments/assets/73f3a816-33c7-4fb4-a45b-f74644e564b7" />

### Resultados de las Pruebas de Carga
De las pruebas de carga ejecutadas, se pudo confirmar que la arquitectura propuesta efectivamente puede soportar un pico de solicitudes desde 100 hasta 400 solicitudes por minuto. Se obtuvo que, como máximo, el sistema soporta aproximadamente 12 RPS (720 solicitudes por minuto aproximadamente).

### Capacidad de Escalado
En cuanto a la capacidad de escalado, que era uno de los puntos críticos del experimento, este comportamiento solo pudo ser observado cuando el sistema se exigió al extremo. En estas condiciones se obtuvo una degradación notable en los tiempos de respuesta, donde el percentil 50 y el percentil 90 superaron en extremo el límite de latencia aceptado para el experimento. Sin embargo, no se observó que se sobrepasara el umbral de error esperado.
Cabe resaltar que, dada la configuración del experimento, se trató de aislar de la mejor manera posible los cuellos de botella que se pudieran presentar durante la comunicación entre servicios. Por esta razón se implementaron 5 réplicas del microservicio de inventario, lo cual pudo haber contribuido a la resiliencia del sistema. Un nuevo punto de análisis sería determinar la cantidad mínima de réplicas necesarias en el microservicio de inventario para asegurar la operación dentro de los parámetros definidos en el experimento.

### Análisis de Errores
Respecto a los errores generados, se observa que la mayoría son errores 500, que hacen referencia a indisponibilidad del sistema. Se registraron algunos errores 409 que indican fallas en la lógica de negocio, y los errores 502 también señalan una posible indisponibilidad por sobrecarga.

### Migración de Base de Datos
Durante las primeras iteraciones de experimentación, el equipo identificó que la base de datos RDS PostgreSQL presentaba también un cuello de botella para la prueba, ya que en ciertos momentos llenaba su connection pool y empezaba a rechazar peticiones. Debido a esto, el equipo decidió realizar una migración a DynamoDB bajo un esquema "Pay as You Go". De esta manera se aprovisiona la infraestructura según el uso, se evitan problemas de vecinos ruidosos y se puede mantener la capa de datos descentralizada y desnormalizada a través del sistema.