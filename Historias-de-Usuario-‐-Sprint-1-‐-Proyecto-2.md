## Historias de Usuario — Sprint 1

### **Frontend Web (FE)**

#### **FE-01 — Autenticación**
**Como** administrador de la plataforma web  
**quiero** iniciar sesión y acceder a la vista de administrador
**para** trabajar de forma segura.  
**Criterios de aceptación**
- Puedo iniciar/cerrar sesión.

---

#### **FE-02 — Proveedores: crear y listar**
**Como** administrador de la plataforma web  
**quiero** crear proveedores mediante modal y verlos en una tabla  
**para** mantener el catálogo de proveedores al día.  
**Criterios de aceptación**
- Tabla con columnas: Nombre, País, Estado.
- Modal “Nuevo proveedor” con validaciones mínimas.
- Tras guardar, la tabla refleja el nuevo registro.  
**Campos (modal):** Nombre, País, Estado.

---

#### **FE-03 — Productos: carga masiva**
**Como** administrador de la plataforma web  
**quiero** cargar productos desde un archivo en un modal  
**para** agregar varios productos de una sola vez.  
**Criterios de aceptación**
- Botón “Carga masiva” abre modal para subir CSV/XLSX.
- Se muestra un resumen de validación (creados/actualizados/errores).  
**Campos (modal):** Archivo, Proveedor asociado, Confirmación.

---

#### **FE-04 — Productos: crear y listar individual**
**Como** administrador de la plataforma web  
**quiero** crear un producto individual mediante modal y verlo en tabla  
**para** tener la lista de productos actualizada.  
**Criterios de aceptación**
- Tabla con columnas: SKU, Nombre, Proveedor, Precio, Unidad, Categoría, Estado.
- Modal “Nuevo producto” con validaciones.  
**Campos (modal):** SKU, Nombre, Proveedor, Precio, Unidad, Categoría, Estado.

---

#### **FE-05 — Bodegas: crear y listar**
**Como** administrador de la plataforma web  
**quiero** crear bodegas mediante modal y verlas en tabla  
**para** organizar el inventario por ubicación.  
**Criterios de aceptación**
- Tabla: Nombre, Ubicación, Tipo, Estado.
- Modal “Nueva bodega”.  
**Campos (modal):** Nombre, Ubicación, Estado.

---

#### **FE-06 — Inventario: registrar producto**
**Como** administrador de la plataforma web  
**quiero** registrar ingresos de productos con un modal y verlos reflejados en la tabla  
**para** mantener el inventario al día.  
**Criterios de aceptación**
- Tabla: SKU, Bodega, Cantidad disponible, Cantidad reservada, Lote, Expiración y Estado.
- Modal “Registrar movimiento”.  
**Campos (modal):** SKU, Bodega, Cantidad disponible, Cantidad reservada, Lote, Expiración y Estado

---

#### **FE-07 — Vendedores: crear y listar**
**Como** administrador de la plataforma web  
**quiero** crear vendedores mediante modal y verlos en tabla  
**para** administrar el equipo comercial desde la plataforma.  
**Criterios de aceptación**
- Tabla: Nombre, Pais, Región, Estado.
- Modal “Nuevo vendedor”.  
**Campos (modal):** Nombre, Pais, Región, Estado.

---

#### **FE-08 — Planes de venta: crear y listar**
**Como** administrador de la plataforma web  
**quiero** crear planes de venta mediante modal y verlos en tabla  
**para** definir metas y periodos de venta.  
**Criterios de aceptación**
- Tabla: Nombre Vendedor, Periodo, Meta, Cifra actual, Estado.
- Modal “Nuevo plan”.  
**Campos (modal):** Nombre Vendedor, Periodo, Meta, Cifra actual, Estado.

---

### **Backend / BFF (BE)**

#### **BE-01 — Autenticación y control de acceso**
**Como** administrador de la plataforma web  
**quiero** que el backend emita tokens y aplique roles  
**para** proteger los recursos de la plataforma.  
**Criterios de aceptación**
- Login, emisión/validación de token y verificación de rol en BFF/servicios.
- Rutas administrativas solo accesibles con el rol correspondiente.

---

#### **BE-02 — Proveedores (crear/listar)**
**Como** administrador de la plataforma web  
**quiero** endpoints para crear y listar proveedores  
**para** mantener el catálogo actualizado.  
**Criterios de aceptación**
- Endpoint de creación y listado con validaciones mínimas y estados coherentes.

---

#### **BE-03 — Productos (crear/listar + carga masiva)**
**Como** administrador de la plataforma web  
**quiero** endpoints para crear/listar productos y subir archivos de carga masiva  
**para** agregar productos de forma rápida y confiable.  
**Criterios de aceptación**
- Creación y listado individual.
- Endpoint de carga masiva que procese CSV/XLSX y retorne un resumen.

---

#### **BE-04 — Inventario (movimientos + listado)**
**Como** administrador de la plataforma web  
**quiero** registrar movimientos y consultar inventario por SKU/bodega  
**para** tener las existencias correctas en todo momento.  
**Criterios de aceptación**
- Endpoint de movimiento (ingreso/egreso/ajuste) con motivo.
- Listado por SKU/bodega con cantidades resultantes.

