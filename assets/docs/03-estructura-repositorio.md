# 3. Estructura del Repositorio

El proyecto está organizado en **12 carpetas estándar**, cada una con su propio `README.md` interno que explica su función dentro de la arquitectura:

| Carpeta | Función dentro del Proyecto |
| :--- | :--- |
| **[`assets/`](../../assets/README.md)** | Almacena archivos estáticos y recursos adicionales como imágenes y la documentación técnica en `assets/docs/`. |
| **[`config/`](../../config/README.md)** | Contiene los archivos de configuración del proyecto, incluyendo configuraciones de logs (`logging.yml`) y políticas de acceso (`politica-confidencial.json`, `politicalector.json`). |
| **[`notebooks/`](../../notebooks/README.md)** | Contiene los notebooks de Jupyter para exploración de datos, preprocesamiento, entrenamiento y evaluación de modelos. |
| **[`src/`](../../src/README.md)** | Contiene el código fuente del proyecto (`main.py`, `orchestrator.py`, `agente_llm.py`, `dpop_auth.py`, `mcp_service.py`, `schemas.py`). |
| **[`tests/`](../../tests/README.md)** | Contiene las pruebas unitarias y de integración para asegurar la funcionalidad y calidad del código. |
| **[`scripts/`](../../scripts/README.md)** | Contiene scripts de automatización para generar llaves/tokens, validar pruebas y ejecutar flujos E2E. |
| **[`pipelines/`](../../pipelines/README.md)** | Contiene las canalizaciones para el preprocesamiento de datos, entrenamiento del modelo y predicciones. |
| **[`deployment/`](../../deployment/README.md)** | Contiene los scripts y configuraciones para el despliegue del modelo ya sea en Docker, Kubernetes, Terraform o Ansible. |
| **[`monitoring/`](../../monitoring/README.md)** | Contiene los scripts y herramientas para la monitorización del modelo en producción. |
| **[`ci/cd/`](../../ci/cd/README.md)** | Contiene las configuraciones y scripts para integración continua (CI) y despliegue continuo (CD) con GitLab CI. |
| **[`frontend/`](../../frontend/README.md)** | Contiene el código del front-end del proyecto, con configuraciones de Webpack y dependencias. |
| **[`models/`](../../models/README.md)** | Almacena los modelos entrenados y sus hiperparámetros de entrenamiento. |

---

## Archivos principales en la raíz

* **Orquestación de contenedores:** [`docker-compose.yml`](../../docker-compose.yml)
* **Construcción de imagen:** [`Dockerfile`](../../Dockerfile)
* **Plantilla de entorno:** [`.env.example`](../../.env.example)
* **Dependencias de Python:** [`requirements.txt`](../../requirements.txt)

---

[Volver al inicio](../../README.md) | [Anterior: Requisitos Previos](02-requisitos-previos.md) | [Siguiente: Instalación y Despliegue](04-instalacion-despliegue.md)
