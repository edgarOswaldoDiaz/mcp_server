# 5. Guía de Pruebas

Para comprobar que cada capa del **Agente A2A** responde correctamente antes de presentar o integrar, ejecuta estas verificaciones en orden. *(Para consultar el detalle técnico de cada caso de prueba, revisa [`GUIA_PRUEBAS.md`](../../GUIA_PRUEBAS.md)).*

## 1. Preparar llaves y tokens de prueba

Genera las llaves criptográficas y el token de autenticación A2A desde la carpeta `scripts/`:

```bash
python scripts/generate_test_keys.py
python scripts/generate_a2a_token.py
```

## 2. Ejecutar la batería automática de QA

* **En Windows (PowerShell):**
  ```powershell
  .\scripts\ejecutar_qa.ps1
  ```
* **En Linux / macOS / Git Bash:**
  ```bash
  bash scripts/probar_agente.sh
  ```

## 3. Probar cada capa por separado con `pytest`

Si necesitas revisar un componente específico, ejecuta su archivo correspondiente dentro de `tests/`:

| Qué se prueba | Archivo en `tests/` | Qué garantiza |
| :--- | :--- | :--- |
| **Conectividad** | [`tests/test_conectividad.py`](../../tests/test_conectividad.py) | Que el agente responda y enlace con los servicios internos. |
| **Rutas seguras** | [`tests/test_rutas_seguras.py`](../../tests/test_rutas_seguras.py) | Que se bloqueen intentos de *path traversal* o lectura fuera de directorio. |
| **Seguridad y DPoP** | [`tests/test_seguridad.py`](../../tests/test_seguridad.py) | Que se rechacen tokens inválidos o peticiones sin firma DPoP correcta. |
| **Seguridad del LLM** | [`tests/test_agente_llm_security.py`](../../tests/test_agente_llm_security.py) | Que el modelo no ejecute instrucciones maliciosas ni consultas destructivas. |
| **Formato de respuesta** | [`tests/test_agente_respuesta.py`](../../tests/test_agente_respuesta.py) | Que el orquestador entregue salidas limpias y estructuradas. |
| **Flujo completo (E2E)** | [`tests/test_integracion_e2e.py`](../../tests/test_integracion_e2e.py) | Que toda la cadena (Cliente -> A2A -> OAuth/DPoP -> Herramientas) funcione de punta a punta. |

Comando para ejecutar toda la suite de pruebas:

```bash
pytest tests/ -v
```

## 4. Flujo real E2E

Con los contenedores activos, lanza una consulta de extremo a extremo contra el agente:

```bash
python scripts/e2e_agente.py
```

---

## Referencias

* Guía detallada de criterios de prueba: [`GUIA_PRUEBAS.md`](../../GUIA_PRUEBAS.md)
* Scripts de automatización y generación de credenciales: [`scripts/`](../../scripts/)
* Suite completa de pruebas unitarias e integración: [`tests/`](../../tests/)
* Documentación oficial de Pytest: https://docs.pytest.org/

---

[Volver al inicio](../../README.md) | [Anterior: Instalación y Despliegue](04-instalacion-despliegue.md)
