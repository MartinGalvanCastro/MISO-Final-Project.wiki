# Experimento de Disponibilidad - Falla en Microservicio en Despliegue  
**Título del Experimento**  
Validación de Recuperación Automática en Despliegue Rolling Uno-a-Uno en ECS

---

## Propósito del Experimento  
Validar que, durante un despliegue de nueva versión en AWS ECS con 2 contenedores, si una falla por error de código, el sistema la **revierte en menos de 3 minutos** y la otra tarea **no se ve afectada**, manteniendo la disponibilidad del servicio durante una alta demanda (400 usuarios).  
**Punto de sensibilidad:** la capacidad de ECS de manejar despliegues *rolling* con **circuit breaker** y health checks en ALB.

---

## Resultados Esperados  
- **MTTR:** ≤ 3 minutos desde la falla hasta la restauración de ambas tareas saludables.  
- **Pérdida de solicitudes:** ≤ 0.1% durante la transición.  
- **Disponibilidad proyectada:** ≥ 99.95% mensual.  
- **Rollback automático** de la tarea fallida.  
- **Evidencia en métricas:** ALB TargetHealth, errores 5xx, logs de ECS/CloudWatch.

---

## Recursos Requeridos  

**Software:**  
- AWS ECS (Fargate o EC2)  
- Application Load Balancer con health checks  
- CloudWatch Logs + Metrics  
- Locust o JMeter (carga)  
- Pytest (validación)  

**Hardware/Infraestructura:**  
- 2 tareas activas en ECS Service  
- Target Group con health check `/ready`  
- Conexión estable de internet para pruebas  

**Librerías:**  
- FastAPI + Uvicorn  
- SQLAlchemy (DB)  
- Pydantic  
- Requests/Locust para pruebas  

---

## Elementos de Arquitectura Involucrados  
**ASR Asociado:** A-01.1 (Disponibilidad – Falla por cambio de código en horario crítico)  

**Elementos Involucrados:**  
- **Vista de Despliegue:** ECS Service con 2 tareas, ALB, Target Group  
- **Vista de Componentes:** Microservicio MediSupply (OrderService/InventoryService)  
- **Conectores:** ALB, CloudWatch, base de datos (Postgres)  

**Puntos de Sensibilidad:**  
- Health checks de ALB y contenedor  
- Rolling update uno a uno  
- Circuit breaker de ECS (rollback automático)  

---

## Esfuerzo Estimado  
**Total: 24 horas (6 horas por integrante)**  
- Configuración y despliegue: 6 horas  
- Ejecución de pruebas de carga/falla: 8 horas  
- Análisis de métricas: 6 horas  
- Documentación: 4 horas  

---

## Hipótesis de Diseño  

**Punto de Sensibilidad**  
ECS, configurado con health checks y circuit breaker, puede manejar un despliegue fallido aislando la tarea defectuosa y manteniendo el servicio con la otra tarea activa.

**Nivel de Incertidumbre**  
Medio — se desconoce el tiempo real de detección de falla y rollback bajo carga real (200 usuarios).

---

## Estilos de Arquitectura Asociados al Experimento  
Microservicios en contenedores + Balanceo de carga + Rolling updates controlados.

---

## Análisis  

**Atributos que Favorece:**  
- Disponibilidad (alta tolerancia a fallas)  
- Recuperabilidad (rollback automático)  
- Operabilidad (observabilidad con métricas nativas ECS/ALB)  

**Atributos que Desfavorece:**  
- Complejidad en configuración 
- Posible degradación breve de latencia mientras se reemplaza tarea  

---

## Tácticas de Arquitectura Asociadas  

| Táctica                 | Descripción |
|--------------------------|-------------|
| Redundancia              | 2 tareas activas detrás de ALB |
| Health Checks            | Validación periódica en ALB y contenedor (`/ready`) |
| Connection Draining      | Tráfico drenado antes de parar tarea vieja |
| Circuit Breaker ECS      | Rollback automático si la tarea nueva no queda healthy |
| Retry/Timeouts en Cliente| Manejo de solicitudes fallidas durante la transición |

---

## Componentes (Microservicios) Involucrados  

| Microservicio         | Propósito y Comportamiento Esperado        | Tecnología |
|-----------------------|---------------------------------------------|------------|
| OrderService          | Procesar pedidos, mantener disponibilidad  | FastAPI + ECS |
| InventoryService      | Consultar stock en tiempo real              | FastAPI + ECS |
| API Gateway / ALB     | Balanceo de carga y health checks           | AWS ALB |
| Observabilidad        | Métricas y logs de despliegue               | CloudWatch |

---

## Conectores Involucrados  

| Conector         | Comportamiento Deseado                       | Tecnología |
|------------------|----------------------------------------------|------------|
| ALB              | Enrutamiento inteligente + health checks     | Application Load Balancer |
| ECS Service      | Rolling update uno a uno + rollback          | ECS Deployment |
| CloudWatch       | Monitoreo de métricas (RPS, errores, latencia)| AWS CloudWatch |

---

## Tecnología Asociada  

- **Lenguaje:** Python 3.12 (FastAPI + Uvicorn)  
- **Base de datos:** PostgreSQL (Aurora o RDS)  
- **Despliegue:** AWS ECS (Fargate), ALB, CloudWatch  
- **Herramientas:** Locust (pruebas de carga), Pytest (validación)  

---

## Distribución de Actividades por Integrante  

| Integrante | Tareas | Esfuerzo Estimado |
|------------|--------|--------------------|
| Andrés     | Configurar ECS Service (min/maxPercent, circuit breaker). Implementar health check `/ready`. | 6 h |
| Diego      | Desarrollar prueba de despliegue con falla (imagen rota). Ejecutar pruebas de carga. | 6 h |
| Martín     | Monitoreo en CloudWatch (RPS, errores, TargetHealth). Ajuste de parámetros de ALB. | 6 h |
| Juan       | Documentar resultados (MTTR, % errores). Preparar informe final. | 6 h |

**Actividades Colaborativas:**  
- Revisión de configuración ECS (3 h)  
- Ejecución conjunta de experimentos (5 h)  
- Análisis grupal de métricas (3 h)  

## Justificación
El ASR A-01.1 fue seleccionado porque aborda la causa más común de interrupciones en sistemas de producción: deployments defectuosos durante horarios de alta demanda. El 70% de los outages en la industria son causados por cambios de código, y en el contexto de MediSupply, una falla entre 9-11 AM (horario pico hospitalario) podría interrumpir el suministro de medicamentos críticos. La combinación de detección automática de fallas, health checks, circuit breakers y auto-healing representa un nivel de complejidad técnica significativo que el equipo no ha implementado previamente. El requisito contractual de 99.95% de disponibilidad mensual hace que este escenario sea no negociable - una interrupción de más de 3 minutos podría violar los SLAs. Las 35 horas permitirán implementar mecanismos de inyección de fallas controladas, configurar monitoring proactivo, y validar que el sistema puede recuperarse automáticamente sin intervención humana, lo cual es fundamental para operar 24/7 en el sector salud.  