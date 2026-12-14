# 🔐 API Segura de Gestión de Tareas - ISW UNSAAC

## Ingeniería de Software II — Universidad Nacional de San Antonio Abad del Cusco

Proyecto académico que implementa una API REST de gestión de tareas con autenticación resistente a ataques comunes, controles de seguridad alineados al SSDLC y un plan de pruebas formal basado en ISTQB Foundation Level.

**Tarea 5.1 - Proyecto 01**

---

## 📌 1. Descripción del Proyecto

El proyecto consiste en desarrollar una API REST para la gestión segura de tareas, utilizando **FastAPI y SQLite**. Implementa mecanismos de autenticación, autorización y protección frente a vulnerabilidades comunes en aplicaciones web.

Entre sus principales características se encuentran:

- Autenticación mediante JWT.
- Protección de contraseñas utilizando bcrypt.
- Bloqueo progresivo ante intentos fallidos de autenticación.
- Restablecimiento seguro de contraseñas.
- Revocación de sesiones anteriores.
- Control de acceso basado en roles (RBAC).
- Protección contra SQL Injection e IDOR.
- Pruebas automatizadas con pytest.
- Pruebas funcionales mediante Postman.
- Análisis estático de seguridad (SAST) con Bandit.
- Plan de pruebas basado en ISTQB Foundation Level.

---

## 🔄 2. Diagramas de Flujo de Autenticación y Seguridad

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
        W-->>U: HTTP 429 Too Many Requests
        W->>Log: Registro de intento en bloqueo
    else Sin bloqueo activo
        W->>API: Procesar credenciales
        API->>DB: Consultar usuario y password_hash (bcrypt)

        alt Credenciales inválidas o usuario no existe
            API->>W: Registrar intento fallido
            API->>Log: LOGIN FAIL {username, IP}
            API-->>U: HTTP 401 Unauthorized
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
    API->>Log: PASSWORD_RESET_REQUEST {username, IP}
    API-->>U: HTTP 200 OK

    Note over U,API: 2. Cambio de Contraseña y Revocación

    U->>API: POST /auth/reset-password {token, new_password}
    API->>API: Validar complejidad de contraseña (regex)
    API->>DB: Buscar token_hash no usado y no expirado

    alt Token inválido o ya utilizado
        API-->>U: HTTP 400 Bad Request
    else Token válido
        API->>API: Hashear nueva contraseña con bcrypt (12 rondas)
        API->>DB: UPDATE users SET password_hash, token_version = token_version + 1
        API->>DB: UPDATE password_reset_tokens SET used = 1
        API->>Log: PASSWORD_RESET_SUCCESS
        API-->>U: HTTP 200 OK
    end

    Note over U,API: 3. Intento de uso de token JWT anterior

    U->>API: GET /tasks con JWT anterior
    API->>DB: Verificar token_version del JWT vs BD
    API-->>U: HTTP 401 Unauthorized
