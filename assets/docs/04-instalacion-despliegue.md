# 4. Instalación y Despliegue

Sigue esta secuencia en orden para dejar el **Agente A2A** funcionando:

## Paso 1: Obtener el código de la rama limpia

Clona el repositorio en tu computadora y ubícate en la rama de implementación:

```bash
git clone <URL_DEL_REPOSITORIO>
cd mcp_server
git checkout A2A-para-implementacion
```

## Paso 2: Variables de entorno

Copia la plantilla [`.env.example`](../../.env.example) para crear tu archivo `.env` local y ajusta las URLs o credenciales según tu entorno:

```bash
cp .env.example .env
```

*(En PowerShell de Windows puedes usar: `Copy-Item .env.example .env`)*.

## Paso 3: Levantar contenedores con Docker

Construye las imágenes y levanta los servicios en segundo plano usando [`docker-compose.yml`](../../docker-compose.yml):

```bash
docker compose up -d --build
```

## Paso 4: Estado de servicios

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

## Referencias

* Orquestación de contenedores: [`docker-compose.yml`](../../docker-compose.yml)
* Definición de imagen Docker: [`Dockerfile`](../../Dockerfile)
* Plantilla de variables de entorno: [`.env.example`](../../.env.example)
* Documentación oficial de Docker Compose: https://docs.docker.com/compose/

---

[Volver al inicio](../../README.md) | [Anterior: Estructura del Repositorio](03-estructura-repositorio.md) | [Siguiente: Guía de Pruebas](05-guia-pruebas.md)
