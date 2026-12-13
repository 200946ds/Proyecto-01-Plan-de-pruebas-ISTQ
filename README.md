# API Segura de Gestión de Tareas - ISW UNSAAC

## Ingeniería de Software II — Universidad Nacional de San Antonio Abad del Cusco

Proyecto académico que implementa una API REST de gestión de tareas con autenticación resistente a ataques comunes, controles de seguridad alineados al SSDLC y un plan de pruebas formal basado en ISTQB.

---

## 1. Diagramas de Flujo de Autenticación y Seguridad

### A. Flujo de Autenticación con Bloqueo Progresivo y Regeneración de Sesión

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario / Atacante
    participant W as WAF / Rate Limiter
    participant API as FastAPI Backend
    participant DB as SQLite DB
    participant Log as audit.log

    U->>W: POST /auth/login {username, password}
    W->>W: Verificar bloqueo activo (IP y Usuario)
    alt Bloqueo temporal activo (3 fallos=30s, 5 fallos=180s)
        W-->>U: HTTP 429 Too Many Requests (Tiempo restante)
        W->>Log: Registro de intento en bloqueo
    else Sin bloqueo activo
        W->>API: Procesar credenciales
        API->>DB: Consultar usuario y password_hash (bcrypt)
        alt Credenciales inválidas o usuario no existe
            API->>W: Registrar intento fallido
            API->>Log: LOGIN FAIL {username, IP}
            API-->>U: HTTP 401 Unauthorized ("Credenciales incorrectas")
        else Credenciales válidas
            API->>W: Limpiar historial de fallos
            API->>API: Generar JWT con nuevo JTI (UUID) y token_version
            API->>Log: LOGIN OK {username, IP}
            API-->>U: HTTP 200 OK {access_token, role}
        end
    end
```

### B. Flujo de Restablecimiento de Contraseña y Revocación de Sesión

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario
    participant API as FastAPI Backend
    participant DB as SQLite DB
    participant Log as audit.log

    Note over U,API: 1. Solicitud de Restablecimiento
    U->>API: POST /auth/forgot-password {username}
    API->>DB: Invalidar tokens anteriores (used = 1)
    API->>API: Generar token seguro (secrets.token_urlsafe)
    API->>API: Calcular SHA-256(token)
    API->>DB: Guardar token_hash con expiración corta (15 min)
    API->>Log: PASSWORD_RESET_REQUEST {username, IP} (sin exponer token)
    API-->>U: HTTP 200 OK ("Si la cuenta existe...", reset_token)

    Note over U,API: 2. Cambio de Contraseña y Revocación
    U->>API: POST /auth/reset-password {token, new_password}
    API->>API: Validar complejidad de contraseña (regex)
    API->>DB: Buscar token_hash no usado (used = 0) y no expirado
    alt Token inválido o ya utilizado
        API-->>U: HTTP 400 Bad Request ("Token inválido o ya utilizado")
    else Token válido
        API->>API: Hashear nueva contraseña con bcrypt (12 rondas)
        API->>DB: UPDATE users SET password_hash, token_version = token_version + 1
        API->>DB: UPDATE password_reset_tokens SET used = 1
        API->>Log: PASSWORD_RESET_SUCCESS {user_id, IP} (Sesiones revocadas)
        API-->>U: HTTP 200 OK ("Contraseña restablecida. Sesiones revocadas.")
    end

    Note over U,API: 3. Intento de uso de token JWT anterior
    U->>API: GET /tasks con JWT emitido previo al cambio
    API->>DB: Verificar token_version del JWT vs BD
    API-->>U: HTTP 401 Unauthorized ("Sesión revocada debido a cambio de credenciales")
```

---

## 2. Controles de Seguridad Implementados

1. **Hash Criptográfico Lento:** bcrypt con costo adaptativo de 12 rondas de salt.
2. **Límite de Intentos y Bloqueo Temporal Progresivo:**
   - Seguimiento independiente por dirección IP y por nombre de usuario.
   - 3–4 intentos fallidos → bloqueo de 30 segundos (HTTP 429).
   - 5 o más intentos fallidos → bloqueo de 180 segundos (HTTP 429).
