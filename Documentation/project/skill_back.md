# Skill Backend - Reservent Quality Review

## 1. Objetivo

Esta skill define un procedimiento de revisión técnica para evaluar la calidad del backend de Reservent. Su propósito es verificar que el backend cumpla buenas prácticas de desarrollo en Python, FastAPI, SQLAlchemy y PostgreSQL, con énfasis en arquitectura, seguridad, validaciones, pruebas unitarias, análisis estático y mantenibilidad.

La skill fue construida para ser aplicada como una revisión reproducible del repositorio backend. No reemplaza los linters ni las pruebas automatizadas; los complementa con criterios de arquitectura y diseño que no siempre pueden ser validados por una herramienta automática.

## 2. Alcance

La revisión cubre el repositorio `project-backend` y los siguientes aspectos:

| Área | Alcance de revisión |
|---|---|
| Arquitectura | Separación entre entrada HTTP, validaciones, modelos, seguridad, dependencias y pruebas. |
| Buenas prácticas Python | Código legible, imports ordenados, funciones pequeñas, nombres descriptivos y manejo claro de errores. |
| FastAPI | Uso de routers, dependencias, response models, status codes y validación de entrada. |
| SQLAlchemy | Modelos separados, relaciones explícitas y lógica de persistencia aislada de pruebas unitarias. |
| Seguridad | Hash de contraseñas, JWT, control de permisos y no exposición de secretos. |
| Testing | Pruebas unitarias rápidas, independientes, repetibles y sin acceso a base de datos. |
| Calidad estática | Ruff para detectar errores, problemas de estilo, imports y formato. |
| Documentación técnica | Comandos de ejecución, dependencias y evidencia de cumplimiento. |

## 3. Stack evaluado

| Tecnología | Uso dentro del backend |
|---|---|
| Python 3.11+ | Lenguaje principal del backend. |
| FastAPI | Framework para exponer la API HTTP. |
| SQLAlchemy ORM | Modelado de entidades y acceso a datos. |
| PostgreSQL | Base de datos principal del sistema. |
| Pydantic v2 | Validación de esquemas de entrada y respuesta. |
| bcrypt | Hash seguro de contraseñas. |
| python-jose | Generación y lectura de tokens JWT. |
| pytest | Pruebas unitarias e integración. |
| pytest-cov | Medición de coverage. |
| Ruff | Linter y formatter para Python. |
| Docker Compose | Ejecución local de PostgreSQL. |

## 4. Arquitectura revisada

El backend está organizado en módulos separados por responsabilidad:

| Ruta | Responsabilidad esperada |
|---|---|
| `app/main.py` | Crear la aplicación FastAPI, configurar CORS, registrar routers y health check. |
| `app/database.py` | Configurar conexión, sesión y creación de tablas. No debe contener reglas de negocio. |
| `app/models.py` | Definir entidades SQLAlchemy y relaciones ORM. |
| `app/schemas.py` | Definir contratos Pydantic y validaciones de entrada/salida. |
| `app/security.py` | Hash de contraseñas, verificación, creación de JWT y usuario autenticado. |
| `app/dependencies.py` | Dependencias compartidas y reglas de permisos reutilizables. |
| `app/routers/` | Endpoints HTTP agrupados por dominio funcional. |
| `tests/unit/` | Pruebas unitarias aisladas, sin endpoints ni base de datos. |
| `tests/test_flows.py` | Pruebas de flujo/integración con TestClient y SQLite en memoria. |

La arquitectura esperada separa responsabilidades de la siguiente forma:

```text
Cliente HTTP
  -> FastAPI app/main.py
  -> Routers por dominio
  -> Schemas Pydantic para validación
  -> Dependencias de seguridad/permisos
  -> Modelos SQLAlchemy
  -> Base de datos PostgreSQL
```

## 5. Principios de diseño aplicados

### 5.1 Separación de responsabilidades

Cada módulo debe tener una razón clara para existir. Los routers no deben concentrar toda la lógica si esta puede vivir en validaciones, dependencias o funciones auxiliares reutilizables.

### 5.2 Validación temprana

Las entradas del usuario deben validarse antes de ejecutar lógica de negocio. Para esto se usan modelos Pydantic como `UserRegister`, `EventCreate`, `PaymentCreate` y `ReservationCreate`.

### 5.3 Seguridad por defecto

Las contraseñas nunca deben almacenarse en texto plano. El acceso a rutas privadas debe requerir JWT válido. Las acciones sobre eventos o tickets deben validar permisos de dueño o administrador.

