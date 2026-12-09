# 8. Despliegue con Docker y CI/CD

Este documento describe cómo se empaqueta el **Servidor MCP**, cómo se conecta con otros servicios en red y cómo se automatiza su revisión y construcción mediante un flujo de integración continua (**CI/CD**) para llevar cambios a operación con mayor orden y confianza.

---

## 1. Empaquetado de Contenedores (`Dockerfile.mcp`)

Piensa en un contenedor como una **caja cerrada y lista para usarse** que lleva adentro el servidor MCP y todo lo que necesita para funcionar. En lugar de configurar manualmente Python, librerías y variables en cada máquina donde se instale el proyecto, el archivo `deployment/docker/Dockerfile.mcp` arma esa caja de forma repetible.

En términos sencillos, este empaquetado hace lo siguiente:
* **Prepara el entorno base:** Parte de una imagen base de Python con lo necesario para ejecutar el servidor sin depender de cómo esté configurada la computadora o el servidor anfitrión.
* **Instala las dependencias del proyecto:** Carga las librerías requeridas para el servidor MCP, el acceso a almacenamiento compatible con S3 (**RustFS**) y el manejo de datos (como `boto3`, `pandas` y `geopandas`).
* **Expone el punto de servicio:** Deja el servidor FastMCP escuchando en el puerto `8000` dentro del contenedor para recibir solicitudes de forma ordenada.

> **Ejemplo práctico:** Si un equipo levanta el proyecto en una máquina de pruebas y luego lo mueve a otro entorno, el contenedor mantiene el mismo entorno de ejecución, reduciendo los errores típicos de *"en mi equipo sí funcionaba"*.

---

## 2. Red Externa e Interoperabilidad

Para que el servidor MCP pueda comunicarse con otros contenedores independientes —como un **Agente de Inteligencia Artificial (A2A)**— sin mezclar redes internas distintas, ambos servicios se conectan a una red compartida creada en el equipo anfitrión:

```bash
# Crear la red compartida en el host
docker network create mcp-interop-network

# Desplegar el servicio en segundo plano
cd deployment/compose
docker compose up -d --build mcp-server
```

> **[ESPACIO PARA CAPTURA DE PRUEBA]**  
> *Coloca aquí una captura de pantalla mostrando la red creada o el despliegue exitoso del contenedor en segundo plano.*

---

## 3. Pipeline CI/CD en GitLab (`.gitlab-ci.yml`)

Un **pipeline de CI/CD** es una secuencia automática de pasos que se ejecuta cuando se suben cambios al repositorio. Su función es atrapar errores temprano y preparar la versión lista para desplegar sin depender de pasos manuales olvidados.

En `.gitlab-ci.yml`, el flujo automatiza estas etapas:

* **Linting:** Revisa el estilo, formato y sintaxis básica del código Python para mantenerlo limpio y legible.
* **Testing:** Construye el entorno de pruebas (`Dockerfile.tests`) y ejecuta `pytest` de forma aislada para comprobar que las herramientas, la lógica y la seguridad respondan bien.
* **Build:** Genera la imagen del servidor (`Dockerfile.mcp`) lista para su distribución o despliegue en el entorno correspondiente.

---

## Referencias

> Docker. (s.f.). *Overview of Docker CI/CD and automated builds*. https://docs.docker.com/build/ci/

> GitLab. (s.f.). *GitLab CI/CD YAML syntax reference*. https://docs.gitlab.com/ci/yaml/

> Docker. (s.f.). *Networking with standalone containers and user-defined networks*. https://docs.docker.com/network/