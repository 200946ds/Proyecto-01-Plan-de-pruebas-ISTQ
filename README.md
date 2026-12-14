# 🔐 API Segura de Gestión de Tareas - ISW UNSAAC

**Ingeniería de Software II — Universidad Nacional de San Antonio Abad del Cusco**

Proyecto académico que implementa una **API REST segura para la gestión de tareas**, con autenticación resistente a ataques comunes, controles de seguridad alineados al SSDLC y un plan de pruebas formal basado en ISTQB Foundation Level.

**Tarea 5.1 - Proyecto 01**

---

## 📌 1. Descripción del Proyecto

El proyecto consiste en desarrollar una API REST utilizando **FastAPI y SQLite**, orientada a la gestión de tareas mediante autenticación basada en JWT y controles de seguridad.

Se implementan mecanismos para proteger la aplicación frente a ataques como:

- Fuerza bruta (Brute Force).
- Enumeración de usuarios.
- Inyección SQL (SQL Injection).
- Acceso directo inseguro a objetos (IDOR).
- Escalada de privilegios.
- Manipulación de sesiones y tokens.
- Acceso no autorizado a recursos.

Además, se desarrolla una suite de pruebas automatizadas con `pytest`, pruebas de API con Postman y análisis estático de código (SAST).

## 🛡️ 2. Arquitectura de Seguridad

### 2.1. Flujo de autenticación con bloqueo progresivo y regeneración de sesión

El sistema controla los intentos de inicio de sesión mediante restricciones por dirección IP y nombre de usuario.

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario / Atacante
    participant W as WAF / Rate Limiter
    participant API as FastAPI Backend
    participant DB as SQLite DB
    participant Log as audit.log

    U->>W: POST /auth/login
    W->>W: Verificar bloqueo activo

    alt Bloqueo temporal activo
        W-->>U: HTTP 429 Too Many Requests
        W->>Log: Registrar intento bloqueado
    else Sin bloqueo activo
        W->>API: Procesar credenciales
        API->>DB: Consultar usuario y password_hash

        alt Credenciales inválidas
            API->>W: Registrar intento fallido
            API->>Log: LOGIN FAIL
            API-->>U: HTTP 401 Unauthorized
        else Credenciales válidas
            API->>W: Limpiar historial de fallos
            API->>API: Generar JWT + JTI + token_version
            API->>Log: LOGIN OK
            API-->>U: HTTP 200 OK + access_token
        end
    end
```

**Política de bloqueo progresivo:**

| Intentos fallidos | Tiempo de bloqueo | Respuesta HTTP |
|---|---|---|
| 3 - 4 intentos | 30 segundos | 429 |
| 5 o más intentos | 180 segundos | 429 |

### 2.2. Restablecimiento de contraseña y revocación de sesiones

El sistema implementa un mecanismo de recuperación de contraseña mediante tokens seguros de un solo uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario
    participant API as FastAPI Backend
    participant DB as SQLite DB
    participant Log as audit.log

    Note over U,API: 1. Solicitud de restablecimiento

    U->>API: POST /auth/forgot-password
    API->>DB: Invalidar tokens anteriores
    API->>API: Generar token seguro
    API->>API: Calcular SHA-256(token)
    API->>DB: Guardar hash y expiración de 15 min
    API->>Log: PASSWORD_RESET_REQUEST
    API-->>U: HTTP 200 OK

    Note over U,API: 2. Cambio de contraseña

    U->>API: POST /auth/reset-password
    API->>API: Validar complejidad
    API->>DB: Buscar token válido

    alt Token inválido o utilizado
        API-->>U: HTTP 400 Bad Request
    else Token válido
        API->>API: Hashear contraseña con bcrypt
        API->>DB: Actualizar password_hash
        API->>DB: Incrementar token_version
        API->>DB: Marcar token como utilizado
        API->>Log: PASSWORD_RESET_SUCCESS
        API-->>U: HTTP 200 OK
    end

    Note over U,API: 3. Revocación de sesiones anteriores

    U->>API: GET /tasks con JWT anterior
    API->>DB: Verificar token_version

    API-->>U: HTTP 401 Unauthorized
```