3. **Mensajes Genéricos Anti-Enumeración:** Respuesta homogénea 401 Unauthorized: "Credenciales incorrectas" para usuarios inexistentes y contraseñas erróneas.
4. **Regeneración de Sesión:** Cada login exitoso genera un jti = UUIDv4.
5. **Revocación de Sesión al Cambiar Contraseña:** Campo token_version por usuario; al cambiar credenciales se invalidan todos los JWT antiguos.
6. **Restablecimiento de Contraseña Resistente:**
   - Token generado con secrets.token_urlsafe(32).
   - Solo se almacena el hash SHA-256 del token.
   - Expiración de 15 minutos, un solo uso e invalidación de tokens previos.
7. **Control de Acceso Basado en Roles (RBAC):**
   - Estudiante: solo sus propias tareas.
   - Docente: visualización de todas las tareas.
   - Administrador: lectura, edición y eliminación global.
8. **Protección Anti-IDOR y Anti-SQLi:**
   - Verificación de propiedad en servidor owner_id == session.user_id).
   - Consultas parametrizadas (prepared statements).
9. **Cabeceras HTTP de Seguridad:** X-Content-Type-Options, X-Frame-Options, X-XSS-Protection, Referrer-Policy.

---

## 3. Catálogo de Endpoints

### Autenticación y Gestión de Sesión

| Método | Endpoint | Descripción | Control de Seguridad |
|--------|----------|-------------|----------------------|
| POST | /auth/register | Registro de usuario | Hash bcrypt + complejidad |
| POST | /auth/login | Inicio de sesión (JWT) | Bloqueo progresivo + JTI |
| POST | /auth/logout | Cierre de sesión | Revocación token_version + 1) |
| POST | /auth/forgot-password | Solicitud de restablecimiento | Token de un solo uso, 15 min |
| POST | /auth/reset-password | Confirmar nueva contraseña | Invalida token y sesiones previas |

### Gestión de Tareas

| Método | Endpoint | Descripción | Acceso |
|--------|----------|-------------|--------|
| POST | /tasks | Crear tarea | Requiere JWT |
| GET | /tasks | Listar tareas | RBAC |
| GET | /tasks/{id} | Detalle de tarea | Anti-IDOR |
| GET | /tasks/search?q= | Búsqueda por título | Prepared statements |
| PUT | /tasks/{id} | Actualizar tarea | Anti-IDOR |
| DELETE | /tasks/{id} | Eliminar tarea | Anti-IDOR |
| GET | / | Frontend SPA | Público |

---

## 4. Estructura del Proyecto

```text
PRACTICA-4-INGENIERIA-DE-SOFTWARE-II/
├── src/
│   └── main.py                 # API principal (FastAPI)
├── tests/
│   └── test_security.py        # Suite de 19 pruebas automatizadas
├── apps/
│   ├── app_vulnerable.py       # Versión intencionalmente vulnerable (SAST)
│   └── app_segura.py           # Versión refactorizada
├── docs/                       # Informes, capturas y diapositivas
├── reportes/                   # Reportes HTML de pytest
├── venv/                       # Entorno virtual
├── requirements.txt
└── README.md
```

---

## 5. Actividad 3 — Pruebas Unitarias (pytest)

### Objetivo
Diseñar e implementar una suite de pruebas unitarias y de seguridad sobre el módulo de autenticación y la API de tareas, incluyendo el **Problema Propuesto 01** (estructura de proyecto + pruebas del módulo login).

### Suite automatizada (19 pruebas)

```bash
python -m pytest tests/test_security.py -v
```

