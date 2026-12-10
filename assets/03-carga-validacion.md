# 3. Carga y Validación de Datos en RustFS

Este documento describe cómo poblar los espacios de almacenamiento (*buckets*) de **RustFS** con archivos de prueba y cómo comprobar mediante scripts automatizados que los permisos de lectura, escritura y restricción funcionen correctamente antes de conectar el almacenamiento con otros servicios.

---

## Propósito de la validación práctica

Antes de integrar el almacenamiento con un servidor o con agentes de inteligencia artificial, es fundamental comprobar dos cosas en un entorno controlado:

1. **Disponibilidad real de los datos:** Confirmar que los archivos estructurados (como `.json`, `.parquet` o `.geoparquet`) se suben, se listan y se descargan sin pérdida ni errores de formato.
2. **Cumplimiento efectivo de las reglas de acceso:** Verificar en la práctica que las credenciales de lectura puedan consultar la información autorizada y que cualquier intento de escritura, borrado o acceso fuera de alcance sea bloqueado por el sistema.

---

## Scripts de apoyo incluidos en el repositorio

Dentro de la carpeta `rustfs/` se encuentran dos scripts en Python diseñados para ejecutar estas pruebas de forma repetible:

* **`cargar_datos.py`:** Se encarga de verificar o crear los *buckets* requeridos y depositar en ellos los conjuntos de datos de ejemplo para dejar el entorno listo para consultas.
* **`probar_permisos.py`:** Ejecuta una batería de comprobaciones utilizando las credenciales operativas configuradas, validando tanto las operaciones permitidas (lectura y listado) como el rechazo esperado ante acciones no autorizadas.

---

## Paso a paso para cargar y validar

Con el contenedor de **RustFS** activo y las políticas aplicadas, sigue esta secuencia desde tu terminal:

### Paso 1: Verificar la configuración de entorno
Asegúrate de estar ubicado en la carpeta `rustfs/` y de que el archivo `.env` contenga el punto de enlace activo (`S3_ENDPOINT`), los nombres de *buckets* y las credenciales correspondientes:

```bash
cd rustfs
```

### Paso 2: Ejecutar la carga inicial de archivos
Lanza el script `cargar_datos.py` para poblar el almacenamiento con los archivos base de prueba:

```bash
python cargar_datos.py
```

* **Resultado esperado:** El script confirma la conexión con el punto de enlace S3 de RustFS y muestra el registro de los objetos cargados en los *buckets* correspondientes sin errores de red ni de autenticación.

### Paso 3: Validar los permisos y restricciones de acceso
A continuación, ejecuta el script `probar_permisos.py` para comprobar el comportamiento de las políticas asignadas:

```bash
python probar_permisos.py
```

* **Resultado esperado:**
  * Las operaciones de **listado y lectura** sobre los recursos permitidos finalizan correctamente.
  * Los intentos de **escritura, eliminación o acceso a espacios restringidos** con credenciales limitadas devuelven un bloqueo explícito (`AccessDenied`), confirmando que el principio de mínimo privilegio está activo.


---

## Solución rápida de inconvenientes comunes

* **Error de conexión al punto de enlace (`EndpointConnectionError`):** Verifica con `docker compose ps` que el contenedor de RustFS esté en ejecución y que el puerto configurado en `.env` coincida con el expuesto en `docker-compose.yml`.
* **Acceso denegado durante la carga inicial (`AccessDenied`):** Confirma que `cargar_datos.py` esté utilizando credenciales con permisos de escritura para preparar los datos, mientras que `probar_permisos.py` utilice las credenciales acotadas de lectura.
* **Bucket no encontrado (`NoSuchBucket`):** Revisa que el nombre del *bucket* definido en las variables de entorno coincida exactamente con el declarado en las políticas JSON de `rustfs/politicas/`.

---

## Referencias

> RustFS. (s.f.). *RustFS Documentation: S3 API Compatibility and SDK Usage*. https://github.com/rustfs/docs.rustfs.com

> Amazon Web Services. (s.f.). *Boto3 Documentation: Amazon S3 Client Reference*. https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3.html

> Amazon Web Services. (s.f.). *Amazon Simple Storage Service (S3) User Guide: Troubleshooting Access Denied errors*. https://docs.aws.amazon.com/AmazonS3/latest/userguide/troubleshoot-403-errors.html