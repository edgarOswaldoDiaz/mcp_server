# Agente A2A — Puente seguro y modular entre lenguaje natural y datos reales

Permite que los usuarios y sistemas consulten información en lenguaje natural, utilicen herramientas y trabajen con datos reales bajo controles de seguridad multicapa, ejecutando el razonamiento de forma local y evitando conexiones improvisadas.

---

## Propósito del proyecto en la integración de datos

Llevar un modelo de lenguaje más allá de un chat básico y ponerlo a trabajar con información real suele encontrarse con obstáculos frecuentes: cada integración se arma por separado, existe el riesgo de exponer datos sensibles hacia servicios externos en la nube y no siempre queda claro qué consultas están permitidas o quién tiene autorización para ejecutar cada operación.

El propósito de este proyecto es ofrecer una base ordenada, privada y desacoplada para conectar solicitudes en lenguaje natural con herramientas y recursos de datos de forma confiable. De este modo, es posible avanzar en casos de uso reales, validar cada instrucción antes de ejecutarla y hacer crecer el sistema sin empezar desde cero ni depender de un bloque rígido difícil de modificar.

---

## Fundamentos de la arquitectura del sistema

Para comprenderlo, el **Agente A2A y su Orquestador** (construidos en Python con **FastAPI**) son los componentes encargados de recibir la petición, aplicar controles de seguridad de entrada y coordinar los pasos necesarios; **Ollama (`Llama 3.2`)** es el motor de lenguaje local donde se interpretan y estructuran las consultas sin que los datos salgan de la infraestructura propia; y **OAuth 2.0 + DPoP** es el mecanismo criptográfico que firma cada solicitud con llaves efímeras (ECDSA P-256) para impedir el uso indebido de tokens.

En conjunto, el **Agente A2A** actúa como la capa inteligente de interpretación y control que enlaza al usuario con las herramientas expuestas por el **Servidor MCP** y el almacenamiento aislado en **RustFS**. Al separar responsabilidades dentro de contenedores Docker con redes internas aisladas y políticas estrictas, permite que cada parte evolucione con orden y que el sistema pueda replicarse o adaptarse sin enredos.

---

## Flujo operativo de comunicación

El flujo se divide en tres etapas sencillas donde cada componente cumple un rol específico:

1. **Solicitud y validación del agente:** El usuario envía una petición en lenguaje natural acompañada de su token de acceso; el Agente A2A valida el esquema de entrada y bloquea consultas destructivas o rutas no autorizadas antes de procesarlas.
2. **Razonamiento local y firma criptográfica:** El orquestador consulta al modelo local **Ollama (`Llama 3.2`)** para interpretar la tarea y genera una prueba criptográfica **OAuth 2.0 + DPoP** vinculada a su llave privada para autenticarse ante el Servidor MCP.
3. **Coordinación, respuesta y gestión de archivos:** El Servidor MCP verifica la firma DPoP y los permisos de acceso sobre **RustFS**, recupera o gestiona la información de manera ágil y ordenada, y devuelve el resultado para que el Agente A2A entregue una respuesta clara al usuario.

---

## ¿Dónde seguir indagando si quieres implementarlo?

Si este planteamiento resulta útil para lo que deseas construir o integrar, puedes revisar cada apartado en la carpeta `assets/docs/` para profundizar con calma:

1. [Visión General del Proyecto](assets/docs/01-vision-general.md) — Contexto completo, propósito, alcance técnico y razones prácticas para adoptarlo.
2. [Requisitos Previos](assets/docs/02-requisitos-previos.md) — Herramientas, versiones de software, modelo local y archivos base necesarios antes de iniciar.
3. [Estructura del Repositorio](assets/docs/03-estructura-repositorio.md) — Organización interna del proyecto en 12 carpetas estándar y función de cada archivo.
4. [Instalación y Despliegue](assets/docs/04-instalacion-despliegue.md) — Secuencia paso a paso para clonar la rama, configurar `.env` y levantar los contenedores en Docker o en local.
5. [Guía de Pruebas](assets/docs/05-guia-pruebas.md) — Procedimiento para generar credenciales de prueba y validar conectividad, seguridad, LLM y flujo completo (E2E).