```

---

## 🔒 3. Controles de Seguridad Implementados

### 3.1. Hash criptográfico de contraseñas

- Utilización de bcrypt.
- Costo adaptativo de 12 rondas de salt.
- Validación de complejidad de contraseñas.

### 3.2. Límite de intentos y bloqueo temporal progresivo

El sistema realiza un seguimiento independiente por dirección IP y nombre de usuario.

| Intentos fallidos | Tiempo de bloqueo | Código HTTP |
|---|---|---|
| 3 - 4 intentos | 30 segundos | 429 |
| 5 o más intentos | 180 segundos | 429 |

### 3.3. Mensajes genéricos anti-enumeración

Se utiliza una respuesta homogénea para usuarios inexistentes y contraseñas incorrectas:

`HTTP 401 Unauthorized - Credenciales incorrectas`

### 3.4. Regeneración de sesión

Cada inicio de sesión exitoso genera un identificador `jti` mediante UUIDv4.

### 3.5. Revocación de sesiones

Se utiliza el campo `token_version` por usuario. Al cambiar las credenciales, se invalidan todos los JWT emitidos previamente.

### 3.6. Restablecimiento seguro de contraseñas

- Generación de tokens mediante `secrets.token_urlsafe(32)`.
- Almacenamiento únicamente del hash SHA-256 del token.
- Expiración de 15 minutos.
- Uso de un solo token por solicitud.
- Invalidación de tokens anteriores.

### 3.7. Control de acceso basado en roles (RBAC)

| Rol | Permisos |
|---|---|
| Estudiante | Acceso restringido a sus propias tareas. |
| Docente | Visualización de tareas según reglas de rol. |
| Administrador | Lectura, edición y gestión global. |

### 3.8. Protección contra ataques comunes

- **Anti-IDOR:** verificación de propiedad en el servidor mediante `owner_id == session.user_id`.
- **Anti-SQLi:** utilización de consultas parametrizadas (Prepared Statements).
- **Cabeceras HTTP de seguridad:**
  - `X-Content-Type-Options`
  - `X-Frame-Options`
  - `X-XSS-Protection`
  - `Referrer-Policy`

---

## 🌐 4. Catálogo de Endpoints

### 4.1. Autenticación y gestión de sesiones

| Método | Endpoint | Descripción | Control de seguridad |
|---|---|---|---|
| POST | `/auth/register` | Registro de usuario | Hash bcrypt + complejidad |
| POST | `/auth/login` | Inicio de sesión (JWT) | Bloqueo progresivo + JTI |
| POST | `/auth/logout` | Cierre de sesión | Revocación mediante token_version |
| POST | `/auth/forgot-password` | Solicitud de restablecimiento | Token de un solo uso, 15 min |
| POST | `/auth/reset-password` | Confirmar nueva contraseña | Invalida token y sesiones previas |

### 4.2. Gestión de tareas

| Método | Endpoint | Descripción | Control de acceso |
|---|---|---|---|
| POST | `/tasks` | Crear tarea | Requiere JWT |
| GET | `/tasks` | Listar tareas | RBAC |
| GET | `/tasks/{id}` | Consultar tarea | Anti-IDOR |
| GET | `/tasks/search?q=` | Búsqueda por título | Prepared Statements |
| PUT | `/tasks/{id}` | Actualizar tarea | Anti-IDOR |
| DELETE | `/tasks/{id}` | Eliminar tarea | Anti-IDOR |
| GET | `/` | Frontend SPA | Público |

---

## 📁 5. Estructura del Proyecto

```text
Proyecto-01-Plan-de-pruebas-ISTQ/
│
├── src/
│   └── main.py
│
├── tests/
│   └── test_security.py
│
├── apps/
│   ├── app_vulnerable.py
│   └── app_segura.py
│
├── docs/
│   ├── Plan_de_Pruebas_ISTQB_API_Tareas.docx
│   ├── Presentacion_Plan_de_Pruebas.pptx
│   ├── Coleccion_Postman.json
│   └── evidencias/
│
├── reportes/
│   └── reporte_login.html
│
├── venv/
│
├── requirements.txt
│
└── README.md
```

| Directorio / Archivo | Descripción |
|---|---|
| `src/` | Código principal de la API con FastAPI. |
| `tests/` | Suite de pruebas automatizadas. |
| `apps/` | Implementación vulnerable y versión segura. |
| `docs/` | Plan de pruebas, presentación, colección Postman y evidencias. |
| `reportes/` | Reportes HTML de pytest. |
| `venv/` | Entorno virtual de Python. |
| `requirements.txt` | Dependencias del proyecto. |

---

## 🧪 6. Pruebas Automatizadas con Pytest

### 6.1. Objetivo

Verificar de forma automatizada el comportamiento funcional y de seguridad del módulo de autenticación y de la API de gestión de tareas.

### 6.2. Suite automatizada (19 pruebas)

| Prueba | Objetivo |
|---|---|
| `test_01` | Registro + login seguro + anti-enumeración |
| `test_02` | Validación de servidor y anti-mass assignment |
| `test_03` | Control de acceso anti-IDOR (403) |
| `test_04` | Prevención de inyección SQL |
| `test_05` | RBAC (docente y administrador) |
| `test_06` | Ciclo CRUD completo + 404 |
| `test_07` | Bloqueo progresivo por fuerza bruta (429) |
| `test_08` | Token de reset de un solo uso |
| `test_09` | Revocación de sesión al cambiar contraseña |
| `test_10` | Rechazo de token JWT expirado |
| `test_11` - `test_19` | Validaciones de entrada, caracteres especiales, búsqueda segura y casos negativos |

### 6.3. Ejecución de pruebas

```bash
python -m pytest tests/test_security.py -v
```

**Resultado obtenido:**

```text
============================= test session starts ==============================
collected 19 items

