---
id: okf/vibe-security-toolkit/architecture
type: architecture
title: Vibe Security Toolkit — Arquitectura
status: current
---

# Arquitectura

## Propósito y límites

El sistema es un toolkit local, ejecutado bajo demanda o desde CI. Cada script puede funcionar como CLI; `example_workflow.py` importa cinco módulos como librerías y construye un flujo de demostración. No existe proceso residente ni comunicación interna por red.

El límite del sistema comprende:

- lectura recursiva de archivos locales para el escaneo de secretos;
- construcción en memoria de consultas, hallazgos, reportes y notificaciones;
- escritura de artefactos a un directorio elegido por el usuario;
- una conexión HTTP saliente opcional desde `header_analyzer.py`;
- herramientas externas de CI: Gitleaks, GitHub Actions y GitLab Runner.

Quedan fuera del sistema: ejecutar los dorks, validar automáticamente resultados de buscadores, escanear puertos, enumerar subdominios, detectar tecnologías, enviar correos o mensajes, almacenar datos en una base de datos y exponer una API.

## Vista de componentes

```text
Usuario / CI
    |
    +-- ci_secret_check.py ------> árbol local ------> consola / JSON stdout
    |
    +-- header_analyzer.py ------> URL remota (1 GET) ------> JSON local + consola
    |
    +-- osint_scanner.py --------> plantillas en memoria ----> dorks JSON + Markdown
    |
    +-- github_secrets_dorks.py -> plantillas en memoria ----> dorks JSON + Markdown
    |
    +-- report_generator.py -----> catálogo de vulnerabilidades -> reporte JSON + Markdown
    |
    +-- notification_templates.py -> plantillas -------------> notification.txt
    |
    +-- example_workflow.py ----- imports de los cinco módulos anteriores
                                  (no importa ci_secret_check.py)

GitHub Actions / GitLab CI
    +-- Gitleaks + .gitleaks.toml
    +-- ci_secret_check.py
```

Véanse las interfaces detalladas en [[02-Modulos]] y los contratos serializados en [[03-Endpoints-y-Modelos]].

## Stack por capa

### Aplicación

- Python 3 con shebang `#!/usr/bin/env python3`.
- Python 3.11 en las definiciones de CI.
- `argparse` para todas las interfaces CLI.
- `datetime`, `json`, `pathlib`, `re`, `sys`, `typing` y `urllib`, todos de biblioteca estándar.
- No se importa `requests`, a pesar de aparecer en el README.

### Persistencia

No hay base de datos. Los objetos viven en memoria durante cada ejecución y pueden serializarse como JSON, Markdown o texto. Los scripts crean el directorio de salida si no existe; por defecto usan `demo_output/`.

### Integraciones externas

- `header_analyzer.py` abre la URL indicada con `urllib.request.urlopen` y sigue el comportamiento predeterminado de `urllib` para redirecciones.
- Los generadores de dorks solo producen enlaces y consultas; no llaman a Google ni GitHub.
- Gitleaks es una dependencia de ejecución del pipeline, no una dependencia Python.
- Las notificaciones se generan como texto, pero no se envían.

### Automatización

- GitHub Actions reacciona a `push` y `pull_request` sobre `main`, `master` y `develop`.
- GitLab CI reacciona a `push` y `merge_request_event`.
- Ambos pipelines declaran un job Gitleaks y otro para `ci_secret_check.py`; los problemas de rutas y artefactos están en [[04-Problemas-Conocidos]].

## Flujos principales

### Escaneo local de secretos

1. La CLI resuelve `--path` a una ruta absoluta.
2. `scan_path` recorre el árbol con `Path.rglob("*")`.
3. Se excluyen directorios, extensiones y archivos definidos en constantes.
4. `scan_file` lee texto UTF-8 ignorando errores de decodificación y evalúa cada línea contra 14 reglas.
5. Las coincidencias allowlisted se omiten.
6. El resultado se imprime como texto o JSON.
7. El proceso retorna código `1` si algún hallazgo alcanza el umbral `--fail-on`; de lo contrario retorna `0`.

### Análisis de cabeceras

1. Se construye una petición `GET` con un `User-Agent` propio.
2. Se realiza una única apertura HTTP con timeout configurable.
3. Se clasifican cabeceras ausentes, divulgación tecnológica, CORS wildcard y flags de cookies.
4. Se calcula un score acumulativo, limitado a 100, y un nivel `LOW`, `MEDIUM` o `HIGH`.
5. La CLI imprime un resumen y guarda `header_analysis.json`.

### Generación pasiva de OSINT

Los generadores combinan catálogos estáticos con el scope recibido. `osint_scanner.py` cruza ocho categorías con once plataformas; `github_secrets_dorks.py` agrega un prefijo opcional `org:` o `user:`. Ambos escriben JSON y Markdown para revisión y ejecución manual.

### Reporte y divulgación

`VulnerabilityReport` instancia un reporte, agrega hallazgos desde cinco plantillas internas y genera JSON o Markdown. `notification_templates.py` transforma datos del investigador, organización y hallazgos en mensajes de notificación inicial, seguimiento y divulgación pública.

### Workflow de demostración

`example_workflow.py` ejecuta en secuencia: dorks OSINT, análisis de cabeceras, reporte con tres hallazgos hipotéticos, notificaciones y dorks de GitHub. Comparte datos de demostración, pero no transforma automáticamente la salida del analizador de cabeceras en hallazgos del reporte.

## Decisiones y características arquitectónicas observadas

- **Scripts antes que paquete:** no hay `pyproject.toml`, `setup.py`, paquete Python ni versionado de dependencias.
- **Catálogos embebidos:** reglas, plantillas y metadatos están definidos como constantes en código.
- **Contratos flexibles:** los modelos son diccionarios sin validación de esquema.
- **Ejecución sin estado compartido:** cada comando genera sus propios artefactos; no hay repositorio común ni almacenamiento transaccional.
- **Seguridad por restricción operativa:** los módulos OSINT generan consultas manuales y muestran avisos de autorización; solo el analizador de cabeceras realiza tráfico externo.

## Estructura física

```text
<raíz Git>/
├── 02-DOCS/wiki/                 # esta documentación
└── vibe-security-toolkit/
    ├── .github/workflows/security-scan.yml
    ├── .gitlab-ci.yml
    ├── .gitleaks.toml
    ├── README.md
    ├── ci_secret_check.py
    ├── example_workflow.py
    ├── github_secrets_dorks.py
    ├── header_analyzer.py
    ├── notification_templates.py
    ├── osint_scanner.py
    └── report_generator.py
```

