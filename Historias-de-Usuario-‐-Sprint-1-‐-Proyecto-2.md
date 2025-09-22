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

---

### **Arquitectura (ARQ)**

#### ARQ-01 — Pipeline CI/CD ≤ 10 min
**Como** equipo de desarrollo  
**quiero** que el pipeline complete en ≤10 min con todas las validaciones  
**para** acelerar entregas manteniendo la calidad.

**Criterios de aceptación**
- El pipeline de PR ejecuta, como mínimo: *lint*, *unit*, *integration* y *e2e*.
- Tiempo total de una ejecución sin cola: **≤ 10 minutos** desde el disparo hasta el resultado final.
- Todos los *gates* deben estar en estado **verde** para permitir *merge*.

---

#### ARQ-02 — Rollback rápido ≤ 5 min
**Como** sistema  
**quiero** que los despliegues de versiones defectuosas se reviertan en ≤5 min  
**para** minimizar el impacto en operaciones críticas.

**Criterios de aceptación**
- Existe un procedimiento de *rollback* **documentado y automatizado** (p. ej., *blue/green*).
- La acción de *rollback* puede ejecutarse bajo demanda y revierte a la última versión estable en **≤ 5 minutos**.
- Al finalizar, el tráfico queda servido por la versión estable y se registran eventos de *rollback* y resultado.
