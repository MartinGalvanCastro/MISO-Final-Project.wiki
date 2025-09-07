# Experimento de Escalabilidad - Pico de Demanda Sanitaria

## **Título del Experimento**
Validación de Escalado Horizontal del Ordenes Service durante Emergencia Sanitaria

## **Propósito del Experimento**
Validar que el **Ordenes Service** puede escalar horizontalmente de 100 pedidos/min a 400 pedidos/min en menos de 2 minutos durante una emergencia sanitaria, ejecutando el experimento de forma aislada. El experimento validará que cada pedido exitoso incluye: verificación de stock con Inventario Service, aplicación de reglas de negocio, y publicación del evento "Orden Creada" en SQS.

## **Resultados Esperados**
- Métricas de throughput: incremento sostenido de 100 a 400 pedidos/min
- Tiempo de escalado: ≤ 5 minutos desde detección de carga hasta capacidad completa
- Latencia de respuesta: mantenerse ≤ 2 segundos durante el escalado
- Tasa de errores: ≤ 5% durante el proceso de escalado
- Evidencia de activación automática de réplicas adicionales del Ordenes Service

## **Recursos Requeridos**
**Software:**
- AWS ECS Fargate para contenedores sin servidor
- AWS CloudFormation para Infrastructure as Code
- AWS CloudWatch para monitoreo
- Locust para pruebas de carga
- AWS RDS PostgreSQL (base de datos compartida)
- AWS SQS para messaging asíncrono

**Librerías:**
- FastAPI
- SQLAlchemy
- Pydantic
- Boto3 (AWS SDK)

## **Elementos de Arquitectura Involucrados**
**ASR Asociado:** A-03.1 - Escalabilidad en Pico de Demanda

**Elementos Involucrados:**
- Vista de Despliegue: ECS Fargate, Application Load Balancer, ECS Service Connect
- Vista de Componentes: Ordenes Service, Inventario Service
- Conectores: HTTP REST (Ordenes ↔ Inventario), Event Streaming (Ordenes → SQS), RDS PostgreSQL Connections

**Puntos de Sensibilidad:**
- Cold start time de contenedores ECS Fargate para Ordenes Service bajo alta carga
- Latencia de comunicación HTTP entre Ordenes Service e Inventario Service
- Throughput de publicación de eventos "Orden Creada" en SQS
- Concurrencia en connection pooling con RDS PostgreSQL

## **Esfuerzo Estimado**
**Total: 20 horas** (5 horas por integrante)
- Diseño y configuración: 6 horas
- Implementación: 8 horas  
- Pruebas y análisis: 4 horas
- Documentación: 2 horas

---

## **Hipótesis de Diseño**

### **Punto de Sensibilidad**
El escalado horizontal del **Ordenes Service** puede sostener un incremento de carga de 4x (100→400 pedidos/min) en menos de 2 minutos sin degradación significativa de performance, manteniendo la verificación de stock con Inventario Service y la publicación exitosa de eventos en SQS.

### **Nivel de Incertidumbre**
**ALTO** - Existe incertidumbre sobre:
- Tiempo real de cold start de contenedores ECS Fargate para Ordenes Service
- Latencia de comunicación HTTP síncrona entre Ordenes e Inventario bajo alta concurrencia
- Throughput de SQS para manejar 400 eventos "Orden Creada" por minuto

---

## **Estilos de Arquitectura Asociados al Experimento**

**Microservicios + Event-Driven Architecture**

### **Análisis**
**Atributos que Favorece:**
- Escalabilidad automática mediante ECS Auto-Scaling
- Disponibilidad: aislamiento de fallos entre Ordenes e Inventario Services
- Mantenibilidad: escalado independiente del Ordenes Service

**Atributos que Desfavorece:**
- Latencia: cold start de contenedores Fargate + comunicación HTTP entre servicios
- Complejidad: coordinación entre Ordenes Service e Inventario Service
- Dependencias: Ordenes Service depende de disponibilidad de Inventario Service

---

## **Tácticas de Arquitectura Asociadas**

| Táctica | Descripción | Implementación |
|---------|-------------|----------------|
| **Balanceador de Carga** | Distribución inteligente de carga entre instancias | Application Load Balancer |
| **Escalado Horizontal** | Incremento de instancias concurrentes basado en métricas | ECS Auto Scaling |
| **Procesamiento Asíncrono** | Publicación no-bloqueante de eventos | SQS + Event Publishing |
| **Malla de Servicios** | Comunicación resiliente entre servicios | ECS Service Connect |
| **Introducir Concurrencia** | Múltiples instancias procesando pedidos simultáneamente | ECS Tasks paralelos |

---

## **Componentes (Microservicios) Involucrados**

| Microservicio | Propósito y Comportamiento Esperado | Despliegue |
|---------------|-------------------------------------|------------|
| **Ordenes Service** | Procesar creación de pedidos. Validar stock con Inventario Service y publicar eventos "Orden Creada" en SQS | ECS Fargate + RDS PostgreSQL |
| **Inventario Service** | Consultar stock en tiempo real. Responder verificaciones de disponibilidad | ECS Fargate + RDS PostgreSQL |

