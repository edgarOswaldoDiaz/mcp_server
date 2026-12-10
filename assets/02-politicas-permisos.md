# 2. Políticas y Control de Permisos en RustFS

Este documento explica cómo se definen y aplican las reglas de acceso en **RustFS** para proteger la información almacenada, evitar el uso de credenciales administrativas en las operaciones diarias y garantizar que cada servicio o usuario acceda únicamente a los datos que le corresponden.

---

## ¿Por qué separar permisos mediante políticas?

Cuando un servicio o agente de inteligencia artificial necesita consultar archivos, otorgarle acceso total al almacenamiento representa un riesgo innecesario: un error de configuración o una consulta mal formada podría alterar, borrar o exponer información que no debería tocarse.

Para evitarlo, este proyecto aplica el **principio de mínimo privilegio** mediante políticas compatibles con el estándar **S3** alojadas en la carpeta `rustfs/politicas/`:

* **Segregación de funciones:** Quien solo necesita leer archivos no tiene permisos para borrar ni sobrescribir datos.
* **Protección de información sensible:** Los espacios con datos confidenciales cuentan con reglas explícitas que bloquean accesos generales no autorizados.
* **Trazabilidad y orden:** Cada cliente o servicio utiliza credenciales propias vinculadas a una política específica en lugar de compartir llaves raíz.

---

## Políticas incluidas en el repositorio

Dentro de `rustfs/politicas/` se definen dos plantillas base listas para adaptarse a distintos niveles de acceso:

### 1. Política de lectura controlada (`politica-lector.json`)
Está pensada para servicios consumidores (como el **Servidor MCP** o procesos de consulta) que únicamente requieren listar el contenido de un *bucket* y leer objetos específicos sin capacidad de modificar ni eliminar archivos.

* **Acciones permitidas habituales:** Listar objetos del *bucket* (`s3:ListBucket`) y descargar o leer archivos (`s3:GetObject`).
* **Uso recomendado:** Conectar herramientas de análisis o agentes que consultan información ya publicada.

### 2. Política de acceso confidencial (`politica-confidencial.json`)
Define restricciones más estrictas para espacios que resguardan información reservada o sensible, asegurando que solo credenciales explícitamente autorizadas puedan interactuar con ese *bucket*.

* **Alcance acotado:** Limita las operaciones exclusivamente al *bucket* designado para datos confidenciales, impidiendo movimientos hacia otros contenedores del almacenamiento.
* **Uso recomendado:** Entornos donde coexisten datos públicos o de prueba junto con información protegida que requiere aislamiento.

---

## Cómo aplicar las políticas paso a paso 
Para configurar el control de acceso sobre una instancia limpia de **RustFS**, sigue esta secuencia ordenada:

### Paso 1: Crear los espacios de almacenamiento (*buckets*)
1. Ingresa a la consola web de RustFS con las credenciales administrativas iniciales o utiliza un cliente compatible con S3.
2. Crea los *buckets* requeridos por el proyecto (por ejemplo, el espacio destinado a datos generales y el espacio para `datos-confidenciales`).

### Paso 2: Registrar las políticas en RustFS
1. Dirígete a la sección de administración de políticas (*Policies*) dentro de la consola o mediante la herramienta CLI compatible con S3.
2. Crea una nueva política tomando como base el contenido de `rustfs/politicas/politica-lector.json` y guárdala con un nombre descriptivo (por ejemplo, `politica-lector`).
3. Repite el proceso con `rustfs/politicas/politica-confidencial.json` para registrar la regla de acceso restringido.

### Paso 3: Crear usuarios operativos y vincular su política
1. Crea un usuario dedicado para el servicio que consumirá los datos (por ejemplo, `mcp-reader-user`).
2. Asigna únicamente la política correspondiente (`politica-lector` o `politica-confidencial`) y genera su par de llaves de acceso (*Access Key* y *Secret Key*).
3. Guarda esas llaves en las variables de entorno del servicio consumidor (`S3_ACCESS_KEY` y `S3_SECRET_KEY`), dejando de lado las credenciales administrativas iniciales.

> **Buenas prácticas de seguridad:** Nunca utilices las credenciales *root* de arranque dentro de aplicaciones, contenedores de consulta ni repositorios de código. Si una llave operativa llega a comprometerse, podrás revocarla o rotarla sin afectar la administración del servidor.

---

## Verificación de permisos aplicados

Una vez vinculadas las políticas, comprueba que las restricciones funcionen en la práctica:

* **Prueba positiva:** Verifica que el usuario con `politica-lector` pueda listar y leer los archivos del *bucket* permitido.
* **Prueba negativa (bloqueo esperado):** Intenta subir o eliminar un archivo utilizando las mismas credenciales de solo lectura; el sistema debe rechazar la operación con un error de acceso denegado (`AccessDenied`).


---

## Referencias

> RustFS. (s.f.). *RustFS Documentation: Identity and Access Management (IAM) and Bucket Policies*. https://github.com/rustfs/docs.rustfs.com

> Amazon Web Services. (s.f.). *Amazon Simple Storage Service (S3) User Guide: Identity and access management in Amazon S3*. https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-access-control.html

> National Institute of Standards and Technology (NIST). (s.f.). *Principle of Least Privilege (AC-6)*. https://csrc.nist.gov/glossary/term/least_privilege