---

#### **BE-05 — Bodegas (crear/listar)**
**Como** administrador de la plataforma web  
**quiero** crear bodegas y listarlas  
**para** organizar los productos por ubicación.  
**Criterios de aceptación**
- Endpoint de creación y listado con datos mínimos de la bodega.

---

#### **BE-06 — Vendedores (crear/listar)**
**Como** administrador de la plataforma web  
**quiero** crear y listar vendedores  
**para** contar con el equipo comercial en la plataforma.  
**Criterios de aceptación**
- Endpoint de creación y listado con datos mínimos del vendedor.

---

#### **BE-07 — Planes de venta (crear/listar)**
**Como** administrador de la plataforma web  
**quiero** crear y listar planes de venta  
**para** establecer metas y periodos de seguimiento.  
**Criterios de aceptación**
- Endpoint de creación y listado con metas y periodo.

---

#### **BE-08 — Órdenes (crear/listar, MVP)**
**Como** administrador de la plataforma web  
**quiero** crear órdenes con ítems y listarlas  
**para** dar inicio al ciclo de despacho.  
**Criterios de aceptación**
- Endpoint para crear orden (cliente, ítems) con estado inicial “creada”.
- Endpoint para listar órdenes con datos básicos.

---

### **Infraestructura / Operación (INFRA)**

#### **INFRA-01 — Datos semilla y configuración de entorno**
**Como** administrador de la plataforma web  
**quiero** disponer de datos de ejemplo y variables configuradas  
**para** ejecutar los flujos del sprint en desarrollo.  
**Criterios de aceptación**
- Seeds de proveedores, productos, bodegas, vendedores, planes.
- Variables de entorno y secretos definidos para backend y web.

---

#### **INFRA-02 — Despliegue a ambiente de desarrollo**
**Como** administrador de la plataforma web  
**quiero** que backend y web estén desplegados en un entorno accesible  
**para** validar los flujos del sprint.  
**Criterios de aceptación**
- Servicios accesibles (API + Web) con autenticación activa.

---

#### **INFRA-03 — Almacenamiento de archivos para carga masiva**
**Como** administrador de la plataforma web  
**quiero** un almacenamiento confiable para los archivos de carga masiva  
**para** soportar la creación de productos por archivo.  
**Criterios de aceptación**
- Bucket/repositorio creado y accesible desde el servicio de productos.
- Límites de tamaño y tipos de archivo configurados.


# Historias de Arquitectura Corregidas


## **A-01 — SLA disponibilidad**
**Como** usuario de compras  
**cuando** accedo a la plataforma web  
**dado que** el sistema opera normalmente  
**quiero** que esté disponible  
**para** realizar pedidos críticos.  
**Esto debe suceder** el 99.95% del tiempo mensual (máximo 26.4 min downtime/mes).  
**Criterios de aceptación**
- Dado el monitoreo continuo, Cuando se mide la disponibilidad mensual, Entonces el uptime es ≥99.95%.

---

## **A-02 — Desempeño consultas**
**Como** cliente institucional  
**cuando** consulto inventario  
**dado que** el sistema está bajo carga normal (100 req/min)  
**quiero** recibir respuesta rápida  
**para** tomar decisiones inmediatas sobre disponibilidad.  
**Esto debe suceder** en menos de 2 segundos el 95% de las veces.  
**Criterios de aceptación**
- Dado test de carga de 100 req/min durante 10 min, Cuando se miden los tiempos de respuesta, Entonces P95 ≤2s en consultas.

---

## **A-03 — Throughput campañas**
**Como** responsable de compras  
**cuando** proceso pedidos masivos  
**dado que** el sistema está en pico de demanda durante campañas sanitarias  
**quiero** que procese todos los pedidos sin rechazos  
**para** no perder ventas críticas.  
**Esto debe suceder** procesando ≥400 pedidos/min con 99% de éxito.  
**Criterios de aceptación**
- Dado escenario de pico de 30 min, Cuando se mide throughput, Entonces proceso ≥400 pedidos/min con tasa éxito ≥99%.

---

## **A-04 — Pipeline CI/CD**
**Como** desarrollador  
**cuando** hago merge de código  
**dado que** el pipeline ejecuta todas las validaciones  
**quiero** que complete rápidamente  
**para** acelerar entregas sin comprometer calidad.  
**Esto debe suceder** en menos de 10 minutos el 100% de las veces.  
**Criterios de aceptación**
- Dado un PR con cambios, Cuando corre pipeline completo, Entonces tiempo total ≤10 min con todos los gates verdes.

---

## **A-05 — Logging y métricas**
**Como** administrador  
**cuando** monitoreo el sistema  
**dado que** está en operación normal  
**quiero** visualizar logs estructurados y métricas en tiempo real  
**para** resolver incidentes rápidamente.  
**Esto debe suceder** con disponibilidad del 100% de métricas.  
**Criterios de aceptación**
- Dado cualquier endpoint ejecutándose, Cuando monitoreo, Entonces veo métricas y logs consultables en tiempo real.

