# Calculadora CI — Plataforma Integrada con Docker, Jenkins, GitHub Actions y CircleCI

Proyecto de **Integración Continua** que implementa una arquitectura de **dos microservicios en contenedores Docker** comunicados a través de una red interna propia usando nombres de servicio DNS de Docker, persistencia con volúmenes, manejo seguro de variables de entorno y validación automatizada simultánea en **Jenkins**, **GitHub Actions** y **CircleCI** con publicación de imágenes en **GitHub Container Registry (`ghcr.io`)**.

---

## 1. Estructura del repositorio por servicio

```text
calculadora-ci/
├── .circleci/
│   └── config.yml                # Cloud CI 2 (CircleCI): pytest, Docker Compose y push a ghcr.io
├── .github/
│   └── workflows/
│       └── ci.yml                # Cloud CI 1 (GitHub Actions): matriz Python 3.12/3.13 y Compose
├── jenkins/
│   ├── Dockerfile                # Imagen Jenkins LTS + Docker CLI y plugins Compose/Buildx
│   ├── docker-compose.yml        # Orquestación del contenedor jenkins-ci y volumen jenkins_home
│   ├── jenkins.yaml              # Configuración inicial como código (JCasC)
│   ├── plugins.txt               # Plugins requeridos de Jenkins
│   └── .env.example              # Plantilla de variables para el servidor Jenkins
├── scripts/
│   └── verificar_integracion.sh  # Prueba automatizada /health, 401 X-API-Key e ida/vuelta DNS
├── calculadora_service/          # Contenedor 1: API principal de cálculos (puerto 8000)
│   ├── app.py                    # Endpoints /health, /calcular (IDA) y /historial (VUELTA)
│   ├── requirements.txt          # Dependencias fijas (Flask, Requests)
│   ├── Dockerfile                # Imagen oficial python:3.13.2-slim (versión fija)
│   └── .dockerignore
├── historial_service/            # Contenedor 2: Microservicio API de persistencia/auditoría (puerto 5001)
│   ├── service.py                # Endpoints /health y /registros (guarda y lee en volumen /data)
│   ├── requirements.txt          # Dependencias fijas (Flask)
│   ├── Dockerfile                # Imagen oficial python:3.13.2-slim + VOLUME ["/data"]
│   └── .dockerignore
├── Jenkinsfile                   # Pipeline declarativo como código para Jenkins
├── CHANGELOG.md                  # Historial de cambios con versionado semántico (SemVer)
├── docker-compose.yml            # Orquestación de ambos servicios, red-calculadora, volumen y depends_on
├── .dockerignore                 # Exclusión de archivos innecesarios y sensibles en contexto Docker
├── .env.example                  # Plantilla de variables de entorno (sin secretos reales)
├── .gitignore                    # Excluye .env, __pycache__/, .pytest_cache/ y reportes
├── calculadora.py                # Módulo base de funciones aritméticas
├── test_calculadora.py           # Pruebas unitarias de calculadora
├── config.py                     # Configuración separada por ambientes (desarrollo, pruebas, produccion)
└── test_config.py                # Pruebas unitarias de configuración por ambiente
```

---

## 2. Arquitectura y comunicación entre contenedores

```mermaid
flowchart LR
    Cliente["Cliente HTTP / CI"] -- "1. POST /calcular\n2. GET /historial\n(Puerto 8000)" --> App["Contenedor 1:\ncalculadora-api\n(python:3.13.2-slim)"]
    subgraph RedDocker["Red Docker: red-calculadora (bridge)"]
        App -- "IDA: POST http://historial-api:5001/registros\nVUELTA: GET http://historial-api:5001/registros\n(Header X-API-Key)" --> Hist["Contenedor 2:\nhistorial-api\n(python:3.13.2-slim)"]
    end
    Hist -- "Lectura / Escritura JSON" --> Vol[("Volumen Docker:\nhistorial_data\n(/data/historial.json)")]
```

- **Contenedor 1 (`calculadora-api`):** Recibe las solicitudes de cálculo (`sumar`, `restar`, `multiplicar`, `dividir`, `potencia`), realiza la operación y se comunica con el Contenedor 2 usando exclusivamente el **nombre del servicio en la red de Docker** (`http://historial-api:5001`), nunca `localhost` ni direcciones IP fijas.
- **Contenedor 2 (`historial-api`):** Servicio independiente encargado de almacenar y consultar el historial de cálculos en un **volumen persistente** (`historial_data` montado en `/data/historial.json`), protegido mediante la clave `HISTORIAL_API_KEY` inyectada por variables de entorno.

---

## 3. Comandos para configurar y levantar los contenedores

### Paso 1: Crear el archivo `.env` local a partir de la plantilla
El archivo `.env` contiene el secreto `HISTORIAL_API_KEY` y **no se sube al repositorio** (está excluido en `.gitignore` y `.dockerignore`).

```bash
# En Linux / macOS / Git Bash
cp .env.example .env

# En Windows PowerShell
Copy-Item .env.example .env
```

*(Opcional)* Edite `.env` para definir su propio valor en `HISTORIAL_API_KEY`.

### Paso 2: Construir las imágenes y levantar los servicios con Docker Compose
```bash
docker compose up --build -d
```

Verificar que ambos contenedores estén en ejecución dentro de la red `red-calculadora`:
```bash
docker compose ps
```

---