### 5.4 Pruebas FIRST

Las pruebas unitarias deben seguir el estándar FIRST:

| Principio | Aplicación en Reservent |
|---|---|
| Fast | Las pruebas unitarias se ejecutan en segundos. |
| Independent | Cada prueba construye sus entradas y no depende de otra prueba. |
| Repeatable | No dependen de estado externo ni base de datos. |
| Self-validating | Usan assertions claras para indicar éxito o fallo. |
| Timely | Se escriben durante la construcción/refactorización de reglas centrales. |

### 5.5 Casos límite y de borde

Las pruebas no deben limitarse a casos felices. Deben cubrir valores mínimos válidos, valores inválidos justo fuera del rango y entradas parcialmente válidas.

## 6. MUST Have

Las reglas MUST son obligatorias. Si una regla MUST falla, la skill no puede considerarse aprobada.

| ID | Regla MUST | Criterio de aceptación | Evidencia esperada |
|---|---|---|---|
| B-MUST-01 | El backend debe separar endpoints por routers. | Existen routers por dominio en `app/routers/`. | `app/routers/auth.py`, `events.py`, `reservations.py`, `tickets.py`, `notifications.py`. |
| B-MUST-02 | Los contratos de entrada/salida deben estar definidos con Pydantic. | Los payloads principales usan modelos Pydantic. | `app/schemas.py`. |
| B-MUST-03 | Las contraseñas deben almacenarse hasheadas. | Registro usa `hash_password`; login usa `verify_password`. | `app/security.py`, `app/routers/auth.py`. |
| B-MUST-04 | La autenticación debe usar tokens JWT. | Login genera token con `sub`, `email`, `role` y `exp`. | `create_access_token`. |
| B-MUST-05 | Las acciones privadas deben validar usuario autenticado. | Rutas privadas usan `get_current_user`. | Routers protegidos. |
| B-MUST-06 | Las acciones sobre eventos y tickets deben validar permisos. | Dueño o admin pueden modificar/validar; usuarios no autorizados reciben 403. | `require_event_owner`, `require_ticket_validator`. |
| B-MUST-07 | Las pruebas unitarias no deben leer ni escribir en base de datos. | `tests/unit/` no usa TestClient ni sesiones de DB. | Archivos en `tests/unit/`. |
| B-MUST-08 | Las pruebas unitarias deben incluir casos límite y de borde. | Hay parametrización y entradas válidas/ inválidas. | `pytest.mark.parametrize`. |
| B-MUST-09 | El linter debe ejecutarse sin errores. | Ruff reporta `All checks passed!`. | Captura o salida de `ruff check app tests`. |
| B-MUST-10 | El formato debe ser consistente. | Ruff format se aplica o pasa en modo check. | `ruff format app tests` o `ruff format --check app tests`. |
| B-MUST-11 | No deben subirse secretos al repositorio. | `.env` está ignorado y la configuración sensible viene de variables de entorno. | `.gitignore`, `app/database.py`, `app/security.py`. |
| B-MUST-12 | El proyecto debe poder ejecutarse desde su entorno local. | Hay comandos claros para instalar, probar y correr API. | README o documentación técnica del proyecto. |

## 7. SHOULD Have

Las reglas SHOULD son recomendadas. No bloquean automáticamente la aprobación, pero su incumplimiento debe justificarse.

| ID | Regla SHOULD | Justificación | Evidencia esperada |
|---|---|---|---|
| B-SHOULD-01 | Los nombres deben ser descriptivos. | Mejora legibilidad y mantenimiento. | Funciones como `create_reservation`, `validate_ticket`, `mask_card`. |
| B-SHOULD-02 | Las validaciones de negocio simples deben estar cerca del schema. | Reduce duplicación y errores tardíos. | Validadores en `app/schemas.py`. |
| B-SHOULD-03 | Los errores HTTP deben tener mensajes claros. | Facilita debugging y experiencia de usuario. | `HTTPException(detail=...)`. |
| B-SHOULD-04 | La lógica sensible debe probarse con unit tests. | Contraseñas, tokens, permisos, eventos y pagos son reglas centrales. | `tests/unit/`. |
| B-SHOULD-05 | Las pruebas deben usar Given/When/Then implícito. | Hace cada test más entendible. | Organización por preparación, acción y assert. |
| B-SHOULD-06 | Las pruebas deben usar parametrización para múltiples entradas. | Evita duplicación y cubre más casos. | `pytest.mark.parametrize`. |
| B-SHOULD-07 | La base de datos local debe ejecutarse con Docker Compose. | Repetibilidad del entorno. | `docker-compose.yml`. |
| B-SHOULD-08 | Las dependencias deben estar declaradas. | Permite reproducibilidad del entorno. | `requirements.txt`. |
| B-SHOULD-09 | Los reportes generados no deben versionarse. | Evita ruido en Git. | `.gitignore` con `.coverage`, `htmlcov/`, `.mail_outbox/`. |
| B-SHOULD-10 | Las reglas de concurrencia deben proteger cupos. | Evita sobreventa en reservas. | Reserva retiene cupo y pago confirma/libera. |