---

## **Conectores Involucrados**

| Conector | Comportamiento Deseado | Tecnología | Patrón |
|----------|------------------------|------------|---------|
| **HTTP REST Connector** | Comunicación síncrona para verificación de stock | HTTP/1.1 con connection pooling | Request-Response |
| **Event Streaming Connector** | Publicación de eventos "Orden Creada" | AWS SQS | Fire-and-Forget |
| **Database Connector** | Acceso a datos de órdenes e inventario | RDS PostgreSQL con connection pool | Shared Database |
| **Load Balancer Connector** | Distribución de tráfico hacia Ordenes Service | Application Load Balancer | Load Balancer |

---

## **Tecnología Asociada**

### **Lenguajes de Programación**
**Python 3.12** - FastAPI para Ordenes Service e Inventario Service, aprovechando async/await para I/O intensivo

### **Plataforma de Despliegue**
**AWS ECS Fargate** - Contenedores serverless con auto-scaling, ECS Service Connect para comunicación entre servicios

### **Bases de Datos**
**AWS RDS PostgreSQL** - Base de datos

### **Message Broker**
**AWS SQS** - Queue para eventos "Orden Creada", dead letter queue para manejo de errores

### **Herramientas de Monitoreo**
**AWS CloudWatch** - Métricas de throughput, latencia y escalado automático

### **Librerías**
- **FastAPI** (framework web async para Python)
- **SQLAlchemy** (ORM para PostgreSQL)
- **Pydantic** (validación de datos de pedidos)
- **Boto3** (AWS SDK para publicación en SQS)

---

## **Distribución de Actividades por Integrante**

| Integrante | Tareas a Realizar | Esfuerzo Estimado |
|------------|------------------|-------------------|
| **Andrés** | • Configurar ECS Fargate cluster aislado para Ordenes e Inventario Services<br/>• Implementar Infrastructure as Code con CloudFormation<br/>• Configurar CloudWatch monitoring específico para el experimento | 5 horas |
| **Diego** | • Desarrollar Ordenes Service con validaciones de stock y circuit breakers<br/>• Implementar lógica de publicación de eventos "Orden Creada" en SQS<br/>• Configurar connection pooling para RDS PostgreSQL | 5 horas |
| **Martín** | • Configurar Application Load Balancer para dirigir tráfico a Ordenes Service<br/>• Implementar Inventario Service<br/>• Optimizar comunicación HTTP entre Ordenes e Inventario | 5 horas |
| **Juan** | • Crear scripts de carga progresiva específicos para Ordenes Service (100→400 pedidos/min)<br/>• Implementar validación de eventos "Orden Creada" en SQS<br/>• Analizar métricas de throughput, latencia y escalado horizontal en CloudWatch | 5 horas |

### **Actividades Colaborativas:**
- **Reunión de arquitectura** (2 horas): Validar flujo Ordenes → Inventario → SQS y estrategias de escalado
- **Integración end-to-end** (4 horas): Testing conjunto de Ordenes e Inventario Services en ECS Fargate aislado

## **Configuración de Experimento Aislado**
Para garantizar que el experimento se ejecute en aislamiento, enfocándose únicamente en Ordenes Service:

2. **ECS Cluster separado** exclusivo para Ordenes Service e Inventario Service
3. **RDS instance temporal** con datos de prueba representativos para órdenes e inventario
4. **SQS queue dedicada** para eventos "Orden Creada" del experimento
5. **Application Load Balancer** dirigiendo tráfico únicamente a Ordenes Service
6. **CloudWatch namespace separado** para métricas del experimento
7. **Load testing controlado** simulando creación de pedidos directamente a Ordenes Service

## **Criterios de Éxito del Experimento**
Una orden se considera **exitosa** cuando:
1. ✅ Ordenes Service valida correctamente el stock consultando Inventario Service
2. ✅ Se aplican las reglas de negocio y la orden es aprobada
3. ✅ El evento "Orden Creada" se publica exitosamente en SQS
4. ✅ La respuesta HTTP retorna status 201 (Created) en menos de 2 segundos

**Nota:** El experimento NO validará que Entregas Service reciba el mensaje, solo que el evento se encole correctamente en SQS. Ya que nuestra arquitectura contempla la generación del envío, el estado, etc. Parte de otro dominio

## **Justificación**
Seleccionamos el ASR A-03.1 enfocándose en Ordenes Service porque representa el cuello de botella crítico durante emergencias sanitarias. La capacidad de procesar 400 pedidos/minuto manteniendo validaciones de stock y publicación de eventos es fundamental para la continuidad del suministro médico. Este experimento aislado permite validar la efectividad del escalado horizontal sin variables externas, midiendo específicamente: latencia de comunicación HTTP con Inventario Service, throughput de SQS para eventos "Orden Creada". Las 20 horas permitirán implementar circuit breakers efectivos, optimizar connection pooling, y medir el comportamiento real del Ordenes Service bajo carga sostenida de 4x la capacidad normal.