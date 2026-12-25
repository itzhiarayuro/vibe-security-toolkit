---
id: okf/vibe-security-toolkit/modules
type: reference
title: Vibe Security Toolkit — Módulos
status: current
---

# Módulos

Los comandos de esta página asumen como directorio actual `<raíz Git>/vibe-security-toolkit`. Todos aceptan `-h`/`--help`.

## `ci_secret_check.py`

Escáner local, síncrono y basado en regex. No consulta Git ni analiza diffs o historial; recorre únicamente el árbol de archivos indicado.

**Interfaz:**

```bash
python3 ci_secret_check.py \
  [--path RUTA] \
  [--fail-on critical|high|medium|low|none] \
  [--json]
```

| Entrada | Valor por defecto | Efecto |
|---|---:|---|
| `--path` | `.` | Raíz del recorrido recursivo |
| `--fail-on` | `high` | Umbral mínimo que produce exit code `1` |
| `--json` | desactivado | Emite el contrato `SecretScanResult`; sin la bandera muestra texto humano |

Las 14 reglas cubren Supabase service role/RLS, Stripe, OpenAI, Anthropic, xAI, Google/Firebase, AWS, asignaciones genéricas, contraseñas y SendGrid. Omite binarios/extensiones conocidas, directorios de build/caché y varios archivos del propio toolkit. El allowlist se evalúa por línea completa.

**Salida:** stdout y exit code; no escribe archivos directamente. Véase `SecretScanResult` en [[03-Endpoints-y-Modelos]].

## `header_analyzer.py`

Cliente HTTP pasivo que realiza una petición `GET`. Revisa siete cabeceras de seguridad, cinco cabeceras de divulgación, CORS wildcard y flags `Secure`, `HttpOnly` y `SameSite` de cookies.

```bash
python3 header_analyzer.py \
  [--url URL] \
  [--output DIRECTORIO] \
  [--timeout SEGUNDOS]
```

| Entrada | Valor por defecto |
|---|---:|
| `--url` | `https://httpbin.org` |
| `--output` | `demo_output` |
| `--timeout` | `10` |

**Salida:** reporte humano en stdout y `<output>/header_analysis.json`. Los errores HTTP/URL se capturan dentro del resultado; la CLI no define un exit code de fallo específico.

## `osint_scanner.py`

Generador de Google dorks; el nombre “scanner” no implica ejecución de búsquedas. Combina ocho categorías, once plataformas y sus plantillas. Con el catálogo actual produce 451 consultas por ejecución.

```bash
python3 osint_scanner.py \
  [--domain DOMINIO] \
  [--company EMPRESA] \
  [--output DIRECTORIO]
```

**Salida:** `<output>/dorks.json` y `<output>/dorks_report.md`. El Markdown muestra una consulta por plataforma y categoría, mientras el JSON conserva todas las combinaciones.

## `github_secrets_dorks.py`

Genera consultas de GitHub Code Search para ocho categorías de secretos. El scope opcional es mutuamente excluyente.

```bash
python3 github_secrets_dorks.py \
  [--org ORGANIZACION | --user USUARIO] \
  [--output DIRECTORIO]
```

**Salida:** `<output>/github_secrets_dorks.json` y `<output>/github_secrets_dorks.md`. No invoca GitHub, no hace scraping y no valida resultados.

## `report_generator.py`

Define `VulnerabilityReport` y un catálogo de cinco tipos: `rls_disabled`, `api_key_exposed`, `admin_panel_exposed`, `cors_wildcard` y `missing_security_headers`.

```bash
python3 report_generator.py \
  [--org ORGANIZACION] \
  [--researcher NOMBRE] \
  [--email EMAIL] \
  [--url URL] \
  [--output DIRECTORIO]
```

La API Python expuesta de hecho es:

- `VulnerabilityReport(...)` — crea identidad, timestamp y colección vacía.
- `add_finding(vuln_type, affected_url=None, notes=None)` — copia una plantilla y asigna `finding_id`.
- `generate_json()` — devuelve `VulnerabilityReportData`.
- `generate_markdown()` — renderiza el mismo contenido en Markdown.

La CLI no consume un archivo de hallazgos: siempre agrega tres hallazgos de demostración y escribe `vulnerability_report.json` y `vulnerability_report.md`.

## `notification_templates.py`

Plantillas puras de texto para Responsible Disclosure.

```bash
python3 notification_templates.py \
  [--researcher NOMBRE] \
  [--email EMAIL] \
  [--org ORGANIZACION] \
  [--url URL] \
  [--lang es|en] \
  [--output DIRECTORIO]
```

Funciones importables:

- `generate_initial_notification(...)` — español o inglés.
- `generate_followup(...)` — solo plantilla española y fechas a 90 días.
- `generate_public_disclosure(...)` — solo plantilla española; no se usa desde la CLI.

**Salida CLI:** `<output>/notification.txt` con una notificación inicial y un seguimiento basados en tres hallazgos de demostración. No envía mensajes.

## `example_workflow.py`

Orquestador demostrativo que importa los generadores OSINT, el analizador de cabeceras, `VulnerabilityReport` y las plantillas de notificación.

```bash
python3 example_workflow.py \
  [--domain DOMINIO] \
  [--company EMPRESA] \
  [--analyze-url URL] \
  [--output DIRECTORIO]
```

Genera ocho archivos: `dorks.json`, `dorks_report.md`, `header_analysis.json`, `vulnerability_report.json`, `vulnerability_report.md`, `notification.txt`, `github_secrets_dorks.json` y `github_secrets_dorks.md`. Los hallazgos del reporte son hipotéticos y no se derivan de `header_analysis.json`.

## Configuración y automatización

### `.gitleaks.toml`

Extiende las reglas por defecto de Gitleaks y agrega nueve reglas para Supabase, Stripe, proveedores de IA y variables públicas de Vite/Next.js. Incluye allowlists para los patrones de ejemplo del propio toolkit.

### `.github/workflows/security-scan.yml`

Tres jobs: `gitleaks`, `ci-secret-check` y `summary`. El reporte JSON del escáner local se publica como artifact durante 30 días.

### `.gitlab-ci.yml`

Tres jobs equivalentes en una única etapa `security`: `gitleaks`, `ci-secret-check` y `security-summary`. Las limitaciones verificadas de ambas integraciones están documentadas en [[04-Problemas-Conocidos]].

## Dependencias entre módulos

Solo `example_workflow.py` crea dependencias Python internas. El resto de scripts no se importan entre sí. `ci_secret_check.py` y los archivos de CI forman un segundo vínculo operativo: los pipelines lo ejecutan como proceso, sin API Python compartida.