## 8. Checklist de ejecución de la skill

Esta sección se completa cuando la skill se aplique formalmente sobre el repositorio.

| Paso | Acción | Comando o evidencia | Estado |
|---|---|---|---|
| 1 | Instalar dependencias | `./venv/Scripts/python.exe -m pip install -r requirements.txt` | Pendiente de evidencia final |
| 2 | Ejecutar pruebas unitarias | `./venv/Scripts/python.exe -m pytest tests/unit -q` | Pendiente de evidencia final |
| 3 | Ejecutar coverage unitario | `./venv/Scripts/python.exe -m pytest tests/unit --cov=app.schemas --cov=app.security --cov=app.dependencies --cov=app.routers.reservations --cov-report=term-missing --cov-report=html` | Pendiente de evidencia final |
| 4 | Ejecutar suite completa | `./venv/Scripts/python.exe -m pytest` | Pendiente de evidencia final |
| 5 | Ejecutar Ruff check | `./venv/Scripts/python.exe -m ruff check app tests` | Pendiente de evidencia final |
| 6 | Ejecutar Ruff format check | `./venv/Scripts/python.exe -m ruff format --check app tests` | Pendiente de evidencia final |
| 7 | Revisar arquitectura | Inspección de módulos `app/` y `tests/` | Pendiente de evidencia final |
| 8 | Documentar hallazgos | Tabla de PASS / FAIL / CORRECTED | Pendiente de evidencia final |

## 9. Plantilla de resultado de ejecución

Cuando se ejecute esta skill, los resultados deben registrarse con esta tabla:

| Regla | Resultado | Evidencia | Observación |
|---|---|---|---|
| B-MUST-01 | PASS / FAIL / CORRECTED | Ruta o captura | Comentario breve |
| B-MUST-02 | PASS / FAIL / CORRECTED | Ruta o captura | Comentario breve |
| B-MUST-03 | PASS / FAIL / CORRECTED | Ruta o captura | Comentario breve |
| B-SHOULD-01 | PASS / FAIL / N/A | Ruta o captura | Comentario breve |

Estados permitidos:

| Estado | Significado |
|---|---|
| PASS | La regla se cumple sin cambios adicionales. |
| CORRECTED | La regla falló inicialmente, se corrigió y ahora cumple. |
| FAIL | La regla no cumple y requiere acción. |
| N/A | La regla no aplica al contexto evaluado. |

## 10. Evidencia esperada

Para considerar ejecutada esta skill, se deben adjuntar o referenciar evidencias como:

- Captura de `pytest tests/unit -q` con pruebas unitarias aprobadas.
- Captura de `pytest --cov` con coverage.
- Captura de `ruff check app tests` con `All checks passed!`.
- Captura de `ruff format --check app tests` o evidencia de `ruff format app tests`.
- Enlace o referencia a los archivos revisados.
- Resumen de correcciones realizadas.

## 11. Criterio de aprobación

La skill backend se considera aprobada cuando:

1. Todas las reglas MUST están en estado `PASS` o `CORRECTED`.
2. No hay reglas MUST en estado `FAIL`.
3. Las reglas SHOULD no cumplidas están justificadas.
4. Las pruebas unitarias se ejecutan sin fallos.
5. Ruff no reporta errores.
6. La arquitectura mantiene separación clara entre routers, schemas, models, security, dependencies y tests.

## 12. Conclusión esperada

Después de ejecutar esta skill, el backend debe demostrar que cumple buenas prácticas de arquitectura, seguridad, validación, pruebas y calidad estática. La revisión debe dejar evidencia de que las reglas obligatorias fueron verificadas y de que los hallazgos detectados fueron corregidos antes de la revisión final.
