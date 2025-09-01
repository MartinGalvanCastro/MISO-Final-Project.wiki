# Experimento de Escalabilidad - Pico de Demanda Sanitaria

## **Título del Experimento**
Validación de Auto-escalado Horizontal para Procesamiento de Pedidos en Emergencia Sanitaria

## **Propósito del Experimento**
Validar que el sistema puede escalar automáticamente de 100 pedidos/min a 400 pedidos/min en menos de 2 minutos durante una emergencia sanitaria.

## **Resultados Esperados**
- Métricas de throughput: incremento sostenido de 100 a 400 pedidos/min
- Tiempo de escalado: ≤ 2 minutos desde detección de carga hasta capacidad completa
- Latencia de respuesta: mantenerse ≤ 3 segundos durante el escalado
- Tasa de errores: ≤ 1% durante el proceso de escalado
- Evidencia de activación automática de réplicas adicionales de microservicios
- Logs detallados del comportamiento del load balancer y métricas de CPU/memoria

## **Recursos Requeridos**
**Software:**
- Plataforma serverless (AWS Lambda/Azure Functions/Google Cloud Functions)
- Framework serverless (Serverless Framework o AWS SAM)
- CloudWatch/Azure Monitor para monitoreo
- Locus para pruebas de carga
- PostgreSQL serverless (Aurora/Azure SQL/Cloud SQL)

**Librerías:**
- FastAPI con uvicorn workers
- SQLAlchemy con async support
- Redis para cache
- Pydantic para validación

## **Elementos de Arquitectura Involucrados**
**ASR Asociado:** A-03.1 - Escalabilidad en Pico de Demanda

**Elementos Involucrados:**
- Vista de Despliegue: Functions serverless, API Gateway, Auto-scaling triggers
- Vista de Componentes: Order Management Function, Inventory Function, Gateway
- Conectores: API Gateway, Event triggers, Database serverless connections

**Puntos de Sensibilidad:**
- Cold start time de functions bajo alta carga
- Concurrency limits y throttling
- Connection pooling con base de datos serverless
- Propagación de escalado entre functions dependientes

## **Esfuerzo Estimado**
**Total: 40 horas** (10 horas por integrante)
- Diseño y configuración: 12 horas
- Implementación: 16 horas  
- Pruebas y análisis: 8 horas
- Documentación: 4 horas

---

## **Hipótesis de Diseño**

### **Punto de Sensibilidad**
El auto-escalado horizontal de microservicios puede sostener un incremento de carga de 4x (100→400 pedidos/min) en menos de 2 minutos sin degradación significativa de performance.

### **Nivel de Incertidumbre**
**MEDIO** - Existe incertidumbre sobre:
- Tiempo real de cold start de contenedores FastAPI
- Impacto de connection pooling en PostgreSQL bajo alta concurrencia
- Efectividad del HPA con métricas personalizadas

---

## **Estilos de Arquitectura Asociados al Experimento**

**Serverless Microservices + Event-Driven Architecture**

### **Análisis**
**Atributos que Favorece:**
- Escalabilidad automática: scaling a cero y hasta miles de instancias
- Costo-efectividad: pay-per-execution durante picos de demanda
- Disponibilidad: fault isolation automático entre functions
- Mantenibilidad: no gestión de infraestructura

**Atributos que Desfavorece:**
- Latencia: cold start penalty (100ms-5s según provider)
- Observabilidad: debugging distribuido más complejo
- Vendor lock-in: dependencia de plataforma específica

---

## **Tácticas de Arquitectura Asociadas**

| Táctica | Descripción |
|---------|-------------|
| **Auto-scaling Serverless** | Escalado automático basado en requests por segundo y concurrencia |
| **Connection Pooling** | RDS Proxy o connection pooling para funciones serverless |
| **Async Processing** | Event-driven processing para operaciones no críticas |
| **Circuit Breaker** | Timeouts y retries configurables entre functions |
| **Caching Layer** | Redis/ElastiCache para reducir latencia de consultas |

---

## **Componentes (Microservicios) Involucrados**

| Microservicio | Propósito y Comportamiento Esperado | Tecnología |
|---------------|-------------------------------------|------------|
| **API Gateway Function** | Recibir y enrutar 400 requests/min. Rate limiting nativo | Cloud API Gateway + Functions |
| **Order Processing Function** | Procesar creación de pedidos. Auto-escalar según demand | FastAPI + Function runtime |
| **Inventory Query Function** | Consultar stock en tiempo real. Optimizar cold starts | FastAPI + Cache layer |
| **Auth Validation Function** | Validar JWT tokens. Mantener warm instances | FastAPI + JWT libs |

