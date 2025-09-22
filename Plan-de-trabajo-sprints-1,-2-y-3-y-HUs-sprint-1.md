# Proyecto Final II — MediSupply  
## Versión inicial del plan de trabajo (Sprints 1, 2 y 3) + Historias de Usuario Sprint 1

---

## Plan de trabajo (Sprints 1, 2 y 3)

### **Sprint 1 — Backend sólido + Web base (Semana 1)**
**Objetivo:** Dejar APIs y web operativas con autenticación y **creación/listado** de entidades clave.  
**Entregables:**
- Autenticación y autorización por rol (BFF Web).
- Servicios/backend para **crear** y **listar**: Proveedores, Productos (incluye **carga masiva** por archivo), Inventario (movimientos), Bodegas, Vendedores, Planes de venta y Órdenes (MVP).
- Web (Next.js) con **navegación protegida** y vistas (tabla + modal) de: Proveedores, Productos de proveedor (incluye modal de **carga masiva**), Inventario (modal de **movimiento**), Bodegas, Vendedores, Planes de venta y Órdenes.
- Datos semilla mínimos para operar los flujos.

---

### **Sprint 2 — Web completa + Reportes + Arranque móviles (Semana 2)**
**Objetivo:** Cerrar la web con **reportes** e iniciar apps móviles (Ventas y Clientes).  
**Entregables:**
- API de reportes (ejecutar/consultar y persistir último resultado por tipo: Ventas por vendedor QTD, Stock bajo, Órdenes por estado).
- Web (reportes) según Figma: listado en **tabla** de ejecuciones/últimos resultados; **modal** para generar; detalle en tabla.
- Móviles (React Native) – bootstrap:
  - Ventas: login, lista clientes demo, registrar visita, crear pedido.
  - Clientes: login, crear pedido y consultar estado.
- Mejoras de estados de carga/errores, i18n (es/en) y accesibilidad básica en web.

---

### **Sprint 3 — Logística (rutas/vehículos) + Cierre móviles (Semana 3)**
**Objetivo:** Implementar optimización de rutas y tracking, finalizar móviles y rematar pendientes de web.  
**Entregables:**
- Rutas (backend): optimización (heurística inicial), rutas activas, pedidos por ruta y tracking simulado de vehículos.
- Web (logística) según Figma:
  - Mini-dashboard logístico (rutas activas, vehículos activos, órdenes pendientes y acción **“Optimizar rutas”** mediante modal).
  - **Rutas activas**: tabla que, al seleccionar una ruta, **se expande** mostrando **subtabla** con pedidos; exportación CSV.
- Móviles finales:
  - Ventas: ruta del día, geolocalización de visita y notas.
  - Clientes: entregas programadas y tracking.

---

## Historias de Usuario — Sprint 1 (funcionales, por capa)

> **Nota:** El flujo web **no incluye edición ni eliminación**; únicamente **creación** y **listado**. Todas las historias web son para **administrador de la plataforma web**.

### **Frontend Web (FE)**

#### **FE-01 — Autenticación y navegación protegida**
**Como** administrador de la plataforma web  
**quiero** iniciar sesión y acceder solo a las vistas habilitadas  
**para** trabajar de forma segura.  
**Criterios de aceptación**
- Puedo iniciar/cerrar sesión y visualizar mi rol.
- Rutas no permitidas son inaccesibles/redirigen.
- Layout y navegación lateral según Figma; cada vista muestra **tabla** y botón **“Nuevo …”** que abre **modal**.

---

#### **FE-02 — Proveedores: crear y listar**
**Como** administrador de la plataforma web  
**quiero** crear proveedores mediante modal y verlos en una tabla  
**para** mantener el catálogo de proveedores al día.  
**Criterios de aceptación**
- Tabla con columnas: Nombre, NIT, País, Estado.
- Modal “Nuevo proveedor” con validaciones mínimas.
- Tras guardar, la tabla refleja el nuevo registro.  
**Campos (modal):** Nombre, NIT, País, Contacto, Email, Estado.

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
- Tabla con columnas: SKU, Nombre, Proveedor, Categoría, Estado.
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
**Campos (modal):** Nombre, Ubicación, Tipo (general/cadena de frío), Capacidad (opcional), Estado.

---

#### **FE-06 — Inventario: registrar movimiento**
**Como** administrador de la plataforma web  
**quiero** registrar ingresos, egresos o ajustes desde un modal y verlos reflejados en la tabla  
**para** mantener el inventario al día.  
**Criterios de aceptación**
- Tabla: SKU, Bodega, Lote, Cantidad, Vencimiento, Estado.
- Modal “Registrar movimiento” (tipo de movimiento, cantidad, motivo).  
**Campos (modal):** SKU, Bodega, Tipo (ingreso/egreso/ajuste), Cantidad, Motivo.

---

#### **FE-07 — Vendedores: crear y listar**
**Como** administrador de la plataforma web  
**quiero** crear vendedores mediante modal y verlos en tabla  
**para** administrar el equipo comercial desde la plataforma.  
**Criterios de aceptación**
- Tabla: Nombre, Email, Región, Estado.
- Modal “Nuevo vendedor”.  
**Campos (modal):** Nombre, Email, Región, Teléfono, Estado.

---

#### **FE-08 — Planes de venta: crear y listar**
**Como** administrador de la plataforma web  
**quiero** crear planes de venta mediante modal y verlos en tabla  
**para** definir metas y periodos de venta.  
**Criterios de aceptación**
- Tabla: Nombre, Periodo, Meta, Responsable, Estado.
- Modal “Nuevo plan”.  
**Campos (modal):** Nombre, Periodo (desde/hasta), Meta (monto/unidades), Responsable, Estado.

---

#### **FE-09 — Órdenes: crear y listar (MVP)**
**Como** administrador de la plataforma web  
**quiero** crear una orden con ítems mediante modal y verla en tabla  
**para** iniciar el proceso de despacho de pedidos.  
**Criterios de aceptación**
- Tabla: ID, Cliente, Fecha, Total, Estado.
- Modal “Nueva orden”: cliente e ítems (producto, cantidad, precio).  
**Regla:** Estado inicial “creada”.  
**Campos (modal):** Cliente, Ítems [{Producto, Cantidad, Precio}], Observaciones (opcional).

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
