# Experimento de Disponibilidad - Falla en Microservicio en Despliegue  

## Propósito del Experimento  
Validar que, durante un despliegue de nueva versión en AWS ECS con 2 contenedores, si una falla por error de código, el sistema la **revierte en menos de 3 minutos** y la otra tarea **no se ve afectada**, manteniendo la disponibilidad del servicio durante una alta demanda (400 usuarios).  
**Punto de sensibilidad:** la capacidad de ECS de manejar despliegues *Blue-Green*, manejo y aprovisionamiento de infraestructura


## Resultados Esperados  
- **MTTR:** ≤ 3 minutos desde la detección de la falla  
- **Pérdida de solicitudes:** ≤ 5% durante la transición.    
- **Rollback automático** de la tarea fallida.  
- **Evidencia en métricas:** ALB TargetHealth, errores 5xx, logs de ECS/CloudWatch.

## Recursos Usados  

**Software:**  
- AWS ECS (Fargate o EC2)  
- Application Load Balancer con health checks  
- CloudWatch Logs + Metrics  
- Locust
- Terraform


## Resultados

- Evidencia: https://www.youtube.com/watch?v=PAAPDgbSWIs

<img width="1507" height="232" alt="image" src="https://github.com/user-attachments/assets/404df6a5-c563-4cf8-9f9c-67f54f27bfed" />

Para este experimento se simuló una falla dentro del código y se hace commit de esta. El equipo desarrolló un CI/CD pipeline sencillo con un blue green deployment. Para automatizar el rollback en caso de error, el equipo implementó un monitor de CloudWatch y una alarma en Terraform:

```terraform
resource "aws_cloudwatch_metric_alarm" "orders_service_error_rate" {
  alarm_name          = "${var.project_name}-orders-service-error-rate"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = "2"
  threshold           = "5"
  alarm_description   = "This metric monitors orders service 5xx error rate percentage"
  insufficient_data_actions = []
  treat_missing_data = "notBreaching"
  metric_query {
    id = "e1"
    expression = "m2/m1*100"
    label = "Error Rate Percentage"
    return_data = true
  }
  metric_query {
    id = "m1"
    metric {
      metric_name = "RequestCount"
      namespace   = "AWS/ApplicationELB"
      period      = 60
      stat        = "Sum"
      dimensions = {
        TargetGroup = var.orders_target_group_arn_suffix
      }
    }
  }
  metric_query {
    id = "m2"
    metric {
      metric_name = "HTTPCode_Target_5XX_Count"
      namespace   = "AWS/ApplicationELB"
      period      = 60
      stat        = "Sum"
      dimensions = {
        TargetGroup = var.orders_target_group_arn_suffix
      }
    }
  }
  tags = {
    Name        = "${var.project_name}-orders-service-error-alarm"
    Project     = var.project_name
    Environment = var.environment
    Service     = "orders-service"
  }
}
```

De los resultados del despliegue, como se puede ver en el video de evidencia, el sistema no evidenció problemas de indisponibilidad durante un pico de solicitudes. El sistema fue capaz de manejar el despliegue mientras atendía la cantidad de solicitudes. El equipo pudo bajar el nivel de incertidumbre en sus puntos de sensibilidad que era la capacidad de ECS de hacer rollback en caso de error y el manejo y aprovisionamiento de la infraestructura.

A lo largo de la implementación y experimentación, se tuvo que refinar la arquitectura del sistema, específicamente los servicios de la nube a usar. El equipo descubrió ciertas incompatibilidades entre servicios que había puesto que iba a usar, por lo que se tuvo que generar cambios mientras se hacía la implementación del experimento, lo que afectó los estimativos de tiempo iniciales.
Aunque no se pudo lograr un rollback totalmente automatizado, se pudo confirmar que se tiene un rollback funcional, capaz de dejar los diferentes microservicios en un estado operacional.

Un punto de sensibilidad que no se pudo resolver fue el tiempo de deteccion de falla, ya que aunque code deploy detectaba las instancias como no sanas, no hacia trigger del rollback, si no que seguia intentando desplegar las instancias defectuosas. Aseguramos que el sistema tuviera un funcionamiento correcto pero no el tiempo de deteccion de falla, por lo que el equipo considera este un punto para refinar sobre la arquitectura

