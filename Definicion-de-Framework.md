## Definición de Frameworks y Ambientes

### Framework para pruebas
| Herramienta | Propósito | Alcance |
|-------------|-----------|---------|
| **Pytest** | Framework de pruebas unitarias y de integración en Python. | Backend (FastAPI + SQLAlchemy). |
| **Jest** | Framework de pruebas unitarias en JavaScript/TypeScript. | Frontend web (Next.js) y móvil (React Native). |
| **React Testing Library** | Librería para pruebas de integración en componentes React. | Frontend web (UI ShadCN + Tailwind). |
| **React Native Testing Library** | Librería para pruebas de integración en vistas móviles. | Aplicación móvil (React Native). |
| **Playwright** | Framework para pruebas E2E en web. | Flujos completos en Next.js. |
| **Detox** | Framework para pruebas E2E en móvil. | Flujos completos en React Native. |

---

### Framework para el componente web (alineado con test e internacionalización)
| Componente | Framework | Complementos | Alcance |
|------------|-----------|--------------|---------|
| **Frontend Web** | React (Next.js, TypeScript) | ShadCN (UI), TailwindCSS (estilos), **Jest + React Testing Library** (tests), **Playwright** (E2E), **next-i18next** (internacionalización). | Construcción de la aplicación web, interfaz accesible, soporte multilenguaje, pruebas unitarias, de integración y E2E. |

---

### Framework para el componente móvil (alineado con test e internacionalización)
| Componente | Framework | Complementos | Alcance |
|------------|-----------|--------------|---------|
| **Frontend Móvil** | React Native (TypeScript) | React Native Testing Library (tests de integración), Detox (E2E), **react-intl** o **react-i18next** (internacionalización). | Construcción de la aplicación móvil, pruebas unitarias y de integración, soporte multilenguaje. |

---

### Ambiente cloud para backend y herramientas para test
| Componente | Tecnología | Propósito |
|------------|------------|-----------|
| **Backend** | Python 3.12 + FastAPI + SQLAlchemy + Pydantic + Marshmallow | API principal para lógica de negocio y validación de datos. |
| **Base de Datos** | PostgreSQL | Persistencia de datos transaccionales. |
| **Cloud** | AWS (EC2, RDS, S3, EKS) | Infraestructura y despliegue en la nube. |
| **Orquestador** | Kubernetes | Escalabilidad, despliegues y tolerancia a fallos. |
| **Test backend** | Pytest | Unitarias e integración API/BD. |
| **Test API** | SwaggerUI (documentación interactiva) | Validación manual de endpoints REST. |
| **Carga/Performance** | k6 (integrable) | Validación de desempeño bajo carga. |
