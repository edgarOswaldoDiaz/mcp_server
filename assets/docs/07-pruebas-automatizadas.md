# 7. Pruebas Automatizadas (Pytest en Contenedor)

Este documento describe la ejecución de las pruebas unitarias y de integración del **Servidor MCP** ejecutadas de forma aislada mediante un contenedor Docker dedicado, para validar que los servicios, la seguridad y el transporte respondan correctamente antes de integrar cambios.

---

## 1. Ejecución de la Suite de Pruebas

Para validar el funcionamiento del servidor y sus servicios (cálculo, estado del sistema y almacenamiento compatible con S3 / **RustFS**), ejecuta el contenedor de pruebas desde la carpeta de composición:

```bash
# Navegar a la carpeta de despliegue
cd deployment/compose

# Ejecutar la suite completa en contenedor aislado
docker compose --profile test run --rm integration-tests
```

---

## 2. Tipos de Pruebas Incluidas

* **Pruebas Unitarias (`tests/unit`):** Validan la lógica interna de los servicios, las reglas de validación, la autenticación/DPoP y la correcta inicialización del cliente de almacenamiento.
* **Pruebas de Integración (`tests/integration`):** Comprueban que el transporte MCP (HTTP/SSE), el control de acceso y las herramientas registradas respondan conforme a lo esperado.

---

## 3. Verificación de Invocación desde Contenedor

Puedes verificar que el entorno y el módulo de servicio de almacenamiento se importan y responden correctamente dentro del contenedor activo:

```bash
docker exec -it mcp-server python3 -c "from src.mcp.services.minio_service import MinIOService; print('Servicios listos')"
```



---

## Referencias

> pytest. (s.f.). *pytest documentation: How to invoke pytest*. https://docs.pytest.org/en/stable/how-to/usage.html

> Docker. (s.f.). *Docker Compose profiles documentation*. https://docs.docker.com/compose/how-multiple-compose-files/profiles/