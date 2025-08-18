## Visión de Arquitectura
### Problema a resolver
Las pérdidas por vencimiento de productos, los pedidos rechazados y los cuellos de botella en la operación (inventario, preparación y distribución) afectan ingresos, servicio y reputación. Se requiere una plataforma que orqueste compras, inventario, pedidos y logística para reducir mermas, mejorar tiempos y soportar picos de demanda (campañas y emergencias).

### Objetivos:
El proyecto MediSupply tiene como finalidad desarrollar una plataforma integral para la gestión eficiente de pedidos, inventarios y distribución de insumos médicos, garantizando altos niveles de disponibilidad, seguridad y rendimiento.

#### Objetivos estratégicos

* **Operaciones y logística:** Optimizar los procesos de gestión de inventarios, rutas de distribución y coordinación logística para asegurar la entrega oportuna de insumos médicos en todas las regiones de cobertura.
* **Clientes institucionales:** Facilitar la relación y colaboración con hospitales, clínicas, centros médicos y entidades de salud pública, asegurando que la plataforma responda a sus necesidades operativas y de abastecimiento.
* **Tecnología:** Proveer una infraestructura tecnológica escalable, segura y de alta disponibilidad que soporte las operaciones críticas, manteniendo la capacidad de respuesta en contextos de alta demanda como campañas sanitarias o emergencias.

#### Objetivos específicos

* Incrementar los ingresos anuales en un 10 % año a año durante los próximos 4 años, alcanzando 42,4 millones en el año 4.
* Reducir en un 60 % las pérdidas por vencimiento de productos y en un 30 % los pedidos rechazados en menos de dos años.
* Mejorar la eficiencia operativa mediante la optimización de inventarios y rutas de distribución.
* Garantizar la disponibilidad y el rendimiento de la plataforma para soportar picos de demanda en campañas sanitarias y emergencias.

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
| Kubernetes                         | Orquestador de contenedores para despliegue y escalabilidad. |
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

### Estimado para construir la aplicación:
Basandose en el EDT desarrollado, el equipo definio que el esfuerzo estimado para desarrollar la plataforma de MeddiSupply es de 96 horas / desarrollador contando con un equipo de 4 desarolladores durante 8 semanas.

#### Modelo de Contexto

<img width="1134" height="976" alt="image" src="https://github.com/user-attachments/assets/44df2348-755f-4d30-9594-7ade4ee0b7ef" />

#### Modelo de Dominio

