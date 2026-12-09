# 5. Despliegue y Orquestación en Contenedores (Docker)

Dado que el proyecto está pensado para ejecutarse en contenedores, no necesitas instalar manualmente entornos virtuales ni dependencias sueltas en el equipo anfitrión. El servidor MCP, sus librerías y las conexiones de soporte corren en un entorno aislado, reproducible y fácil de levantar en distintos equipos o entornos.

---

## 1. Estructura de Despliegue (`docker-compose.yml`)

El archivo de orquestación ubicado en `deployment/compose/docker-compose.yml` (junto con el archivo `docker-compose.yml` en la raíz del proyecto) define cómo se construye y ejecuta el servicio `mcp-server`, las variables de entorno inyectadas y las redes a las que se conecta.

### Fragmento clave del servicio `mcp-server`

```yaml
mcp-server:
  build:
    context: ../..
    dockerfile: deployment/docker/Dockerfile.mcp
  container_name: mcp-server
  ports:
    - "8000:8000"
  environment:
    - MCP_HOST=0.0.0.0
    - MCP_PORT=8000
    - S3_ENDPOINT=http://rustfs:9000
    - S3_ACCESS_KEY=mcp-reader-user
    - S3_SECRET_KEY=tu_clave_limitada
    - S3_BUCKET_NAME=nombre-del-bucket
    - AWS_DEFAULT_REGION=us-east-1
  networks:
    - mcp-network
    - interoperability
```

> Nota: Si tu configuración actual aún conserva variables con prefijo `MINIO_*` en tu `.env` o compose mientras terminas de unificar nombres hacia **RustFS**, asegúrate de mantener los valores de *endpoint*, *bucket*, región y credenciales de solo lectura alineados con tu servicio de almacenamiento compatible con S3.

---

## 2. Pasos para Levantar el Contenedor (Receta de Arranque)

Para construir la imagen y encender el servicio en segundo plano, sigue estos pasos desde tu terminal:

```bash
# 1. Entra a la carpeta de composición
cd deployment/compose

# 2. Construye y levanta el contenedor del servidor MCP en segundo plano
docker compose up -d --build mcp-server
```

---

## 3. Verificación del Contenedor en Ejecución

Una vez lanzado el servicio, comprueba que esté activo y respondiendo sin errores:

1. **Revisar el estado de los contenedores:**
   ```bash
   docker compose ps
   ```

2. **Revisar los registros en tiempo real para confirmar el arranque y la carga de capacidades:**
   ```bash
   docker logs -f mcp-server
   ```

3. **Comprobar que las variables de entorno del almacenamiento se cargaron dentro del contenedor:**
   ```bash
   docker exec mcp-server env | grep -E "S3_|MINIO_|MCP_|AWS_"
   ```

---

## Referencias

> Docker. (s.f.). *Docker Compose overview and compose file reference*. https://docs.docker.com/compose/

> Docker. (s.f.). *Dockerfile reference*. https://docs.docker.com/engine/reference/builder/

> RustFS. (s.f.). *RustFS Documentation: High-performance S3-compatible object storage engine in Rust*. https://github.com/rustfs/docs.rustfs.com