| Prueba | Objetivo |
|--------|----------|
| test_01 | Registro + login seguro + anti-enumeración |
| test_02 | Validación de servidor y anti-mass assignment |
| test_03 | Control de acceso anti-IDOR (403) |
| test_04 | Prevención de inyección SQL |
| test_05 | RBAC (docente y administrador) |
| test_06 | Ciclo CRUD completo + 404 |
| test_07 | Bloqueo progresivo por fuerza bruta (429) |
| test_08 | Token de reset de un solo uso |
| test_09 | Revocación de sesión al cambiar contraseña |
| test_10 | Rechazo de token JWT expirado |
| test_11test_19 | Validaciones de entrada, caracteres especiales, búsqueda segura, etc. |

**Resultado:** 19 passed.

### Ejecutar solo pruebas de login + generar reporte HTML

```bash
python -m pytest tests/test_security.py -k "test_01 or test_07 or test_08 or test_09 or test_10" -v --html=reportes/reporte_login.html --self-contained-html
```

---

## 6. Actividad 4 — Pruebas de API con Postman

### Objetivo
Verificar las operaciones CRUD de la API y los escenarios de error mediante Postman, utilizando variables de entorno y tests automáticos.

### Colección implementada
- **Registrar Estudiante** → POST /auth/register
- **Login** → POST /auth/login (guarda token)
- **Crear / Listar / Consultar / Actualizar / Eliminar Tarea**
- **Casos inválidos:** sin token (401/403), título vacío (422), ID inexistente (404)

### Configuración recomendada
- Environment: Entorno Local
- Variable: baseUrl = http://127.0.0.1:8000
- Header en solicitudes protegidas: Authorization: Bearer {{token}}

### Orden de ejecución
1. Registrar Estudiante  
2. Login  
3. Crear Tarea (guarda taskId)  
4. Resto del CRUD  
5. Casos inválidos  

---

## 7. Análisis Estático (SAST)

| Archivo | Descripción |
|---------|-------------|
| apps/app_vulnerable.py | Versión con SQL Injection, IDOR y XSS intencionales |
| apps/app_segura.py | Versión corregida (prepared statements, ownership, escape, bcrypt) |

```bash
pip install pylint bandit
bandit apps/app_vulnerable.py
bandit apps/app_segura.py
```

**Resultado en app_segura:** 0 vulnerabilidades de severidad alta/crítica.

---

## 8. Plan de Pruebas basado en ISTQB (Tarea 5.1)

Se elaboró un **Plan de Pruebas formal** alineado al estándar ISTQB Foundation Level, que documenta:

- Alcance, objetivos y elementos a probar  
- Características a probar y no a probar  
- Estrategia, niveles y tipos de prueba  
- Criterios de entrada, salida y suspensión  
- Entorno, riesgos, cronograma y métricas  
- Resumen de la suite pytest y de la colección Postman  

El documento se encuentra en:  
docs/Plan_de_Pruebas_ISTQB_API_Tareas.docx

---

## 9. Instrucciones de Ejecución

```bash
# 1. Crear y activar entorno virtual
python -m venv venv

# Windows:
.\venv\Scripts\Activate.ps1

# Linux / macOS:
source venv/bin/activate

# 2. Instalar dependencias
pip install -r requirements.txt
pip install pytest pytest-html

# 3. Iniciar servidor local
uvicorn src.main:app --reload --port 8000

# 4. Ejecutar todas las pruebas automatizadas
python -m pytest tests/test_security.py -v

# 5. Ejecutar solo pruebas de login + reporte HTML
python -m pytest tests/test_security.py -k "test_01 or test_07 or test_08 or test_09 or test_10" -v --html=reportes/reporte_login.html --self-contained-html

# 6. Análisis SAST
pip install pylint bandit
bandit apps/app_vulnerable.py
bandit apps/app_segura.py
```

### Enlaces útiles
- **Frontend Web:** http://127.0.0.1:8000  
- **Swagger UI:** http://127.0.0.1:8000/docs  
- **Demo en Render:** https://practica-4-ingenieria-de-software-ii.onrender.com  

---

## 10. Equipo

- Ninancuro Huarayo, Diego Shaid  
- Luicho Quispe, Jhoel Alex  
- Mamani Palomino, Augusto Fernando  
- Huaracallo Arenas, Lino Zeynt
- Huaman Quispe, Jose Alfredo