---

## **Conectores Involucrados**

| Conector | Comportamiento Deseado | Tecnología |
|----------|------------------------|------------|
| **Cloud API Gateway** | Enrutamiento inteligente, rate limiting, distribución automática | AWS API Gateway / Azure API Management |
| **Function Invocation** | Invocación directa entre functions, manejo de timeouts | HTTP triggers / Event triggers |
| **Database Proxy** | Connection pooling optimizado para serverless | RDS Proxy / Azure SQL Proxy |
| **Event Queue** | Procesamiento asíncrono para alta concurrencia | Cloud Functions + SQS/Service Bus |

---

## **Tecnología Asociada**

### **Lenguajes de Programación**
**Python 3.12** - Soporte nativo async/await, performance optimizado para I/O intensivo como procesamiento de pedidos

### **Plataforma de Despliegue**
**Serverless Platform (AWS Lambda/Azure Functions/Google Cloud Functions)** - Auto-escalado nativo, pay-per-execution, gestión automática de infraestructura. Eliminación de cold start mediante provisioned concurrency en funciones críticas.

### **Bases de Datos**
**PostgreSQL Serverless (Aurora Serverless/Azure SQL Serverless)** - Escalado automático de compute, pausa automática en baja demanda, connection pooling optimizado para functions.

### **Herramientas de Análisis**
**Cloud Native Monitoring (CloudWatch/Azure Monitor/Cloud Monitoring)** - Métricas integradas de functions, tracing distribuido, alertas automáticas basadas en latencia y errores.

### **Librerías**
**FastAPI + Mangum** - Adaptador ASGI para serverless, manteniendo alta performance de FastAPI en environment serverless.

### **Frameworks de Desarrollo**
**Serverless Framework o SAM** - Infrastructure as Code, deployment automatizado, gestión de environment variables y secrets.

---

## **Distribución de Actividades por Integrante**

| Integrante | Tareas a Realizar | Esfuerzo Estimado |
|------------|------------------|-------------------|
| **Andrés** | • Investigar y configurar plataforma serverless óptima<br/>• Configurar Infrastructure as Code (Serverless Framework/SAM)<br/>• Implementar monitoring y métricas cloud-native | 10 horas |
| **Diego** | • Desarrollar Order Processing Function con optimizaciones<br/>• Implementar connection pooling para BD serverless<br/>• Configurar provisioned concurrency para funciones críticas | 10 horas |
| **Martín** | • Configurar API Gateway con rate limiting<br/>• Desarrollar Inventory Function con cache estratégico<br/>• Optimizar cold start performance | 10 horas |
| **Juan** | • Crear scripts de carga específicos para serverless<br/>• Implementar scenarios de 100→400 requests/min<br/>• Analizar métricas de cold start y costs | 10 horas |

### **Actividades Colaborativas:**
- **Reunión de selección de tecnología** (2 horas): Evaluar AWS Lambda vs Azure Functions vs Google Cloud Functions
- **Integración y deployment** (4 horas): Validar funcionamiento conjunto en cloud
- **Análisis de costos y performance** (2 horas): Revisar trade-offs serverless vs contenedores

## **Justificación**
Seleccionamos el ASR A-03.1 porque representa el mayor riesgo técnico y de negocio del sistema MediSupply. La capacidad de escalar de 100 a 400 pedidos/minuto en menos de 2 minutos durante una emergencia sanitaria es crítica para la supervivencia del negocio y literalmente para salvar vidas. Este escenario combina dos elementos de alta incertidumbre: la adopción de arquitectura serverless (que el equipo no ha probado bajo cargas extremas) y la gestión de picos de demanda 4x superiores a la operación normal. Los cold starts, límites de concurrencia y costos asociados al serverless bajo esta carga son completamente desconocidos para el equipo. Además, el fracaso en este escenario tendría consecuencias catastróficas - hospitales sin suministros durante una crisis de salud pública - lo que hace imperativo validar esta capacidad antes del desarrollo completo. Los 40 horas asignadas permitirán experimentar con diferentes proveedores serverless, configurar provisioned concurrency, implementar circuit breakers y medir el comportamiento real bajo carga sostenida.
