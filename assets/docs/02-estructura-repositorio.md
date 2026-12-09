# 2. Estructura y Arquitectura del Repositorio

Este documento describe cómo está organizado el proyecto `mcp_server` para facilitar su lectura, mantenimiento e implementación por parte de nuevos desarrolladores o equipos. La arquitectura separa la lógica del servidor MCP, la autenticación, los servicios de datos, los scripts de apoyo, el despliegue en contenedores y las pruebas automatizadas.

---

## Mapa General de Carpetas y Archivos

A continuación se presenta la estructura principal del repositorio:

```text
mcp_server/
├── assets/
│   └── docs/                  # Guías técnicas y documentación del proyecto
├── ci/
│   └── cd/                    # Espacio reservado para configuraciones de entrega continua
├── config/                    # Políticas de acceso, credenciales de prueba y configuración
├── deployment/
│   ├── compose/               # Definiciones de Compose y plantilla de variables de entorno
│   └── docker/                # Dockerfiles para el servidor MCP y ejecución de pruebas
├── frontend/                  # Espacio reservado para interfaz o componentes frontend
├── models/                    # Espacio reservado para modelos o artefactos asociados
├── monitoring/                # Espacio reservado para observabilidad y monitoreo
├── notebooks/                 # Espacio reservado para exploración y análisis interactivo
├── pipelines/                 # Espacio reservado para flujos de procesamiento de datos
├── scripts/                   # Scripts de pruebas end-to-end y generación de tokens/llaves
├── src/
│   ├── common/                # Utilidades compartidas (configuración, logging)
│   └── mcp/
│       ├── auth/              # Manejo y rutas de autenticación (OAuth 2.0 y DPoP)
│       ├── client/            # Cliente de prueba para validar conexiones y herramientas
│       ├── server/            # Arranque del servidor MCP, herramientas, recursos y prompts
│       └── services/          # Lógica de negocio (cálculos, sistema, llaves y consultas)
├── tests/
│   ├── integration/           # Pruebas de integración del servidor y autenticación
│   └── unit/                  # Pruebas unitarias por módulo y servicio
├── .dockerignore              # Exclusiones al construir imágenes Docker
├── .gitignore                 # Archivos y carpetas ignorados por Git
├── .gitlab-ci.yml             # Definición de pipeline en GitLab CI
├── docker-compose.yml         # Orquestación principal en la raíz del proyecto
├── pytest.ini                 # Configuración de ejecución de pruebas con Pytest
└── README.md                  # Punto de entrada y panorama general del proyecto
```

---

## Responsabilidad de Cada Componente

### Núcleo del servidor y servicios (`src/`)
* **`src/mcp/server/`**: Contiene el punto de entrada del servidor (`main.py`), autenticación a nivel de servidor (`auth.py`), metadatos (`metadata.py`), definición de herramientas (`tools.py`), recursos (`resources.py`) y *prompts* (`prompts.py`).
* **`src/mcp/services/`**: Encapsula la lógica operativa del servidor mediante servicios separados: cálculo (`calculator_service.py`), información del sistema (`system_service.py`), construcción de claves de objeto (`object_key.py`), consultas de datos (`query_service.py`) y acceso a almacenamiento de objetos (`minio_service.py`, en transición hacia **RustFS** en la documentación y configuración del proyecto).
* **`src/mcp/auth/`**: Implementa el flujo de autenticación y validación de tokens en `oauth_handler.py` y `oauth_router.py`, incluyendo soporte para **OAuth 2.0 + DPoP**.
* **`src/mcp/client/`**: Incluye `test_client.py` para simular interacciones de cliente contra el servidor MCP.
* **`src/common/` y utilidades en `src/`**: Agrupa módulos auxiliares como `cargar_datos.py`, `json_formatter.py` y `probar_permisos.py`.

### Despliegue, configuración y automatización (`deployment/`, `config/`, `scripts/`)
* **`docker-compose.yml` y `deployment/compose/`**: Definen los servicios, redes, volúmenes y variables de entorno (incluyendo `.env.example`) para levantar el sistema en contenedores de forma reproducible.
* **`deployment/docker/`**: Contiene `Dockerfile.mcp` para empaquetar el servidor y `Dockerfile.tests` para ejecutar pruebas en un entorno aislado.
* **`config/`**: Almacena archivos de configuración y políticas de acceso (como `politica-confidencial.json` y `politicalector.json`) así como parámetros de acceso para almacenamiento.
* **`scripts/`**: Reúne utilidades operativas para pruebas y desarrollo, como `e2e_agente.py`, `generate_a2a_token.py`, `generate_dev_token.py` y `generate_test_keys.py`.
* **`.gitlab-ci.yml` y carpetas evolutivas (`ci/cd/`, `frontend/`, `models/`, `monitoring/`, `notebooks/`, `pipelines/`)**: Establecen la base de integración continua y dejan listos los directorios para ampliar capacidades del proyecto sin alterar el núcleo.

### Verificación y calidad (`tests/`)
* **`tests/unit/`**: Verifica de forma aislada componentes específicos como cálculos, manejo de claves de objeto, consultas, servidor, herramientas y flujos/pruebas de DPoP y OAuth.
* **`tests/integration/`**: Valida el comportamiento conjunto del servidor MCP y la autenticación mediante `conftest.py`, `test_mcp_auth.py` y `test_mcp_server.py`.

---

## Cómo usar esta estructura al implementar

1. Si vas a **entender qué hace el servidor**, revisa primero `src/mcp/server/` y `src/mcp/services/`.
2. Si vas a **revisar seguridad y permisos**, inspecciona `src/mcp/auth/` y los archivos de políticas en `config/`.
3. Si vas a **levantar o probar el entorno**, consulta `docker-compose.yml`, `deployment/` y `tests/`.

---

## Referencias

> Model Context Protocol. (s.f.). *Architecture overview*. https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture

> PrefectHQ. (s.f.). *FastMCP: The fast, Pythonic way to build MCP servers and clients*. GitHub. https://github.com/PrefectHQ/fastmcp

> Docker. (s.f.). *Docker Compose overview and compose file reference*. https://docs.docker.com/compose/

> pytest. (s.f.). *pytest documentation*. https://docs.pytest.org/en/stable/contents.html