---

## **A-06 — Rollback rápido**
**Como** administrador  
**cuando** detecto una versión defectuosa  
**dado que** el sistema está fallando en producción  
**quiero** revertir a versión estable  
**para** minimizar impacto en operaciones críticas.  
**Esto debe suceder** en menos de 5 minutos el 100% de las veces.  
**Criterios de aceptación**
- Dado release fallido detectado, Cuando ejecuto rollback, Entonces sistema revierte en ≤5 min.

---

## **A-07 — Validación server-side**
**Como** encargado de almacén  
**cuando** registro lotes de productos  
**dado que** el sistema opera normalmente  
**quiero** que valide campos obligatorios en el servidor  
**para** prevenir errores de inventario.  
**Esto debe suceder** el 100% de las veces bloqueando datos incompletos.  
**Criterios de aceptación**
- Dado registro de lote, Cuando faltan campos obligatorios, Entonces sistema bloquea guardado 100% de las veces.

---

## **A-08 — Instrumentación latencia**
**Como** administrador  
**cuando** monitoreo performance  
**dado que** el sistema está bajo carga normal  
**quiero** visualizar métricas P95 en panel  
**para** verificar cumplimiento de SLA.  
**Esto debe suceder** mostrando alertas cuando latencia supere 2 segundos.  
**Criterios de aceptación**
- Dado test de carga en endpoints, Cuando mido latencia, Entonces métricas P95 visibles y alertan si >2s.

---

## **A-09 — Logs centralizados**
**Como** administrador  
**cuando** investigo errores  
**dado que** el sistema presenta fallos  
**quiero** consultar logs unificados de todos los componentes  
**para** encontrar trazas completas en troubleshooting.  
**Esto debe suceder** encontrando correlación en menos de 1 minuto.  
**Criterios de aceptación**
- Dado error 5xx, Cuando consulto logs centralizados, Entonces encuentro traza completa en ≤1 min.

---

## **A-10 — Regresión automática**
**Como** desarrollador  
**cuando** merge código  
**dado que** el pipeline ejecuta pruebas completas  
**quiero** que detecte defectos críticos automáticamente  
**para** prevenir bugs en producción.  
**Esto debe suceder** completando en menos de 10 minutos y bloqueando merge si hay defectos.  
**Criterios de aceptación**
- Dado PR para merge, Cuando pipeline ejecuta pruebas, Entonces completa <10 min y bloquea si hay defectos críticos.

---

## **A-11 — Escalabilidad horizontal**
**Como** administrador  
**cuando** aumenta la carga de usuarios  
**dado que** el sistema detecta sobrecarga (>80% CPU)  
**quiero** que escale automáticamente  
**para** mantener performance.  
**Esto debe suceder** en menos de 2 minutos el 100% de las veces.  
**Criterios de aceptación**
- Dado sobrecarga detectada, Cuando CPU >80%, Entonces autoescala en ≤2 min.

---

## **A-12 — Localización productos**
**Como** operario de bodega  
**cuando** busco ubicación de productos  
**dado que** el sistema opera con inventario completo  
**quiero** respuesta inmediata  
**para** preparar pedidos eficientemente.  
**Esto debe suceder** en menos de 1 segundo el 99% de las veces.  
**Criterios de aceptación**
- Dado búsqueda de producto, Cuando consulto ubicación, Entonces respuesta en <1s P99.

---

## **A-13 — Generación rutas**
**Como** coordinador de entregas  
**cuando** optimizo rutas de hasta 20 camiones  
**dado que** el sistema procesa datos logísticos  
**quiero** cálculo rápido  
**para** ajustar entregas en tiempo real.  
**Esto debe suceder** en menos de 3 segundos el 100% de las veces.  
**Criterios de aceptación**
- Dado optimización de 20 rutas, Cuando genero cálculo, Entonces completa en <3s.

---

## **A-14 — Sincronización móvil**
**Como** vendedor  
**cuando** actualizo datos desde app móvil  
**dado que** tengo conectividad intermitente  
**quiero** que sincronice automáticamente  
**para** mantener información actualizada.  
**Esto debe suceder** en menos de 500ms cuando hay conectividad.  
**Criterios de aceptación**
- Dado conectividad disponible, Cuando sincronizo app, Entonces completa en <500ms.

---

## **A-15 — Detección anomalías**
**Como** supervisor de seguridad  
**cuando** ocurren operaciones sospechosas  
**dado que** el sistema monitorea patrones normales  
**quiero** alertas inmediatas  
**para** prevenir fraudes.  
**Esto debe suceder** en menos de 2 segundos el 100% de las veces.  
**Criterios de aceptación**
- Dado operación anómala, Cuando sistema detecta patrón, Entonces alerta en <2s.


---
# JIRA estaba caido :c
<img width="1628" height="1044" alt="Screenshot from 2025-09-21 23-56-15" src="https://github.com/user-attachments/assets/5ef75f5f-c469-43b9-bda7-1c15f051b9fc" />
