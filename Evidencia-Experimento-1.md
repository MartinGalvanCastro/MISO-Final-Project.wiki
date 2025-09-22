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




