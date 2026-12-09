# 1. Visión General del Proyecto

## ¿Qué es el Model Context Protocol (MCP)?

El **Model Context Protocol (MCP)** es un estándar abierto que permite conectar modelos y agentes de inteligencia artificial con fuentes de datos, servicios externos y herramientas locales de forma estructurada, segura y trazable.

En lugar de construir conexiones distintas y difíciles de mantener para cada modelo o herramienta, MCP define un lenguaje común para descubrir capacidades, enviar solicitudes y recibir respuestas verificables. En este proyecto, el servidor se construye en Python utilizando **FastMCP**, comunicación **JSON-RPC 2.0** y transporte **SSE**, listo para operar de forma desacoplada dentro de contenedores.

---

## Propósito y alcance del servidor

Este proyecto funciona como una base modular y lista para integrarse en entornos reales, pensada para que cualquier equipo o proyecto pueda adoptar el servidor, entender qué resuelve y escalar sus capacidades sin reescribir todo desde cero.

El objetivo principal es separar claramente:
* **La lógica de coordinación y herramientas del servidor MCP** (`src/mcp/server/` y `src/mcp/services/`).
* **El control de acceso y seguridad de las peticiones** (`src/mcp/auth/` con validación de alcances y autenticación OAuth 2.0 + DPoP).
* **El acceso a datos y archivos estructurados/geoespaciales** (integración de almacenamiento de objetos y consulta de formatos **JSON**, **Parquet** y **GeoParquet**).
* **La ejecución y validación en entornos aislados** (despliegue con **Docker / Docker Compose** y suites de pruebas con **Pytest**).

---

## ¿Qué proporciona actualmente el proyecto?

A nivel funcional y técnico, el servidor ofrece los siguientes bloques principales:

* **Cálculos e información del sistema:** Herramientas de diagnóstico, consulta de estado del entorno y operaciones de cómputo para validar respuestas rápidas y trazables del servidor.
* **Almacenamiento de objetos y consulta de datos (RustFS / S3):** Conectores y servicios orientados a la gestión segura de archivos y a la consulta/extracción de datos en formatos **JSON**, **Parquet** y **GeoParquet**, avanzando desde la base compatible con S3/MinIO hacia la integración con **RustFS**.
* **Seguridad y control de acceso:** Validación de permisos por alcances (*scopes*) en herramientas sensibles, segregación de accesos evitando el uso de credenciales *root* y soporte para autenticación **OAuth 2.0 con DPoP** (vinculación criptográfica del token a la llave del cliente).
* **Base lista para pruebas y contenedores:** Estructura preparada con **Docker**, **Docker Compose** y pruebas unitarias y de integración (**Pytest**) para verificar herramientas, autenticación y flujos antes de integrar nuevos componentes o agentes externos (como esquemas **A2A**).

---

## ¿Cómo se conecta con el resto de la documentación?

Este documento presenta el panorama general y el porqué técnico del sistema. Si deseas implementarlo o adaptarlo a tu entorno, puedes continuar con:

* **Estructura del Repositorio** (`02-estructura-repositorio.md`) para ubicar cada carpeta y módulo en el código.
* **Capacidades MCP Implementadas** (`03-capacidades-mcp.md`) para ver el detalle de las herramientas y servicios disponibles.
* **Integración con RustFS** (`04-integracion-rustfs.md`) para revisar la gestión de archivos y almacenamiento.
* **Despliegue y Orquestación en Contenedores** (`05-despliegue-contenedores.md`) y **Pruebas Automatizadas** (`07-pruebas-automatizadas.md`) para levantarlo y probarlo paso a paso.

---

## Referencias

> Gutowska, A. (2026). *¿Qué es el Protocolo de contexto del modelo (MCP)?* IBM. https://www.ibm.com/mx-es/think/topics/model-context-protocol

> Model Context Protocol. (s.f.). *What is the Model Context Protocol (MCP)?* https://modelcontextprotocol.io/docs/getting-started/intro

> Daniel, F., & Fett, D. (2023). *RFC 9449: OAuth 2.0 Demonstrating Proof-of-Possession (DPoP)*. RFC Editor. https://www.rfc-editor.org/info/rfc9449/

> RustFS. (s.f.). *RustFS Documentation: High-performance S3-compatible object storage engine in Rust*. https://github.com/rustfs/docs.rustfs.com