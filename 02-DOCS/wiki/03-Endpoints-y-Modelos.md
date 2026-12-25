---
id: okf/vibe-security-toolkit/endpoints-and-models
type: data-model
title: Vibe Security Toolkit — Endpoints y modelos
status: current
---

# Endpoints y modelos

## Endpoints

El proyecto no expone endpoints HTTP, RPC, WebSocket, webhook ni GraphQL. No hay framework web, router, controlador ni proceso servidor.

La única operación HTTP implementada es una solicitud saliente desde `header_analyzer.py`:

| Dirección | Método | Destino | Autenticación | Propósito |
|---|---|---|---|---|
| Saliente | `GET` | valor de `--url` | ninguna | Leer status y cabeceras públicas |

Los enlaces de Google y GitHub se construyen como strings en los reportes; el toolkit no los solicita. Las URLs incluidas en plantillas de vulnerabilidades son referencias o pasos de reproducción, no integraciones ejecutadas.

## Persistencia y base de datos

No existe base de datos ni modelo relacional/documental persistente. No hay tablas, colecciones, migraciones, ORM ni conexión a Supabase. Las menciones a Supabase describen riesgos que el toolkit busca o documenta.

Los “modelos” reales son diccionarios Python serializados opcionalmente a JSON. No existe JSON Schema ni validación runtime; las estructuras siguientes documentan la forma producida por el código.

## `SecretFinding`

Producido por `ci_secret_check.scan_file`.

| Campo | Tipo | Descripción |
|---|---|---|
| `rule_id` | string | ID estable de la regla interna |
| `description` | string | Descripción humana |
| `severity` | `CRITICAL` \| `HIGH` \| `MEDIUM` \| `LOW` | Severidad |
| `cwe` | string | Identificador CWE |
| `file` | string | Ruta del archivo analizado |
| `line` | integer | Línea, base 1 |
| `snippet` | string | Fragmento potencialmente sensible, sin redacción general |
| `remediation` | string | Acción sugerida |

## `SecretScanResult`

Emitido a stdout con `ci_secret_check.py --json`.

```json
{
  "scanned_at": "ISO-8601 local",
  "path": "/ruta/absoluta",
  "total_findings": 0,
  "findings": []
}
```

`findings` contiene elementos `SecretFinding`. El JSON puede ir acompañado de exit code `1` si el umbral se supera.

## `HeaderAnalysis`

Guardado como `header_analysis.json`.

| Campo | Tipo | Descripción |
|---|---|---|
| `url` | string | URL solicitada |
| `timestamp` | string | Fecha ISO-8601 local |
| `status_code` | integer \| null | Código HTTP cuando está disponible |
| `error` | string \| null | Error capturado |
| `missing_security_headers` | array | Cabeceras ausentes con severidad, CWE y recomendación |
| `present_security_headers` | array | Cabeceras presentes y valor |
| `disclosure_headers` | array | Metadatos tecnológicos expuestos |
| `cors_issues` | array | Hallazgo para `Access-Control-Allow-Origin: *` |
| `cookie_issues` | array | Flags ausentes por cookie observada |
| `raw_headers` | object<string,string> | Cabeceras de la respuesta |
| `risk_score` | integer 0..100 | Suma ponderada limitada a 100 |
| `risk_level` | `LOW` \| `MEDIUM` \| `HIGH` | Nivel derivado del score |

El score asigna 15 a `HIGH`, 8 a `MEDIUM`, 3 a `LOW` y 5 por cabecera de divulgación. `MEDIUM` comienza en 25 y `HIGH` en 50.

## `OsintDorkSet`

Guardado como `dorks.json`.

```text
OsintDorkSet
├── metadata
│   ├── generated_at: string
│   ├── target_domain: string
│   ├── target_company: string
│   ├── total_dorks: integer
│   └── disclaimer: string
└── categories: map<string, OsintCategory>

OsintCategory
├── description: string
├── severity: string
├── cve_ref: string|null
└── dorks[]
    ├── platform: string
    ├── query: string
    └── search_url: string
```

## `GitHubDorkSet`

Guardado como `github_secrets_dorks.json`.

```text
GitHubDorkSet
├── metadata
│   ├── generated_at: string
│   ├── scope: string
│   ├── total_queries: integer
│   ├── search_url_base: string
│   ├── disclaimer: string
│   └── references: string[]
├── categories: map<string, GitHubDorkCategory>
└── local_analysis_tools[]
    ├── name: string
    ├── url: string
    └── desc: string

GitHubDorkCategory
├── description: string
├── severity: string
├── cwe: string
├── context: string
└── queries[]
    ├── query: string
    └── github_url: string
```

## `VulnerabilityReportData`

Generado por `VulnerabilityReport.generate_json()`.

```text
VulnerabilityReportData
├── report_id: string              # VCT-YYYYMMDD-HHMM
├── generated_at: string           # ISO-8601 local
├── organization: string
├── target_url: string
├── researcher
│   ├── name: string
│   └── email: string
├── summary
│   ├── total_findings: integer
│   └── by_severity: map<string,integer>
└── findings: VulnerabilityFinding[]
```

### `VulnerabilityFinding`

| Campo | Tipo | Origen |
|---|---|---|
| `title` | string | Plantilla |
| `severity` | string | Plantilla |
| `cvss_score` | number | Plantilla |
| `cvss_vector` | string | Plantilla |
| `cwe` | string | Plantilla |
| `owasp` | string | Plantilla |
| `description` | string | Plantilla |
| `impact` | string | Plantilla |
| `reproduction` | string[] | Plantilla |
| `remediation` | string | Plantilla |
| `references` | string[] | Plantilla |
| `vuln_type` | string | Clave usada en `add_finding` |
| `affected_url` | string | Argumento o URL objetivo |
| `notes` | string | Argumento opcional |
| `finding_id` | string | `<report_id>-NN` |

Los hallazgos se ordenan por severidad al serializar, sin alterar el orden interno de inserción.

## Modelo de notificación

Las funciones de `notification_templates.py` no producen JSON. Reciben valores escalares y una lista de hallazgos con, como mínimo, `severity` y `title`; la divulgación pública consulta además opcionalmente `cvss_score` y `cwe`. El resultado es un string formateado.

## Relaciones del dominio

```text
Objetivo autorizado
    ├── genera consultas -> DorkSet
    ├── recibe GET ------> HeaderAnalysis
    └── contextualiza ---> VulnerabilityReportData

Regla de secreto + archivo local -> SecretFinding -> SecretScanResult

VulnerabilityFinding[] + identidad del investigador -> Notificación
```

Para el vocabulario canónico y los límites funcionales, véanse [[00-Indice]] y [[01-Arquitectura]].

