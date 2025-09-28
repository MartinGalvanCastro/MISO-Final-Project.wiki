# Proyecto Final II — MediSupply
## Plan de trabajo (Sprints 1, 2 y 3)

### Sprint 1 — Backend sólido + Web base (2 Semanas)
**Objetivo:** dejar operativos los servicios principales y la web con login y creación/listado de entidades clave.

**Alcance funcional**
- **Autenticación y acceso**
  - (Pendiente de decisión) La implementación del **login de administrador** se evaluará en la semana previa al inicio del bimestre.  
    - Si se cuenta con adelantos suficientes, se incluirá en la **Semana 1**.  
    - En caso contrario, se moverá a la **Semana 2**.  
- **Catálogo y maestros**
  - Proveedores: crear y listar.
  - Productos: crear individual y **carga masiva** por archivo; listar.
  - Bodegas: crear y listar.
- **Operación**
  - Inventario: añadir productos al inventario y listar productos del inventario
  - Vendedores: crear y listar.
  - Planes de venta: crear y listar.
  - Órdenes (MVP): crear orden con ítems y listar.
- **Web (Next.js)**
  - Layout y navegación lateral según Figma.
  - Vistas con **tabla + modal** para cada módulo anterior.
- **Datos y ambiente**
  - Seeds básicos (proveedores, productos, bodegas, vendedores, planes).
  - Variables de entorno configuradas para backend y web.
  - Despliegue a **ambiente de desarrollo** accesible para el equipo.

**Entregables**
- API y Web App
- Endpoints de creación/listado para Proveedores, Productos (incluida **carga masiva**), Bodegas, Inventario, Vendedores, Planes y Órdenes.
- Web con vistas de: Proveedores, Productos (incluye modal de **carga masiva**), Inventario, Bodegas, Vendedores, Planes y Órdenes.
- Ambiente dev desplegado con datos de ejemplo.

**Hitos**
- H1: CRUD de proveedores en FE y BE.
- H2: CRUD de productos de proveedores en FE y BE.
- H3: CRUD de vendedores en FE y BE.
- H4: CRUD de planes de vendedores en FE y BE.
- H5: CRUD de inventario en FE y BE.
- H6: CRUD de bodegas en FE y BE.
- (Opcional, según decisión previa al sprint) Login de administrador funcionando.

**Dependencias**
- Esquema de datos inicial aprobado.
- Archivo de plantilla para **carga masiva** (CSV/XLSX) validado por negocio.

### Sprint 2 — Web completa + Reportes + Arranque móviles (2 Semanas)
**Objetivo:** completar la web con **reportes** y habilitar el **bootstrap** de las apps móviles.

**Alcance funcional**
- **Autenticación y acceso**
  - En caso de no haberse implementado en la Semana 1, se ejecutará aquí el **login de administrador**.  
- **Reportes (backend)**
  - API para iniciar ejecuciones y consultar estado/resultado.
  - Persistencia del último resultado por tipo:
    - Ventas por vendedor (QTD)
    - Stock bajo
    - Órdenes por estado
- **Reportes (web)**
  - Vista de reportes según Figma:
    - Tabla de ejecuciones/últimos resultados.
    - **Modal** “Generar reporte”.
    - Vista de **detalle** en tabla por tipo de reporte.
- **Móviles (React Native) — bootstrap**
  - App **Ventas**: login, lista de clientes demostrativos, registrar visita, crear pedido (contra APIs existentes).
  - App **Clientes**: login, crear pedido y consultar estado.
- **Experiencia web**
  - Estados de carga/errores consistentes, textos i18n (es/en) y ajustes de accesibilidad básicos.

**Entregables**
- API de reportes operativa con tipos definidos.
- Web: vista de reportes según Figma (tabla, modal de generación y detalle).
- Repositorio RN con navegación y pantallas base para Ventas y Clientes conectadas al backend.
- (En caso de haberse diferido) Login de administrador integrado.

**Hitos**
- H1: “Generar reporte” disponible desde la web; estado y resultado visibles.
- H2: Primer reporte de “Ventas por vendedor (QTD)” consultable en detalle.
- H3: Apps móviles con login y flujo mínimo de creación/consulta de pedidos.
- (Opcional) Login de administrador disponible si no se implementó en Sprint 1.

**Dependencias**
- Definición final de campos mostrados en los reportes.
- Usuarios demo para login en móviles (credenciales y roles alineados al backend).

### Sprint 3 — Logística (rutas/vehículos) + Cierre móviles (3 Semanas)
**Objetivo:** implementar **optimización de rutas** y **tracking**, finalizar funcionalidades móviles y ultimar pendientes web.

**Alcance funcional**
- **Rutas y tracking (backend)**
  - Optimización de rutas (heurística inicial) con respuesta en dataset demo.
  - Endpoints:
    - `routes/optimize` (iniciar proceso)
    - `routes/active` (listar rutas activas con datos mínimos)
    - `routes/{id}/orders` (pedidos por ruta)
  - Tracking simulado de vehículos y actualización de estados de entrega.
- **Web (logística)**
  - Mini-dashboard logístico según Figma:
    - Rutas activas, vehículos activos, órdenes pendientes y acción **“Optimizar rutas”** vía **modal**.
  - Vista **Rutas activas**:
    - Tabla principal y **expansión** por ruta a **subtabla** de pedidos.
    - Exportación CSV del detalle mostrado.
- **Móviles (cierre)**
  - App **Ventas**: ruta del día, geolocalización de visita, notas.
  - App **Clientes**: entregas programadas y tracking.

**Entregables**
- API de logística (optimización, rutas activas, pedidos por ruta, tracking) disponible.
- Web con mini-dashboard logístico y vista de rutas activas expandible según Figma.
- Apps móviles con los flujos definidos listos para demostración.

**Hitos**
- H1: Optimización de rutas iniciada desde la web y resultados visibles.
- H2: Rutas activas consultables; pedidos por ruta accesibles mediante expansión.
- H3: Flujos móviles de Ventas y Clientes culminados con tracking simulado.

**Dependencias**
- Parâmetros de negocio para optimización (p.ej., ventanas horarias, cadena de frío, capacidad).
- Datos de ejemplo suficientes para validar rutas y tracking.

## Resumen temporal y de alcance

- **Semana 1 (Sprint 1):** backend base + web con creación/listado de entidades (tablas + modales) y ambiente dev con datos semilla.
- **Semana 2 (Sprint 2):** reportes (API + web) finalizados; **bootstrap** de móviles con flujos mínimos conectados.
- **Semana 3 (Sprint 3):** logística (optimización, rutas activas, tracking) en backend y web; móviles completados y listos para demo.