## 🔒 3. Controles de Seguridad Implementados

### 3.1. Protección de contraseñas
- Hash criptográfico mediante **bcrypt**.
- Factor de costo de 12 rondas.
- Validación de complejidad de contraseñas.

### 3.2. Protección contra fuerza bruta
- Seguimiento independiente por IP y nombre de usuario.
- Bloqueo temporal progresivo.
- Respuestas HTTP 429 cuando se supera el límite permitido.

### 3.3. Protección contra enumeración de usuarios
- Mensajes genéricos para credenciales incorrectas.
- Respuesta HTTP 401 tanto para usuarios inexistentes como para contraseñas erróneas.

### 3.4. Seguridad de sesiones
- Generación de identificador único `jti` mediante UUIDv4.
- Uso de JWT para autenticación.
- Control de versiones mediante `token_version`.
- Revocación de sesiones anteriores al cambiar la contraseña.

### 3.5. Restablecimiento seguro de contraseñas
- Generación de tokens con `secrets.token_urlsafe(32)`.
- Almacenamiento únicamente del hash SHA-256.
- Expiración de 15 minutos.
- Uso único del token.
- Invalidación de solicitudes anteriores.

### 3.6. Control de acceso basado en roles (RBAC)

| Rol | Permisos |
|---|---|
| Estudiante | Acceso restringido a sus propias tareas. |
| Docente | Visualización de tareas según las reglas del rol. |
| Administrador | Lectura, edición y gestión global. |

### 3.7. Protección contra ataques comunes
- **Anti-IDOR:** verificación de propiedad mediante `owner_id == session.user_id`.
- **Anti-SQL Injection:** consultas parametrizadas (Prepared Statements).
- **Cabeceras HTTP:** `X-Content-Type-Options`, `X-Frame-Options`, `X-XSS-Protection` y `Referrer-Policy`.

---

## 🚀 4. Catálogo de Endpoints

### 4.1. Autenticación y gestión de sesiones

| Método | Endpoint | Descripción | Seguridad |
|---|---|---|---|
| POST | `/auth/register` | Registro de usuario | Bcrypt + complejidad |
| POST | `/auth/login` | Inicio de sesión | JWT + bloqueo progresivo + JTI |
| POST | `/auth/logout` | Cierre de sesión | Revocación mediante token_version |
| POST | `/auth/forgot-password` | Solicitud de restablecimiento | Token seguro de un solo uso |
| POST | `/auth/reset-password` | Cambio de contraseña | Validación e invalidación de sesiones |

### 4.2. Gestión de tareas

| Método | Endpoint | Descripción | Seguridad |
|---|---|---|---|
| POST | `/tasks` | Crear tarea | Requiere JWT |
| GET | `/tasks` | Listar tareas | RBAC |
| GET | `/tasks/{id}` | Consultar tarea | Anti-IDOR |
| GET | `/tasks/search?q=` | Buscar tareas por título | Prepared Statements |
| PUT | `/tasks/{id}` | Actualizar tarea | Anti-IDOR |
| DELETE | `/tasks/{id}` | Eliminar tarea | Anti-IDOR |
| GET | `/` | Acceso al frontend SPA | Público |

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
│   ├── reporte_login.html
│   └── otros_reportes.html
│
├── venv/
│
├── requirements.txt
│
└── README.md
```

**Descripción de los directorios:**

- `src/`: implementación principal de la API con FastAPI.
- `tests/`: pruebas automatizadas de seguridad mediante pytest.
- `apps/`: comparación entre una implementación vulnerable y una versión segura.
- `docs/`: documentación, plan de pruebas, presentación y colección Postman.
- `reportes/`: reportes HTML generados durante la ejecución de las pruebas.
- `requirements.txt`: dependencias necesarias para ejecutar el proyecto.

---

## 🧪 6. Pruebas Automatizadas con Pytest

### 6.1. Objetivo

Verificar automáticamente el comportamiento funcional y de seguridad del módulo de autenticación y de la API de gestión de tareas.

### 6.2. Suite de pruebas

El proyecto cuenta con **19 pruebas automatizadas**.

| Prueba | Objetivo |
|---|---|
| `test_01` | Registro, login seguro y anti-enumeración. |
| `test_02` | Validación del servidor y anti-mass assignment. |
| `test_03` | Control de acceso anti-IDOR (403). |
| `test_04` | Prevención de inyección SQL. |
| `test_05` | Control RBAC (docente y administrador). |
| `test_06` | Ciclo CRUD completo y respuesta 404. |
| `test_07` | Bloqueo progresivo ante fuerza bruta (429). |
| `test_08` | Validación de token de restablecimiento de un solo uso. |
| `test_09` | Revocación de sesión al cambiar contraseña. |
| `test_10` | Rechazo de JWT expirado. |
| `test_11` - `test_19` | Validaciones de entrada, caracteres especiales, búsqueda segura y casos negativos. |

### 6.3. Ejecución de pruebas

```bash
python -m pytest tests/test_security.py -v
```

**Resultado obtenido:**

```text
============================= test session starts ==============================
collected 19 items

