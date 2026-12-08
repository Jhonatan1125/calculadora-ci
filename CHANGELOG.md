# Historial de Cambios (Changelog)

Todos los cambios relevantes del proyecto **Calculadora CI** se documentan en este archivo.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y el proyecto adhiere a [Versionado Semántico (SemVer 2.0.0)](https://semver.org/lang/es/).

---

## [3.0.0] - 2026-12-08 — Entrega Final: Integración Multi-Plataforma Cloud CI y Publicación en GHCR

### Agregado
- Pipeline de **CircleCI** (`.circleci/config.yml`) como segundo servicio de integración continua en la nube (reemplazo de Codeship), ejecutando pruebas unitarias `pytest` en contenedor efímero `python:3.13.2-slim`, construcción de contenedores con Docker Compose, prueba de integración entre servicios y reporte JUnit (`f2a5656`).
- Publicación automática de las imágenes de contenedores `ghcr.io/jhonatan1125/calculadora-api` y `ghcr.io/jhonatan1125/historial-api` (etiquetas `latest` y SHA corto del commit) en **GitHub Container Registry (`ghcr.io`)** desde CircleCI usando secretos cifrados (`GHCR_TOKEN` e `HISTORIAL_API_KEY`) (`f2a5656`, `db141dd`).
- Archivo `CHANGELOG.md` con trazabilidad de versiones semánticas etiquetadas en GitHub y actualización integral de `README.md`.

### Cambiado
- Alineación del workflow de **GitHub Actions** (`.github/workflows/ci.yml`) para ejecutar el mismo script de verificación de integración y seguridad `scripts/verificar_integracion.sh` que Jenkins y CircleCI, permitiendo una comparación homogénea entre los tres motores de CI (`f2a5656`).
- Exclusión de `.circleci/` y `test-results/` en `.dockerignore` y `.gitignore` para mantener limpio el contexto de compilación Docker (`f2a5656`).

### Corregido
- Sustitución de bloque heredoc `<<EOF` por `printf` en `.circleci/config.yml` para evitar conflicto con la sintaxis `<< ... >>` reservada para parámetros en CircleCI v2.1 (`db8d6a9`).
- Desactivación de manifiestos de atestación por defecto de Docker Buildx (`BUILDX_NO_DEFAULT_ATTESTATIONS=1`) y remoción de etiqueta de vinculación automática de repositorio durante el `docker push` hacia `ghcr.io` (`db141dd`).

---

## [2.0.1] - 2026-11-24 — Validación de Regresión y Restauración Automática en CI

### Corregido
- Restauración de la operación aritmética `restar` (`return a - b`) en `calculadora.py` (`8dfe087`) tras comprobar la detección automática de fallo (`AssertionError` en `test_restar`) mediante `Poll SCM` en Jenkins y push en GitHub Actions sobre el commit de prueba controlada (`4450371`).

---

## [2.0.0] - 2026-11-24 — Entrega 2: Pipeline como Código con Jenkins LTS y Docker

### Agregado
- Infraestructura contenerizada de **Jenkins LTS** (`jenkins/Dockerfile` basado en `jenkins/jenkins:lts-jdk21` + binarios `docker:cli`, `jenkins/docker-compose.yml` con volumen persistente `jenkins_home`, `jenkins/plugins.txt`, `jenkins/jenkins.yaml` mediante *Configuration as Code* y plantilla `jenkins/.env.example`) (`5b93949`).
- Pipeline declarativo `Jenkinsfile` con etapas `Checkout`, `Build` (inyección segura de `historial-api-key` con `withCredentials`), `Test` (`pytest` con reporte JUnit XML y prueba de integración) y bloque `post` de limpieza automática, disparado por `Poll SCM` (`cb7f966`).
- Script automatizado `scripts/verificar_integracion.sh` para validar `/health`, rechazo `HTTP 401` sin `X-API-Key` y comunicación HTTP de ida y vuelta por DNS interno (`http://historial-api:5001`) en la red de Docker Compose (`cb7f966`).

### Corregido
- Corrección de la ruta `/usr/local/libexec/docker/cli-plugins/` al copiar los plugins `docker-compose` y `docker-buildx` desde la imagen oficial `docker:cli` en `jenkins/Dockerfile` (`3a50aaf`).
- Eliminación de la propiedad obsoleta `excludeClientIPFromCrumb` en `jenkins/jenkins.yaml` para compatibilidad con Jenkins `2.580.2` LTS (`8e95cfb`).

---

## [1.0.0] - 2026-11-10 — Entrega 1: Arquitectura de Dos Microservicios en Contenedores Docker

### Agregado
- Microservicio principal `calculadora-api` (`calculadora_service/app.py` y `Dockerfile` sobre `python:3.13.2-slim`, puerto `8000`) con endpoints `/health`, `POST /calcular` y `GET /historial` (`bd55a03`).
- Microservicio de persistencia y auditoría `historial-api` (`historial_service/service.py` y `Dockerfile`, puerto `5001`) con almacenamiento JSON en volumen `/data` y protección por clave `X-API-Key` (`c0187e6`).
- Orquestación declarativa en `docker-compose.yml` con red puente propia `red-calculadora`, volumen persistente `historial_data` y orden de arranque `depends_on` (`3e1fe63`).
- Archivos `.dockerignore` y `.env.example` para exclusión de archivos innecesarios y manejo seguro de variables de entorno sin secretos expuestos en el código (`886f6fb`).
- Validación automatizada de construcción de imágenes y prueba de comunicación de ida y vuelta entre contenedores en GitHub Actions (`.github/workflows/ci.yml`), junto con documentación técnica en `README.md` (`803f45a`, `bcfb703`, `1f146bd`).

---

## [0.1.0] - 2026-11-09 — Base Funcional, Configuración Multiambiente y CI Inicial

### Agregado
- Módulo aritmético `calculadora.py` con operaciones `sumar`, `restar`, `multiplicar`, `dividir` y `potencia`, acompañado de su suite de pruebas unitarias `test_calculadora.py` (`0957708`, `c50a586`, `b4617be`, `ac9cc2e`, `64269cb`, `2def6a7`).
- Módulo `config.py` con configuraciones independientes para los ambientes `desarrollo`, `pruebas` y `produccion`, validado con `test_config.py` (`7a0ef27`, `6d215fe`).
- Primer flujo de integración continua en GitHub Actions para ejecución automática de `pytest` en matriz de versiones de Python (`02334e4`).

### Corregido
- Reversión controlada de cambio experimental en la operación `sumar` para preservar la consistencia de las pruebas unitarias (`cec6581`, `e6d1889`).

[3.0.0]: https://github.com/Jhonatan1125/calculadora-ci/compare/v2.0.1...v3.0.0
[2.0.1]: https://github.com/Jhonatan1125/calculadora-ci/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/Jhonatan1125/calculadora-ci/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/Jhonatan1125/calculadora-ci/compare/v0.1.0...v1.0.0
[0.1.0]: https://github.com/Jhonatan1125/calculadora-ci/releases/tag/v0.1.0
