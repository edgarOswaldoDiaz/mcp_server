# 1. Visión General del Proyecto

## ¿Qué es el Agente A2A (Agent-to-Agent)?

El enfoque **Agent-to-Agent (A2A)** define un esquema estructurado de interoperabilidad que permite que agentes de inteligencia artificial reciban solicitudes, razonen sobre una tarea y colaboren de forma controlada con otros servicios y servidores de herramientas, como un **Servidor MCP (Model Context Protocol)**.

En lugar de exponer directamente los datos internos o conectar modelos de lenguaje sin filtros ni trazabilidad, el Agente A2A actúa como una capa inteligente de entrada y validación. En este proyecto, el agente se construye en Python con **FastAPI**, ejecuta inferencia local mediante **Ollama (`Llama 3.2`)** y firma cada comunicación saliente con **OAuth 2.0 + DPoP**, operando de manera desacoplada dentro de contenedores Docker.

---

## Propósito y alcance del agente

Este proyecto funciona como una base modular, privada y reproducible para integrar procesamiento en lenguaje natural con fuentes de datos reales, pensada para que cualquier integrante o proyecto pueda levantarlo, entender cómo protege cada capa y ampliar sus capacidades sin reescribir la arquitectura desde cero.

El objetivo principal es separar claramente:

* **La recepción de solicitudes y orquestación del flujo** (`src/main.py`, `src/orchestrator.py` y `src/schemas.py`).
* **El razonamiento en lenguaje natural de forma local** (`src/agente_llm.py` conectado a Ollama con `Llama 3.2`, sin enviar datos hacia APIs externas en la nube).
* **El control de seguridad y autenticación criptográfica** (`src/dpop_auth.py` con OAuth 2.0 + DPoP mediante llaves efímeras ECDSA P-256, validación de rutas y bloqueo de instrucciones destructivas).
* **La comunicación con herramientas remotas y despliegue aislado** (`src/mcp_service.py` hacia el Servidor MCP, contenedores Docker con privilegios restringidos y suites de prueba con `Pytest`).

---

## ¿Qué proporciona actualmente el proyecto?

A nivel funcional y técnico, el Agente A2A ofrece los siguientes bloques principales:

* **Interpretación local en lenguaje natural:** Procesamiento de consultas mediante **Ollama (`Llama 3.2`)**, permitiendo traducir peticiones del usuario en acciones estructuradas manteniendo total privacidad sobre los datos.
* **Validación multicapa y prevención de riesgos:** Verificación estricta de esquemas de entrada, bloqueo de intentos de *path traversal* sobre rutas de archivos y rechazo temprano de consultas destructivas antes de que alcancen los servicios de datos.
* **Autenticación criptográfica (OAuth 2.0 + DPoP):** Generación de pruebas de posesión de llave por cada petición hacia el Servidor MCP, impidiendo que un token interceptado pueda ser reutilizado por terceros.
* **Base lista para contenedores y verificación continua:** Entorno configurado con `Dockerfile`, `docker-compose.yml`, scripts de automatización (`scripts/`) y baterías de pruebas unitarias, de seguridad e integración extremo a extremo (`tests/` con `Pytest`).

---

## ¿Cómo se conecta con el resto de la documentación?

Este documento presenta el panorama general y el porqué técnico del sistema. Si deseas implementarlo o adaptarlo a tu entorno, puedes continuar en orden con los siguientes apartados:

* **[Requisitos Previos](02-requisitos-previos.md)** para revisar las herramientas, versiones de software y modelos locales necesarios antes de iniciar.
* **[Estructura del Repositorio](03-estructura-repositorio.md)** para ubicar cada una de las 12 carpetas estándar y los módulos del código fuente.
* **[Instalación y Despliegue](04-instalacion-despliegue.md)** para configurar variables de entorno y levantar los servicios en Docker o en ejecución local.
* **[Guía de Pruebas](05-guia-pruebas.md)** para generar llaves y tokens de prueba y validar conectividad, seguridad, LLM y flujo completo (E2E).

---

## Referencias

* Daniel, F., & Fett, D. (2023). *RFC 9449: OAuth 2.0 Demonstrating Proof-of-Possession (DPoP)*. RFC Editor. https://www.rfc-editor.org/info/rfc9449/
* FastAPI. (s.f.). *FastAPI Framework Documentation*. https://fastapi.tiangolo.com/
* Model Context Protocol. (s.f.). *What is the Model Context Protocol (MCP)?* https://modelcontextprotocol.io/docs/getting-started/intro
* Ollama. (s.f.). *Ollama Documentation: Run large language models locally*. https://ollama.com/

---

[Volver al inicio](../../README.md) | [Siguiente: Requisitos Previos](02-requisitos-previos.md)
