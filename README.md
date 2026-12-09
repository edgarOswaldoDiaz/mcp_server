# Agente A2A — Guía de Implementación (Equipo B)

Implementación del **Agente Inteligente A2A (Agent-to-Agent)** diseñado para responder consultas en lenguaje natural de forma privada, segura y reproducible, conectando un modelo de lenguaje local (**Ollama / Llama 3.2**) con almacenamiento aislado (**RustFS**) y comunicación autenticada hacia el servidor MCP (**OAuth 2.0 + DPoP**).

> **Alcance de esta rama (`A2A-para-implementacion`):** Contiene únicamente la arquitectura, código fuente, configuraciones y pruebas correspondientes al **Equipo B (Agente A2A)**, evitando duplicar la documentación y servicios propios del **Equipo A (Servidor MCP)**.

---

## ¿Qué problema resuelve esta solución y por qué está diseñada así?

* **Privacidad total sin depender de la nube:** El procesamiento en lenguaje natural corre de forma local mediante **Ollama (`Llama 3.2`)**, evitando que datos sensibles salgan hacia APIs externas.
* **Seguridad multicapa desde el diseño:**
  * **Validación de entrada:** Bloquea consultas destructivas o maliciosas (como intentos de borrar tablas o rutas no autorizadas) antes de que lleguen a ejecutarse.
  * **Autenticación criptográfica (OAuth 2.0 + DPoP):** Cada petición entre el Agente A2A y el servidor MCP va firmada con llaves efímeras (ECDSA P-256), impidiendo que un token interceptado pueda reutilizarse.
* **Aislamiento de infraestructura y almacenamiento (RustFS + Docker):** Los contenedores operan en redes internas aisladas, con privilegios restringidos (`no-new-privileges`) y límites de recursos para contener cualquier fallo.
* **Reproducibilidad inmediata ("llave en mano"):** Cualquier integrante o evaluador puede levantar el entorno completo y verificar su funcionamiento mediante scripts automatizados de prueba en minutos.

---

## Ingredientes (Requisitos Previos)

Antes de empezar a preparar el entorno, asegúrate de tener en tu equipo:

1. **Git** para clonar el repositorio y cambiar a la rama `A2A-para-implementacion`.
2. **Docker** y **Docker Compose** instalados y en ejecución.
3. **Python 3.11 o superior** (para generar llaves, tokens y correr pruebas locales).
4. **Ollama** instalado con el modelo `llama3.2` descargado (`ollama pull llama3.2`).
5. **Archivo de configuración `.env`** (se prepara en el Paso 2 a partir de `.env.example`).

---

## Organización de la Cocina (Estructura del Repositorio)

El proyecto está organizado en **12 carpetas estándar**, cada una con su propio `README.md` interno que explica su función:

| Carpeta | Función dentro del Proyecto |
| :--- | :--- |
| **`assets/`** | Almacena archivos estáticos y recursos adicionales como imágenes y documentos. |
| **`config/`** | Contiene los archivos de configuración del proyecto, incluyendo configuraciones de logs y políticas de acceso. |
| **`notebooks/`** | Contiene los notebooks de Jupyter para exploración de datos, preprocesamiento, entrenamiento y evaluación de modelos. |
| **`src/`** | Contiene el código fuente del proyecto (`main.py`, `orchestrator.py`, `agente_llm.py`, `dpop_auth.py`, `mcp_service.py`, `schemas.py`). |
| **`tests/`** | Contiene las pruebas unitarias y de integración para asegurar la funcionalidad y calidad del código. |
| **`scripts/`** | Contiene scripts de automatización para generar llaves/tokens, validar pruebas y ejecutar flujos E2E. |
| **`pipelines/`** | Contiene las canalizaciones para el preprocesamiento de datos, entrenamiento del modelo y predicciones. |
| **`deployment/`** | Contiene los scripts y configuraciones para el despliegue del modelo ya sea en Docker, Kubernetes, Terraform o Ansible. |
| **`monitoring/`** | Contiene los scripts y herramientas para la monitorización del modelo en producción. |
| **`ci/cd/`** | Contiene las configuraciones y scripts para integración continua (CI) y despliegue continuo (CD) con GitLab CI. |
| **`frontend/`** | Contiene el código del front-end del proyecto, con configuraciones de Webpack y dependencias. |
| **`models/`** | Almacena los modelos entrenados y sus hiperparámetros de entrenamiento. |

