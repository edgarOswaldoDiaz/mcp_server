# 2. Requisitos Previos

Antes de empezar a preparar el entorno, asegúrate de tener en tu equipo:

1. **Git** para clonar el repositorio y cambiar a la rama `A2A-para-implementacion`.
2. **Docker y Docker Compose** instalados y en ejecución.
3. **Python 3.11 o superior** (para generar llaves, tokens y correr pruebas locales).
4. **Ollama** instalado con el modelo `llama3.2` descargado:
   ```bash
   ollama pull llama3.2
   ```
5. **Archivo de configuración `.env`** (se prepara en [Instalación y Despliegue](04-instalacion-despliegue.md) a partir de [`.env.example`](../../.env.example)).

---

## Referencias

* Plantilla de variables de entorno: [`.env.example`](../../.env.example)
* Dependencias de Python: [`requirements.txt`](../../requirements.txt)
* Documentación oficial de Ollama: https://ollama.com/library/llama3.2
* Documentación oficial de Docker Compose: https://docs.docker.com/compose/

---

[Volver al inicio](../../README.md) | [Anterior: Visión General del Proyecto](01-vision-general.md) | [Siguiente: Estructura del Repositorio](03-estructura-repositorio.md)
