### Aplicación bajo pruebas
**Nombre Aplicación:** MediSupply  
**Versión:** 1.0  
**Descripción:** MediSupply es una plataforma web y móvil para la gestión integral de compras, inventarios y distribución de insumos médicos, enfocada en optimizar rutas, reducir pérdidas por vencimiento y mejorar la eficiencia operativa.

#### Componentes para probar (Funcionalidades Core)

**Aplicación web:**
- Registro y autenticación de usuarios.
- Gestión de inventario y consulta en tiempo real.
- Registro y validación de lotes con fechas de vencimiento.
- Creación, validación y seguimiento de pedidos.
- Generación y asignación de rutas de distribución.
- Visualización de ubicación y estado de entregas.
- Carga masiva de productos y proveedores.
- Exportación de reportes en formatos estándar.
- Gestión de usuarios y roles con control de acceso.

**Aplicación móvil (fuerza de ventas y clientes):**
- Autenticación de usuario.
- Creación de pedidos con validación de stock.
- Consulta del estado de pedidos y entregas programadas.
- Navegación fluida entre secciones sin recargas completas.

**API y Backend:**
- Endpoints REST para consumo desde web y móvil.
- Validación de datos y reglas de negocio.
- Gestión transaccional con PostgreSQL.
- Auditoría y trazabilidad de operaciones críticas.

#### Diagrama de Arquitectura
Ver apartado 4, Visión de arquitectura.

#### Diagrama de Contexto
Ver apartado 4, Visión de arquitectura.

### Contexto de la estrategia de pruebas

#### Objetivo principal
Ejecutar pruebas continuas durante el desarrollo del proyecto, incluyendo pruebas manuales y automatizadas sobre las funcionalidades core, verificando la calidad, disponibilidad, rendimiento y correctitud de la aplicación para cumplir con los objetivos de negocio y requisitos no funcionales establecidos.

#### Objetivos específicos
- Ejecutar pruebas unitarias, de integración y E2E sobre los módulos principales.
- Validar el cumplimiento de requisitos funcionales y no funcionales.
- Automatizar pruebas en web y móvil para optimizar tiempos y repetibilidad.
- Evaluar la capacidad de la plataforma en escenarios de alta carga.
- Garantizar la disponibilidad y correcto funcionamiento en despliegues sin interrupción.

#### Duración de la iteración de pruebas

| Sprint | Objetivo | Duración | Semana | Esfuerzo |
|--------|----------|----------|--------|----------|
| 1 | Diseño de pruebas y casos de prueba | 4 h | 1 | 1 h por tester |
| 1 | Definición de casos positivos y negativos | 4 h | 1 | 1 h por tester |
| 2 | Creación de pruebas unitarias (Pytest, Jest) | 8 h | 2 | 2 h por tester |
| 3 | Pruebas de integración API | 8 h | 3 | 2 h por tester |
| 3 | Pruebas de performance (k6) | 8 h | 3 | 2 h por tester |
| 4 | Pruebas E2E web (Playwright) | 8 h | 4 | 2 h por tester |
| 5 | Pruebas E2E web (Playwright) | 8 h | 5 | 2 h por tester |
| 6 | Pruebas de integración pipeline CI/CD | 8 h | 6 | 2 h por tester |
| 6 | Pruebas E2E móvil (Detox) | 8 h | 6 | 2 h por tester |
| 7 | Pruebas E2E móvil (Detox) | 8 h | 7 | 2 h por tester |
| 7 | Pruebas de aceptación | 8 h | 7 | 2 h por tester |

### Presupuesto de pruebas

#### Recursos Humanos
4 testers internos, con disponibilidad total de **64 horas** durante el proyecto, distribuidas según la planificación por sprint.

#### Recursos Computacionales
- 3 estaciones con Windows 11, 16 GB RAM, SSD 1 TB, Intel Core i7 o superior, navegadores Chrome, Firefox.
- 1 estación Mac (Apple M1 Pro, 16 GB RAM) con navegadores Chrome y Safari.
- Dispositivos móviles Android e iOS para pruebas físicas y emuladas.

#### Recursos Económicos
No se asigna presupuesto adicional para subcontratación; todo el proceso se ejecutará internamente dado que el presupuesto para las pruebas está asignado dentro del presupuesto global del proyecto. 

### Tipos de pruebas

| Nivel | Tipo | Técnica | Objetivo |
|-------|------|---------|----------|
| Unitario | Funcionales y caja blanca | Pytest, Jest | Validar el correcto funcionamiento de componentes individuales. |
| Integración | Funcionales y caja negra | Playwright API testing | Verificar la comunicación y flujo de datos entre módulos. |
| Performance | No funcionales | k6 | Validar tiempos de respuesta y resistencia bajo carga. |
| Aceptación | E2E | Playwright, Detox | Validar flujos completos en web y móvil antes de release. |

### Distribución de esfuerzo
Se aplicará el modelo piramidal de automatización: **60% pruebas unitarias**, **25% de integración**, **15% E2E**.  
La ejecución será continua, alineada con el ciclo de desarrollo, para detectar y corregir defectos lo antes posible.