...................                                                      [100%]

============================= 19 passed ==============================
```

### 6.4. Generación de reporte HTML

Para ejecutar las pruebas relacionadas con autenticación y generar un reporte:

```bash
python -m pytest tests/test_security.py -k "test_01 or test_07 or test_08 or test_09 or test_10" -v --html=reportes/reporte_login.html --self-contained-html
```

El reporte permite visualizar los resultados de las pruebas en formato HTML.

---

## 📬 7. Pruebas de API con Postman

### 7.1. Objetivo

Validar las operaciones CRUD de la API y los escenarios de error mediante solicitudes HTTP, utilizando variables de entorno y validaciones de respuestas.

### 7.2. Flujo de ejecución

1. Registrar un estudiante mediante `POST /auth/register`.
2. Iniciar sesión mediante `POST /auth/login`.
3. Almacenar el `access_token` recibido.
4. Crear una tarea mediante `POST /tasks`.
5. Listar las tareas mediante `GET /tasks`.
6. Consultar una tarea mediante `GET /tasks/{id}`.
7. Actualizar una tarea mediante `PUT /tasks/{id}`.
8. Eliminar una tarea mediante `DELETE /tasks/{id}`.
9. Ejecutar casos negativos y validar respuestas de error.

### 7.3. Configuración de Postman

**Environment: Entorno Local**

| Variable | Valor |
|---|---|
| `baseUrl` | `http://127.0.0.1:8000` |
| `token` | JWT obtenido durante el login |
| `taskId` | ID de la tarea creada |

**Header para solicitudes protegidas:**

```http
Authorization: Bearer {{token}}
```

### 7.4. Casos negativos

| Escenario | Respuesta esperada |
|---|---|
| Solicitud sin token | 401 / 403 |
| Título vacío | 422 |
| ID inexistente | 404 |
| Acceso a tarea ajena | 403 |
| Credenciales incorrectas | 401 |

---

## 🔍 8. Análisis Estático de Seguridad (SAST)

### 8.1. Objetivo

Identificar vulnerabilidades en el código fuente y comprobar las mejoras de seguridad realizadas mediante la comparación de dos implementaciones.

### 8.2. Archivos evaluados

| Archivo | Descripción |
|---|---|
| `apps/app_vulnerable.py` | Implementación con vulnerabilidades intencionales de SQL Injection, IDOR y XSS. |
| `apps/app_segura.py` | Implementación corregida mediante consultas parametrizadas, verificación de propiedad, escape y bcrypt. |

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

En `app_segura.py` no se identificaron vulnerabilidades de severidad alta o crítica según el análisis realizado con Bandit.

---

## 📋 9. Plan de Pruebas basado en ISTQB Foundation Level

Como parte de la Tarea 5.1, se desarrolla una propuesta formal de Plan de Pruebas basada en los fundamentos de ISTQB Foundation Level.