## 4. Demostración de comunicación de ida y vuelta entre los dos contenedores

### A. Operación de IDA (Calcular en `calculadora-api` y guardar en `historial-api`)
Enviamos una petición `POST` al **Contenedor 1** (`http://localhost:8000/calcular`). Internamente, `calculadora-api` calcula `15 + 25 = 40` y hace un `POST` a `http://historial-api:5001/registros` a través de la red de Docker:

```bash
curl -X POST http://localhost:8000/calcular \
  -H "Content-Type: application/json" \
  -d '{"operacion": "sumar", "a": 15, "b": 25}'
```

**Respuesta esperada (`HTTP 201`):**
```json
{
  "a": 15.0,
  "b": 25.0,
  "guardado_en_historial_api": {
    "a": 15.0,
    "b": 25.0,
    "fecha_utc": "2026-11-10T01:30:00+00:00",
    "id": 1,
    "operacion": "sumar",
    "resultado": 40.0
  },
  "operacion": "sumar",
  "resultado": 40.0
}
```

### B. Operación de VUELTA (Leer desde `calculadora-api` los datos persistidos en `historial-api`)
Consultamos `GET http://localhost:8000/historial` en el **Contenedor 1**. Internamente, `calculadora-api` realiza una petición `GET` a `http://historial-api:5001/registros` y devuelve los registros guardados en el volumen del **Contenedor 2**:

```bash
curl http://localhost:8000/historial
```

**Respuesta esperada (`HTTP 200`):**
```json
{
  "datos": {
    "registros": [
      {
        "a": 15.0,
        "b": 25.0,
        "fecha_utc": "2026-11-10T01:30:00+00:00",
        "id": 1,
        "operacion": "sumar",
        "resultado": 40.0
      }
    ],
    "total": 1
  },
  "origen": "http://historial-api:5001"
}
```

### Paso 3: Detener los contenedores
```bash
# Detener conservando los datos del volumen
docker compose down

# Detener y eliminar también el volumen de datos
docker compose down -v
```

---

## 5. Ejecución de pruebas unitarias locales (`pytest`)

```bash
python -m pip install pytest
python -m pytest
```

---
## 6. Integración Continua con Jenkins (Entrega 2)

El servidor Jenkins se ejecuta de forma reproducible en contenedor mediante `jenkins/docker-compose.yml` (imagen `jenkins/jenkins:lts-jdk21` con `docker:cli` para Docker CLI y Compose, volumen persistente `jenkins_home`, puertos `8080`/`50000` y configuración inicial como código en `jenkins/jenkins.yaml`).

### Credenciales almacenadas en Jenkins
- `github-credenciales` (*Username with password*): usuario y Personal Access Token para clonar el repositorio.
- `historial-api-key` (*Secret text*): clave secreta compartida inyectada en tiempo de ejecución mediante `withCredentials` (nunca escrita en el código fuente).

### Etapas del `Jenkinsfile`
1. **Checkout:** descarga el código fuente desde GitHub (`Poll SCM` cada minuto `* * * * *` ante nuevos `push`).
2. **Build:** inyecta `HISTORIAL_API_KEY` en `.env` temporal y construye las dos imágenes (`calculadora-api` e `historial-api`) con `docker compose build`.
3. **Test:** ejecuta `pytest` dentro de un contenedor efímero `python:3.13.2-slim` (reporte JUnit) y corre `scripts/verificar_integracion.sh` para validar la comunicación HTTP de ida y vuelta por nombre de servicio (`http://historial-api:5001`).
4. **Post (`always` / `success` / `failure`):** publica resultados JUnit, recopila logs, ejecuta `docker compose down -v --remove-orphans` y elimina los archivos temporales `.env` y `reporte-pruebas.xml`.

---

## 7. Integración Continua en la Nube (GitHub Actions y CircleCI), Publicación en GHCR y Versionado Semántico (Entrega Final)

La plataforma consolida tres motores de integración continua ejecutando el mismo flujo de pruebas unitarias, construcción de imágenes Docker y verificación de integración con `scripts/verificar_integracion.sh` ante cada cambio en `main`:

1. **GitHub Actions (`.github/workflows/ci.yml`):** Primer servicio de CI en la nube (reemplazo gratuito de Travis CI). Ejecuta la matriz `pytest` en Python `3.12` y `3.13`, construye los contenedores y valida la comunicación entre servicios con `scripts/verificar_integracion.sh`.
2. **CircleCI (`.circleci/config.yml`):** Segundo servicio de CI en la nube (reemplazo de Codeship). Ejecuta las pruebas en contenedor `python:3.13.2-slim` (con recolección de resultados JUnit), construye y verifica la integración por Compose y **publica automáticamente las imágenes en GitHub Container Registry (`ghcr.io`)**:
   - `ghcr.io/jhonatan1125/calculadora-api:latest` (y etiqueta con SHA corto del commit)
   - `ghcr.io/jhonatan1125/historial-api:latest` (y etiqueta con SHA corto del commit)
3. **Historial de cambios y versiones:** Todos los hitos de las tres entregas están trazados en [CHANGELOG.md](CHANGELOG.md) siguiendo *Keep a Changelog* y *Versionado Semántico* (`v0.1.0`, `v1.0.0`, `v2.0.0`, `v2.0.1`, `v3.0.0`), con etiquetas anotadas publicadas en GitHub.
