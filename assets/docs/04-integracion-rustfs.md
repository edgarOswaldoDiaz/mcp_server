# 4. Integración con RustFS

Este documento explica cómo el servidor MCP se conecta con **RustFS** como almacenamiento de objetos compatible con S3 para guardar, localizar y consultar archivos estructurados y geoespaciales de forma rápida, ordenada y segura.

---

## ¿Por qué utilizar RustFS en este proyecto?

Al trabajar con datos reales y flujos apoyados en inteligencia artificial, se necesita un almacenamiento de objetos que sea ágil, compatible con el ecosistema S3 y fácil de mantener en entornos locales, en contenedores o en infraestructura propia.

Adoptar **RustFS** permite:
* **Compatibilidad con la interfaz S3:** Facilita integrar clientes, políticas de acceso y operaciones estándar sobre *buckets* y objetos sin reinventar el protocolo de almacenamiento.
* **Alto rendimiento y bajo consumo:** Aprovecha las ventajas de Rust para manejar lectura y transferencia de archivos con eficiencia en entornos exigentes.
* **Separación clara entre datos y lógica:** El servidor MCP y los servicios de consulta interactúan con el almacenamiento a través de una capa dedicada, evitando que las herramientas expongan rutas internas o credenciales sensibles directamente.

---

## ¿Cómo encaja RustFS con el servidor MCP?

El flujo general entre los componentes del proyecto y el almacenamiento funciona de la siguiente manera:

1. **Identificación del recurso o conjunto de datos:** El cliente o agente solicita listar archivos disponibles, inspeccionar una estructura o consultar información específica.
2. **Resolución de clave y permisos:** La capa de servicios (`src/mcp/services/`) construye la clave del objeto de forma segura (`object_key.py`), valida los permisos configurados y evita accesos no autorizados o uso de credenciales *root*.
3. **Lectura y procesamiento:** El servicio de almacenamiento y consulta recupera los archivos necesarios (como **JSON**, **Parquet** o **GeoParquet**) y los entrega o analiza mediante **DuckDB** para devolver una respuesta limpia al servidor MCP.

---

## Consideraciones clave al implementarlo

* **Segregación de accesos:** Utiliza credenciales acotadas (por ejemplo, de lectura o restringidas al *bucket* correspondiente) en lugar de credenciales administrativas o *root*.
* **Control de tamaño y tiempos:** Mantén activos los límites de tamaño de archivo, filas máximas y tiempo de consulta para evitar saturaciones al leer conjuntos de datos grandes.
* **Evolución del código:** En el repositorio existen servicios base (`minio_service.py` y funciones asociadas) que operan sobre el enfoque S3; al adaptar o ampliar la integración con RustFS, mantén aislada la configuración de *endpoint*, *bucket* y credenciales mediante variables de entorno y archivos en `config/` y `deployment/`.



---

## Referencias

> RustFS. (s.f.). *RustFS Documentation: High-performance S3-compatible object storage engine in Rust*. https://github.com/rustfs/docs.rustfs.com

> Amazon Web Services. (s.f.). *Amazon Simple Storage Service (S3) Documentation*. https://docs.aws.amazon.com/s3/

> DuckDB Foundation. (s.f.). *DuckDB Extensions and Object Storage Overview*. https://duckdb.org/docs/stable/extensions/overview