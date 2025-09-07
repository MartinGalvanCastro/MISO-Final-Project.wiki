# Vista Funcional
Para la vista funcional tipo C&C, el equipo desarrollo 3 diagramas para mantener la claridad del sistema y orden el los diferentes modelos. Cada diagrama representa un "Punto de vista" con respecto al cliente FE que consumirá el sistema (FE Web, FE App Cliente, FE App Vendedor). Por lo que la vista funcional del sistema sería la agregación de las tres vistas.

## Vista desde FE Web
<img width="1482" height="1125" alt="image" src="https://github.com/user-attachments/assets/7cbe2b5b-a675-45e2-ae8e-672097be465b" />

## Vista desde FE App Cliente
<img width="2000" height="1059" alt="image" src="https://github.com/user-attachments/assets/849efe32-1c37-4f31-863b-3ba15c8e1591" />

## Vista desde FE App Vendedor
<img width="1290" height="1125" alt="image" src="https://github.com/user-attachments/assets/3f7fbd93-2091-4821-8f8b-d374f06b8156" />

## Desiciones de Arquitectura
- Elegimos microservicios debido a los requisitos no funcionales específicos de MediSupply: disponibilidad 99.95% (7x24x365), distribución geográfica en 4 países, escalabilidad de 100-400 usuarios concurrentes, y latencia ≤2 segundos. Un monolito crearía un punto único de falla violando la disponibilidad requerida, mientras que SOA tradicional con protocolos pesados no cumpliría con los requisitos de latencia. Los microservicios permiten fallas independientes, despliegue regional, escalado independiente por servicio, y autonomía del equipo de 4 personas para desarrollar servicios diferentes en paralelo.
- Definimos seis servicios basados en Domain-Driven Design: **CatalogoProductos** (fuente única de verdad para datos maestros de productos), **Inventario** (realidad física de stock y ubicaciones), **Clientes** (relaciones y datos maestros de clientes institucionales), **Vendedores** (operaciones de campo y gestión de territorio), **Ordenes** (orquestación completa del ciclo de vida de pedidos), y **Entrega** (logística física de entrega). Cada servicio posee sus propios datos, representa una capacidad de negocio distinta, y puede ser evolucionado independientemente por diferentes miembros del equipo.
- Implementamos *event streaming* desde Product Catalog hacia Inventory Management mediante eventos ProductCreated para optimizar búsquedas. Inventory Service mantiene una copia local de datos de productos para consultas sub-segundo sin llamadas RPC externas. Aceptamos consistencia eventual (retraso de segundos/minutos) a cambio de rendimiento crítico en operaciones de búsqueda. Esta decisión se justifica porque los datos de productos cambian infrecuentemente (mensual, no horario) y las búsquedas de inventario son operaciones críticas para las ventas que requieren respuesta inmediata.
- Implementamos Backend for Frontend (BFF) separado para Web, Sales Mobile, y Customer Mobile para manejar diferentes necesidades de agregación de datos. Cada BFF orquesta llamadas a múltiples microservicios y compone respuestas optimizadas para su cliente específico. Esto elimina la necesidad de que aplicaciones frontend hagan múltiples llamadas API y permite optimización específica por tipo de cliente. Los BFF actúan como capa de agregación inteligente que simplifica la complejidad de microservicios para las aplicaciones frontend.
- Usamos RPC sincrónico para operaciones críticas en tiempo real (validación de inventario, creación de pedidos, consultas de clientes) donde se requiere respuesta inmediata. Aplicamos comunicación asincrónica via eventos para operaciones que no requieren respuesta inmediata (planificación de entregas después de crear pedido, calcular ruta de visitas/envios). Esta estrategia híbrida optimiza latencia donde es crítica mientras mantiene desacoplamiento donde es posible, balanceando requisitos de rendimiento con arquitectura escalable.
- Para la creación de los clientes, en caso de que se requiera hacer una verificación a la entidad con un servicio externo. Se expone un webhook que actualice el estado de verificación del cliente
- Aplicamos CQRS para operaciones computacionalmente costosas: generación de reportes de ventas, optimización de rutas de entrega, y planificación de rutas de visitas. Estas operaciones se manejan mediante comandos asincrónicos procesados en background con notificaciones webhook al completarse. Los usuarios reciben un requestId inmediato y notificación en tiempo real al finalizar, evitando interfaces bloqueadas y timeouts. Esta aproximación es superior al polling (ineficiente) y RPC sincrónico (bloquea UI por 30+ segundos) proporcionando experiencia de usuario no bloqueante y procesamiento escalable. Esto se puede ver en los microservicios que tienen adentro algún módulo de procesamiento, que está encargado de ser listener de los diferentes eventos o comandos y hacer handler de estos.

# Vista de Despliegue:

## Descripción de la vista

## Estilos de arquitectura usados

## Tácticas de arquitectura usada

## Patrones detallados 


# Vista de Información

## Descripción de la vista

## Estilos de arquitectura usados

## Tácticas de arquitectura usada

## Patrones detallados 

# Patrones Detallados de los componentes