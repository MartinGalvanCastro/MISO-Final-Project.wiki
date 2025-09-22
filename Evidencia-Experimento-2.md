# Experimento de Disponibilidad - Falla en Microservicio en Despliegue  
**Título del Experimento**  
Validación de Recuperación Automática en Despliegue Rolling Uno-a-Uno en ECS

---

## Propósito del Experimento  
Validar que, durante un despliegue de nueva versión en AWS ECS con 2 contenedores, si una falla por error de código, el sistema la **revierte en menos de 3 minutos** y la otra tarea **no se ve afectada**, manteniendo la disponibilidad del servicio durante una alta demanda (400 usuarios).  
**Punto de sensibilidad:** la capacidad de ECS de manejar despliegues *Blue-Green*, manejo y aprovisionamiento de infraestructura

---

## Resultados Esperados  
- **MTTR:** ≤ 3 minutos desde la detección de la falla  
- **Pérdida de solicitudes:** ≤ 5% durante la transición.    
- **Rollback automático** de la tarea fallida.  
- **Evidencia en métricas:** ALB TargetHealth, errores 5xx, logs de ECS/CloudWatch.

---

## Recursos Usados  

**Software:**  
- AWS ECS (Fargate o EC2)  
- Application Load Balancer con health checks  
- CloudWatch Logs + Metrics  
- Locust
- Terraform