...................                                      [100%]

============================= 19 passed ==============================
```

### 6.4. Generación de reporte HTML

Para ejecutar las pruebas de autenticación y generar un reporte:

```bash
python -m pytest tests/test_security.py -k "test_01 or test_07 or test_08 or test_09 or test_10" -v --html=reportes/reporte_login.html --self-contained-html
```

---

## 📬 7. Pruebas de API con Postman

### 7.1. Objetivo

Validar las operaciones CRUD de la API y los escenarios de error mediante Postman, utilizando variables de entorno y validaciones sobre respuestas HTTP.

### 7.2. Flujo de la colección

1. Registrar Estudiante → `POST /auth/register`.
2. Login → `POST /auth/login` (almacena `access_token`).
3. Crear tarea.
4. Listar tareas.
5. Consultar tarea.
6. Actualizar tarea.
7. Eliminar tarea.
8. Ejecutar casos inválidos.

### 7.3. Configuración recomendada

**Environment:** Entorno Local.

| Variable | Valor |
|---|---|
| `baseUrl` | `http://127.0.0.1:8000` |
| `token` | Token JWT obtenido en el login |
| `taskId` | Identificador de la tarea creada |

**Header para solicitudes protegidas:**

```http
Authorization: Bearer {{token}}
```

### 7.4. Casos inválidos

| Escenario | Respuesta esperada |
|---|---|
| Solicitud sin token | 401 / 403 |
| Título vacío | 422 |
| ID inexistente | 404 |

---

## 🔍 8. Análisis Estático de Seguridad (SAST)

### 8.1. Objetivo

Identificar vulnerabilidades en el código fuente y comparar una implementación intencionalmente vulnerable con una versión refactorizada y segura.

### 8.2. Archivos evaluados

| Archivo | Descripción |
|---|---|
| `apps/app_vulnerable.py` | Versión con SQL Injection, IDOR y XSS intencionales. |
| `apps/app_segura.py` | Versión corregida mediante Prepared Statements, verificación de propiedad, escape y bcrypt. |

### 8.3. Instalación de herramientas

```bash
pip install pylint bandit
```

### 8.4. Ejecución del análisis

```bash
bandit apps/app_vulnerable.py
bandit apps/app_segura.py
```

**Resultado obtenido:**

En `apps/app_segura.py` se reportaron **0 vulnerabilidades de severidad alta o crítica**.

---

## 📋 9. Plan de Pruebas basado en ISTQB Foundation Level

Como parte de la Tarea 5.1, se desarrolla una propuesta formal de Plan de Pruebas alineada a los fundamentos de ISTQB Foundation Level.

El documento contempla:

- Alcance, objetivos y elementos a probar.
- Características a probar y no a probar.
- Estrategia, niveles y tipos de prueba.
- Criterios de entrada y salida.
- Criterios de suspensión.
- Entorno de pruebas.
- Identificación de riesgos.
- Cronograma y métricas.
- Resumen de la suite pytest.
- Colección de pruebas Postman.
- Documentación y evidencias.

