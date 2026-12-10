# 3. Estructura del Repositorio

El proyecto está organizado en **12 carpetas estándar**, cada una con su propio `README.md` interno que explica su función dentro de la arquitectura:

```text
mcp_server/
├── assets/
│   └── docs/                          # Guías técnicas y documentación del proyecto
├── ci/
│   └── cd/                            # Configuraciones y scripts de CI/CD con GitLab CI
├── config/                            # Configuraciones de logs y políticas de acceso
├── deployment/                        # Scripts y configuraciones de despliegue (Docker, K8s, Terraform, Ansible)
├── frontend/                          # Código del front-end, configuraciones de Webpack y dependencias
├── models/                            # Modelos entrenados e hiperparámetros
├── monitoring/                        # Scripts y herramientas para monitorización en producción
├── notebooks/                         # Notebooks de Jupyter para exploración, preprocesamiento y evaluación
├── pipelines/                         # Canalizaciones de preprocesamiento, entrenamiento y predicciones
├── scripts/
│   ├── e2e_agente.py                  # Validación del flujo completo de extremo a extremo (E2E)
│   ├── ejecutar_qa.ps1                # Batería automatizada de pruebas QA en Windows
│   ├── generate_a2a_token.py          # Generación de tokens de autenticación A2A
│   ├── generate_test_keys.py          # Generación de llaves criptográficas de prueba
│   └── probar_agente.sh               # Batería automatizada de pruebas QA en Linux/macOS
├── src/
│   ├── agente_llm.py                  # Conexión e inferencia local con Ollama (Llama 3.2)
│   ├── dpop_auth.py                   # Autenticación criptográfica OAuth 2.0 + DPoP (ECDSA P-256)
│   ├── main.py                        # Punto de entrada de la API del Agente A2A (FastAPI)
│   ├── mcp_service.py                 # Cliente de comunicación autenticada hacia el Servidor MCP
│   ├── orchestrator.py                # Coordinación del flujo, validación y control de tareas
│   └── schemas.py                     # Modelos de validación de entrada y salida de datos
├── tests/
│   ├── test_agente_llm_security.py    # Pruebas de seguridad y bloqueo de consultas destructivas en el LLM
│   ├── test_agente_respuesta.py       # Pruebas de formato y estructura de respuesta del orquestador
│   ├── test_conectividad.py           # Pruebas de conectividad entre el agente y los servicios internos
│   ├── test_integracion_e2e.py        # Pruebas de integración completa de punta a punta
│   ├── test_rutas_seguras.py          # Pruebas contra path traversal y acceso a rutas no autorizadas
│   └── test_seguridad.py              # Pruebas de validación de tokens y firmas DPoP
├── .env.example                       # Plantilla de variables de entorno del proyecto
├── .gitignore                         # Archivos y carpetas ignorados por Git
├── docker-compose.yml                 # Orquestación de contenedores y redes aisladas
├── Dockerfile                         # Definición de imagen Docker para el Agente A2A
├── GUIA_PRUEBAS.md                    # Detalle técnico y criterios de aceptación de pruebas
├── README.md                          # Punto de entrada y panorama general del proyecto
└── requirements.txt                   # Dependencias de Python del proyecto
```

---

## Referencias

* Documentación interna por módulo: cada carpeta cuenta con su archivo `README.md` dedicado.
* Orquestación de contenedores: [`docker-compose.yml`](../../docker-compose.yml)
* Configuración de entorno: [`.env.example`](../../.env.example)

---

[Volver al inicio](../../README.md) | [Anterior: Requisitos Previos](02-requisitos-previos.md) | [Siguiente: Instalación y Despliegue](04-instalacion-despliegue.md)
