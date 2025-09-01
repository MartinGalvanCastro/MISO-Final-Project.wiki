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

### Alcance y tipos de pruebas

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
Se adopta el modelo piramidal de automatización, donde la mayor parte del esfuerzo se dedica a pruebas unitarias, seguido de integración y finalmente E2E.

#### Esquema de esfuerzo
- **Pruebas unitarias** (60%) → 38,4 h ≈ 40 h
- **Pruebas de integración** (25%) → 16 h
- **Pruebas E2E** (15%) → 9,6 h ≈ 8 h
- Total esfuerzo: **64 horas / 4 testers = 16 h por tester durante el proyecto**

#### Distribucion por nivel de prueba
| Nivel de Prueba | % Esfuerzo | Horas Totales | Horas por Tester | Herramientas |
|-----------------|------------|---------------|------------------|--------------|
| Unitarias | 60% | 40 h | 10 h | Pytest, Jest |
| Integración | 25% | 16 h | 4 h | Playwright API Testing |
| E2E (Web/Móvil) | 15% | 8 h | 2 h | Playwright, Detox |
| TOTAL | 100% | 64 h | 16 h | - |

#### Distribucion por Sprint
| Sprint | Actividad | Horas totales | Horas por Tester | Relación con pirámide |
|--------|-----------|---------------|------------------|-----------------------|
| 1 | Diseño de casos de prueba (positivos/negativos) | 8 h | 2 h | Base para todos los niveles |
| 2 | Creación de pruebas unitarias (Pytest/Jest) | 16 h | 4 h | Unitarias (60%) |
| 3 | Pruebas de integración API y performance (k6) | 16 h | 4 h | Integración (25%) |
| 4-5 | Pruebas E2E Web (Playwright) | 8 h | 2 h | E2E (15%) |
| 6-7 | Pruebas E2E Móvil (Detox) y aceptación | 8 h | 2 h | E2E (15%) |
| 8 | Validación CI/CD (pipelines automáticos) | 8 h | 2 h | Soporte transversal |
| TOTAL | - | 64 h | 16 h | - |

#### Distribución complementaria por tipo de prueba

Además de la pirámide por nivel, el esfuerzo se distribuye considerando **tipos de prueba** para cubrir aspectos funcionales y no funcionales:

| Tipo de prueba     | % Esfuerzo | Horas Totales | Horas por Tester | Herramientas                |
|--------------------|------------|---------------|------------------|-----------------------------|
| Funcionales (web/móvil) | 30% | 19 h | 4.75 h | Playwright, Detox |
| Unitarias          | 25% | 16 h | 4.0 h | Pytest, Jest        |
| Integración (API)  | 15% | 10 h | 2.5 h | Playwright API       |
| Rendimiento        | 10% | 6.5 h | 1.6 h | k6                   |
| Seguridad (OWASP/DAST) | 8% | 5 h | 1.25 h | OWASP ZAP, checklist |
| Usabilidad (UX)    | 6%  | 4 h  | 1.0 h | Heurísticas, tests manuales |
| i18n/L10n          | 4%  | 2.5 h| 0.6 h | Fixtures i18n, linters |
| Accesibilidad (a11y)| 2% | 1 h  | 0.25 h | axe-core, Lighthouse |
| **TOTAL**          | **100%** | **64 h** | **16 h** | - |

> Esta distribución complementa el modelo piramidal, asegurando que además de cubrir pruebas unitarias, integración y E2E, se dedique esfuerzo explícito a **rendimiento, seguridad, usabilidad, accesibilidad e internacionalización**, en línea con los objetivos de calidad del proyecto.