### 9.1. Documentos y evidencias

Los entregables se encuentran organizados en los directorios `docs/` y `reportes/`.

| Archivo | Descripción |
|---|---|
| `Plan_de_Pruebas_ISTQB_API_Tareas.docx` | Documento formal del plan de pruebas. |
| Presentación `.pptx` | Presentación del plan de pruebas. |
| Colección `.json` | Colección exportada de Postman. |
| Capturas | Evidencias de ejecución. |
| Reportes `.html` | Resultados de las pruebas automatizadas. |

---

## ⚙️ 10. Instrucciones de Ejecución

### 10.1. Requisitos previos

- Python 3.10 o superior.
- pip.
- Git.
- Postman (para las pruebas de API).

### 10.2. Clonar el repositorio

```bash
git clone URL_DEL_REPOSITORIO
cd Proyecto-01-Plan-de-pruebas-ISTQ
```

### 10.3. Crear y activar entorno virtual

```bash
python -m venv venv
```

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 10.4. Instalar dependencias

```bash
pip install -r requirements.txt
pip install pytest pytest-html
```

### 10.5. Iniciar el servidor local

```bash
uvicorn src.main:app --reload --port 8000
```

### 10.6. Ejecutar todas las pruebas automatizadas

```bash
python -m pytest tests/test_security.py -v
```

### 10.7. Ejecutar pruebas de autenticación y generar reporte HTML

```bash
python -m pytest tests/test_security.py -k "test_01 or test_07 or test_08 or test_09 or test_10" -v --html=reportes/reporte_login.html --self-contained-html
```

### 10.8. Ejecutar análisis SAST

```bash
pip install pylint bandit

bandit apps/app_vulnerable.py
bandit apps/app_segura.py
```

---

## 🌍 11. Enlaces de Acceso

| Recurso | Enlace |
|---|---|
| Frontend Web | [http://127.0.0.1:8000](http://127.0.0.1:8000) |
| Swagger UI | [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs) |
| Demo en Render | [API Segura - Render](https://practica-4-ingenieria-de-software-ii.onrender.com) |

---

## 📊 12. Resultados del Proyecto

El proyecto integra mecanismos de seguridad, pruebas automatizadas y documentación formal para evaluar la calidad de una API REST.

**Resultados obtenidos:**

- 19 pruebas automatizadas aprobadas.
- Autenticación mediante JWT.
- Protección de contraseñas con bcrypt.
- Bloqueo progresivo ante intentos de fuerza bruta.
- Restablecimiento seguro de contraseñas.
- Revocación de sesiones mediante `token_version`.
- Control de acceso basado en roles (RBAC).
- Protección contra IDOR y SQL Injection.
- Análisis estático de seguridad con Bandit.
- 0 vulnerabilidades de severidad alta o crítica reportadas en la versión segura.
- Plan de pruebas documentado según ISTQB Foundation Level.

---

## 👥 13. Equipo de Desarrollo

Proyecto desarrollado por estudiantes de la Escuela Profesional de Ingeniería Informática y de Sistemas de la UNSAAC.

1. **Ninancuro Huarayo, Diego Shaid**
2. **Luicho Quispe, Jhoel Alex**
3. **Mamani Palomino, Augusto Fernando**
4. **Huaracallo Arenas, Lino Zeynt**
5. **Huaman Quispe, Jose Alfredo**

---

## 🎓 14. Información Académica

- **Universidad:** Universidad Nacional de San Antonio Abad del Cusco (UNSAAC).
- **Escuela Profesional:** Ingeniería Informática y de Sistemas.
- **Asignatura:** Ingeniería de Software II.
- **Proyecto:** API Segura de Gestión de Tareas.
- **Actividad:** Tarea 5.1 - Proyecto 01.
- **Estándar de referencia:** ISTQB Foundation Level.

---

**Desarrollado con fines académicos — UNSAAC.**
