# 1. Configuración y Despliegue del Servicio RustFS

Este documento explica paso a paso cómo preparar las variables de entorno, levantar el contenedor de **RustFS** y comprobar que el servicio de almacenamiento compatible con S3 esté activo y listo para recibir datos.

---

## Requisitos previos del entorno

Para poner en marcha este módulo de forma aislada y reproducible sin instalar dependencias adicionales en el sistema anfitrión, únicamente se requiere:

* **Docker y Docker Compose** instalados y en ejecución.
* Acceso a la carpeta `rustfs/` del repositorio, donde se encuentran la plantilla de variables (`.env.example`) y el archivo de orquestación (`docker-compose.yml`).

---

## Preparación de variables de entorno

Antes de iniciar el contenedor, es necesario crear el archivo de configuración local `.env` a partir de la plantilla incluida en el proyecto. Esto permite definir credenciales y puertos sin exponer valores sensibles en el control de versiones.

### Paso 1: Crear el archivo `.env`
Desde la terminal, ubícate dentro de la carpeta `rustfs/` y copia la plantilla base:

```bash
cd rustfs
cp .env.example .env
```

### Paso 2: Revisar y ajustar los parámetros principales
Abre el archivo `.env` y verifica que las variables reflejen los valores que utilizarás en tu entorno:

* **Credenciales administrativas iniciales:** Usuario y contraseña raíz que RustFS utilizará únicamente en el arranque inicial para crear *buckets* y asignar políticas de menor privilegio.
* **Puertos de servicio y consola:** El puerto de la API compatible con S3 (habitualmente `9000`) y el puerto de la interfaz web de administración (habitualmente `9001` o el definido en tu archivo `docker-compose.yml`).
* **Nombre del bucket principal:** Identificador del espacio donde se alojarán los archivos de trabajo.

> **Recomendación operativa:** Evita dejar contraseñas por defecto si el entorno será compartido en red y reserva las credenciales administrativas únicamente para tareas de configuración inicial.

---

## Puesta en marcha con Docker Compose

Una vez configurado el archivo `.env`, el levantamiento del servicio se realiza en un solo paso mediante Docker Compose.

### Paso 3: Construir e iniciar el contenedor en segundo plano
Ejecuta el siguiente comando dentro de `rustfs/`:

```bash
docker compose up -d
```

Este comando descarga o prepara la imagen correspondiente, crea los volúmenes persistentes para que los archivos no se pierdan al reiniciar el contenedor y deja el servicio corriendo en segundo plano.

---

## Verificación de disponibilidad y acceso

Para confirmar que RustFS arrancó correctamente y está listo para operar, realiza estas tres comprobaciones rápidas:

1. **Verificar el estado del contenedor:**
   ```bash
   docker compose ps
   ```
   El estado del servicio debe aparecer activo (`Up` o `running`).

2. **Revisar los registros de inicio:**
   ```bash
   docker compose logs -f
   ```
   Confirma que no existan errores de permisos en volúmenes ni conflictos de puertos y que el punto de enlace S3 esté escuchando solicitudes.

3. **Comprobar acceso a la consola o punto de enlace:**
   Abre en tu navegador la dirección local configurada para la consola web (por ejemplo, `http://localhost:9001` o el puerto definido en tu `.env`) e inicia sesión con las credenciales configuradas para verificar que el panel responda correctamente.



---

## Detener o reiniciar el servicio de forma segura

Cuando necesites pausar el entorno sin perder los archivos almacenados en los volúmenes:

```bash
# Detener los contenedores conservando los datos
docker compose down
```

Si en algún momento necesitas limpiar por completo el entorno de pruebas (incluyendo volúmenes de datos), puedes utilizar `docker compose down -v`.

---

## Referencias

> RustFS. (s.f.). *RustFS Documentation: Installation and Docker Deployment*. https://github.com/rustfs/docs.rustfs.com

> Docker. (s.f.). *Docker Compose overview and environment variables*. https://docs.docker.com/compose/environment-variables/

> Amazon Web Services. (s.f.). *Amazon Simple Storage Service (S3) User Guide: Working with buckets*. https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingBucket.html