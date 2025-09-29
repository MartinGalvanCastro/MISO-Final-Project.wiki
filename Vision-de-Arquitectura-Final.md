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
* **Disponibilidad de la infraestructura**: Interrupciones o fallos en servicios de nube o en Kubernetes que afecten la operación continua.
#### Riesgos operativos
* **Falta de recursos especializados**: Limitaciones en la cantidad y especialización del personal de arquitectura y desarrollo asignado al proyecto.
* **Gestión de inventarios y trazabilidad**: Errores en el registro o seguimiento de productos que puedan generar pérdidas o incumplimientos regulatorios.
* **Capacitación de usuarios**: Riesgo de baja adopción si no se capacita adecuadamente a los usuarios finales e institucionales en el uso de la plataforma.


## Esfuerzo estimado para construir la solución

## Vista de Contexto

<img width="990" height="797" alt="image" src="https://github.com/user-attachments/assets/08d7337d-934e-4d96-b45e-9b483bedfc05" />

Para nuestra vista de contexto, se contemplan tres actores principales en el sistema. El administrador web, que interactúa con MeddiSupply a través de un portal web. Un Usuario Vendedor, que interactúa con el sistema a través de una aplicación móvil, y un usuario cliente (Hospital, Centro Médico, etc.)

## Modelo de Componente
### Vista Funcional - Diagrama C&C - Portal Web

### Vista Funcional - Diagrama C&C - Aplicación Vendedores

### Vista Funcional - Diagrama C&C - Aplicación Clientes

### Vista Funcional - Diagrama de Modules - Backend

## Modelo de Dominio
### Modelo Entidad Relación

## Diseño Detallado