![Modelo dominio](https://github.com/user-attachments/assets/c5d396d1-b941-495f-b973-6ce26cf0494a)

**Product**

**Qué es**: definición única del SKU.  
**Campos clave**: `productId`, `name`, `category`, `isControlled`, `unitPrice`, `storageTempRange`, `requiresColdChain`, `policiesJson`.  
**Responsabilidad**: centralizar atributos comerciales y restricciones básicas (temperatura, control sanitario) y compactar reglas tributarias/regulatorias por país en `policiesJson`.  
**Reglas**:
- Si `isControlled = true`, aplicar validaciones adicionales en compras/ventas.  
- Si `requiresColdChain = true`, solo permitir almacenes que soporten cadena de frío.  
**Relaciones**: referenciado por `PurchaseOrderItem`, `StockItem`, `OrderItem`.

**Supplier**

**Qué es**: proveedor que oferta productos.  
**Campos**: `supplierId`, `name`.  
**Responsabilidad**: origen de órdenes de compra.  
**Relaciones**: `PurchaseOrder` apunta a un `Supplier`.

**PurchaseOrder / PurchaseOrderItem**

**Qué es**: solicitud de abastecimiento al proveedor.  
**Campos**:
- `PurchaseOrder`: `poId`, `status`, `createdAt`, `supplierId`.  
- `PurchaseOrderItem`: `productId`, `quantity`, `unitCost`, `expectedDate`.  
**Responsabilidad**: registrar cantidades/costos y habilitar recepción de stock.  
**Reglas**:
- `status`: `Draft → Approved → Received/Closed`.  
- Validar cadena de frío al aprobar.  
**Relaciones**: `PurchaseOrder` 1—* `PurchaseOrderItem`.

**Warehouse**

**Qué es**: bodega o centro de distribución.  
**Campos**: `whId`, `country`, `supportsColdChain`.  
**Responsabilidad**: contexto físico para existencias y despachos.  
**Relaciones**: 1—* con `StockItem`; 1—* con `Shipment`.

**StockItem**

**Qué es**: existencia por producto y lote dentro de una bodega.  
**Campos**: `stockId`, `productId`, `warehouseId`, `batch`, `expirationDate`, `qty`, `reservedQty`.  
**Responsabilidad**: disponibilidad operativa para reserva/fulfillment; trazabilidad por lote y vencimiento.  
**Reglas**:
- `reservedQty ≤ qty`.  
- No reservar si `expirationDate` vencida.  
**Relaciones**: pertenece a un `Warehouse` y referencia un `Product`.

**Institution**

**Qué es**: cliente institucional (hospital, clínica, laboratorio).  
**Campos**: `institutionId`, `name`, `type`, `geoLocation`, `taxId`, `accountManagerId`.  
**Responsabilidad**: origen de pedidos y base para reportes comerciales.  
**Reglas**: `taxId` validado antes de permitir pedidos.

**Order / OrderItem**

**Qué es**: pedido del cliente.  
**Campos**:
- `Order`: `orderId`, `institutionId`, `status`, `createdAt`, `promisedETA`.  
- `OrderItem`: `productId`, `quantity`, `unitPrice`.  
**Responsabilidad**: registrar intención de compra y reservar stock antes de confirmar.  
**Reglas**:
- Confirmar solo si reserva de stock exitosa.  
- `promisedETA` se calcula al confirmar.  
**Relaciones**: `Institution` 1—* `Order`; `Order` 1—* `OrderItem`; `Order` 1—* `Shipment`.

**Shipment**

**Qué es**: cumplimiento del pedido.  
**Campos**: `shipmentId`, `orderId`, `warehouseId`, `status`, `eta`.  
**Responsabilidad**: estado logístico y ETA sin modelar rutas ni vehículos.  
**Reglas**: transición de estados simple (`Ready → InTransit → Delivered/Returned`).  
**Relaciones**: `Shipment` pertenece a un `Order` y se origina en un `Warehouse`.

#### Modelo de Componentes

![Modelo componentes](https://github.com/user-attachments/assets/1f3919f5-284f-4d52-8597-c57de1008615)

**Capa de Cliente**

- **Web App (Backoffice)**: usada por administrativos y supervisores. Gestionan productos, proveedores, pedidos y reportes.
- **Mobile App – Fuerza de Ventas**: usada por gerentes de cuenta en campo. Permite consultar clientes, registrar visitas y crear pedidos en tiempo real.
- **Mobile App – Clientes**: usada directamente por hospitales, clínicas o laboratorios para crear pedidos, consultar estados y recibir notificaciones de entregas.

**Capa de Perímetro**

- **API Gateway**: único punto de entrada. Hace enrutamiento de peticiones, balanceo de carga y protege de ataques (rate limiting, WAF).  
- **Auth Service**: gestiona la autenticación (MFA, JWT). Garantiza que solo usuarios válidos entren.  


**Capa de Orquestación (BFF – Backend for Frontend)**

- **BFF Web** y **BFF Mobile**: adaptan las respuestas de los microservicios al formato que necesita cada frontend (ejemplo: juntar varias consultas en una sola llamada para reducir latencia).  

**Capa de Servicios de Dominio**

- **CatalogoService**: gestiona productos y sus políticas básicas (condiciones de almacenamiento, control sanitario, impuestos por país).  
- **PurchasingService**: maneja proveedores y órdenes de compra. Se conecta con bancos si hace falta procesar pagos.  
- **InventoryService**: controla stock por bodega y lote (`StockItem`). Atiende reservas para pedidos.  
- **OrderService**: gestiona los pedidos de los clientes institucionales. Solo confirma si hay inventario reservado.  
- **ShipmentService**: se encarga de los envíos. Relaciona un pedido con la bodega de salida y mantiene estados (`Ready → InTransit → Delivered`). Puede consultar mapas y telemetría (IoT).

**Infraestructura Compartida**

- **Cache (Redis)**: acelera consultas calientes (ejemplo: disponibilidad de inventario, productos frecuentes).  
- **Event Bus / Queue**: canal para mensajes entre servicios (ejemplo: `POReceived` → actualizar inventario, `OrderConfirmed` → crear envío).  
- **Object Storage**: almacena archivos grandes (catálogos masivos, fotos de entregas, videos de evidencia).  
- **Observabilidad**: monitoreo centralizado (logs, métricas, trazas) para cumplir SLA de disponibilidad 99.95%.

#### Modelo de Despliegue

Para el modelo de despliegue, primero se muestra como va a estar distribuido los clusters de Kubernetes, y que servicio se va a desplegar en cada uno. En este se puede ver que servicios se van a desplegar como por ejemplo el BFF service, que sera el servicio encargado de hacer agregacion para servir el Backend For Frontend
<img width="2160" height="1260" alt="Cluster EKS" src="https://github.com/user-attachments/assets/b2ce6f66-76ab-405b-b9eb-14bbe0dbea58" />


Finalmente, se muestra como es la arquitectura en la nube completa de la aplicacion. Podemos ver que se va a manejar un sistema multi-region, desplegando los clusters en dos regiones diferentes. Para asegurar correctamente la Autorizacion y Autenticacion se usara AWS Cognito, y otros servicios de AWS como S3 y DynamoDB para almacenaje.  
<img width="1860" height="1160" alt="Cloud Deployment" src="https://github.com/user-attachments/assets/eab9dcc8-33ec-47d5-adfd-3dd3f7083da3" />