---

## Preparación Paso a Paso (Instalación y Despliegue)

Sigue esta secuencia en orden para dejar el Agente A2A funcionando:

### Paso 1: Obtener el código de la rama limpia
Clona el repositorio en tu computadora y ubícate en la rama de implementación:
```bash
git clone <URL_DEL_REPOSITORIO>
cd mcp_server
git checkout A2A-para-implementacion
```

### Paso 2: Preparar los condimentos (Variables de entorno)
Copia la plantilla `.env.example` para crear tu archivo `.env` local y ajusta las URLs o credenciales según tu entorno:
```bash
cp .env.example .env
```
*(En PowerShell de Windows puedes usar: `Copy-Item .env.example .env`)*.

### Paso 3: Encender el horno (Levantar contenedores con Docker)
Construye las imágenes y levanta los servicios en segundo plano usando `docker-compose.yml`:
```bash
docker compose up -d --build
```

### Paso 4: Verificar que el platillo esté listo (Estado de servicios)
Comprueba que los contenedores estén activos y sin errores en los logs:
```bash
docker compose ps
docker compose logs -f
```
Si prefieres correr el agente de forma local sin contenedor para depurar código:
```bash
python -m venv .venv
# Windows (PowerShell): .\.venv\Scripts\Activate.ps1
# Linux / macOS:        source .venv/bin/activate
pip install -r requirements.txt
uvicorn src.main:app --host 0.0.0.0 --port 8000
```

---

## Control de Calidad (Guía de Pruebas)

Para comprobar que cada capa del Agente A2A responde correctamente antes de presentar o integrar, ejecuta estas verificaciones en orden. *(Para ver el detalle técnico de cada caso de prueba, consulta [`GUIA_PRUEBAS.md`](GUIA_PRUEBAS.md)).*

### 1. Preparar llaves y tokens de prueba
Genera las llaves criptográficas y el token de autenticación A2A:
```bash
python scripts/generate_test_keys.py
python scripts/generate_a2a_token.py
```

### 2. Ejecutar la batería automática de QA
* **En Windows (PowerShell):**
  ```powershell
  .\scripts\ejecutar_qa.ps1
  ```
* **En Linux / macOS / Git Bash:**
  ```bash
  bash scripts/probar_agente.sh
  ```

### 3. Probar cada capa por separado con `pytest`
Si necesitas revisar un componente específico, ejecuta su archivo correspondiente:

| Qué se prueba | Archivo en `tests/` | Qué garantiza |
| :--- | :--- | :--- |
| **Conectividad** | `tests/test_conectividad.py` | Que el agente responda y enlace con los servicios internos. |
| **Rutas seguras** | `tests/test_rutas_seguras.py` | Que se bloqueen intentos de *path traversal* o lectura fuera de directorio. |
| **Seguridad y DPoP** | `tests/test_seguridad.py` | Que se rechacen tokens inválidos o peticiones sin firma DPoP correcta. |
| **Seguridad del LLM** | `tests/test_agente_llm_security.py` | Que el modelo no ejecute instrucciones maliciosas ni consultas destructivas. |
| **Formato de respuesta** | `tests/test_agente_respuesta.py` | Que el orquestador entregue salidas limpias y estructuradas. |
| **Flujo completo (E2E)** | `tests/test_integracion_e2e.py` | Que toda la cadena (Cliente → A2A → OAuth/DPoP → Herramientas) funcione de punta a punta. |

Comando para correr toda la suite:
```bash
pytest tests/ -v
```

### 4. Prueba de degustación final (Flujo real E2E)
Con los contenedores arriba, lanza una consulta de extremo a extremo contra el agente:
```bash
python scripts/e2e_agente.py
```