El documento contempla:

- Alcance y objetivos de las pruebas.
- Elementos y características a probar.
- Características fuera del alcance.
- Estrategia, niveles y tipos de prueba.
- Criterios de entrada y salida.
- Criterios de suspensión y reanudación.
- Entorno de pruebas.
- Identificación y análisis de riesgos.
- Cronograma de ejecución.
- Métricas de calidad.
- Resumen de pruebas automatizadas con pytest.
- Pruebas funcionales mediante Postman.
- Evidencias y reportes de resultados.

### 9.1. Documentación y evidencias

Los entregables del proyecto se encuentran organizados en el directorio `docs/` y `reportes/`.

| Archivo | Descripción |
|---|---|
| `Plan_de_Pruebas_ISTQB_API_Tareas.docx` | Documento formal del plan de pruebas. |
| Presentación `.pptx` | Exposición del plan de pruebas. |
| Colección `.json` | Solicitudes y pruebas de API en Postman. |
| Capturas | Evidencias de ejecución. |
| Reportes `.html` | Resultados de las pruebas automatizadas. |

---

## ⚙️ 10. Instalación y Ejecución del Proyecto

### 10.1. Requisitos previos

- Python 3.10 o superior.
- pip.
- Git.
- Postman (para pruebas de API).

### 10.2. Clonar el repositorio

```bash
git clone URL_DEL_REPOSITORIO
```

```bash
cd Proyecto-01-Plan-de-pruebas-ISTQ
```

### 10.3. Crear entorno virtual

```bash
python -m venv venv
```

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / Ubuntu:**

```bash
source venv/bin/activate
```

### 10.4. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 10.5. Ejecutar la API

```bash
uvicorn src.main:app --reload
```

La API estará disponible en:

- **API:** http://127.0.0.1:8000
- **Documentación Swagger:** http://127.0.0.1:8000/docs
- **Documentación ReDoc:** http://127.0.0.1:8000/redoc

### 10.6. Ejecutar las pruebas

```bash
python -m pytest tests/test_security.py -v
```

---

## 🧰 11. Tecnologías y Herramientas

| Tecnología | Utilización |
|---|---|
| Python | Lenguaje de programación. |
| FastAPI | Desarrollo de API REST. |
| SQLite | Gestión de base de datos. |
| JWT | Autenticación y gestión de sesiones. |
| bcrypt | Protección de contraseñas. |
| pytest | Pruebas automatizadas. |
| Postman | Pruebas funcionales de API. |
| Bandit | Análisis estático de seguridad (SAST). |
| Pylint | Análisis de calidad del código. |
| Mermaid | Diagramas de arquitectura y flujos. |
| Git / GitHub | Control de versiones y gestión del proyecto. |

---

## 📊 12. Resultados del Proyecto

El proyecto integra mecanismos de seguridad, pruebas automatizadas y documentación formal para evaluar la calidad de una API REST.

**Resultados reportados:**

- 19 pruebas automatizadas aprobadas.
- Implementación de autenticación mediante JWT.
- Protección de contraseñas con bcrypt.
- Bloqueo progresivo ante intentos de fuerza bruta.
- Restablecimiento seguro de contraseñas.
- Revocación de sesiones mediante `token_version`.
- Control de acceso basado en roles (RBAC).
- Protección contra IDOR e inyección SQL.
- Comparación de código vulnerable y código seguro mediante SAST.
- Plan de pruebas documentado según los fundamentos de ISTQB Foundation Level.

---

## 👨‍💻 13. Información Académica

**Universidad:** Universidad Nacional de San Antonio Abad del Cusco (UNSAAC).

**Escuela Profesional:** Ingeniería Informática y de Sistemas.

**Asignatura:** Ingeniería de Software II.

**Proyecto:** API Segura de Gestión de Tareas.

**Actividad:** Tarea 5.1 - Proyecto 01.

---

## 📄 Licencia

Proyecto desarrollado con fines académicos como parte de la asignatura Ingeniería de Software II.
