---
id: okf/vibe-security-toolkit/index
type: index
title: Vibe Security Toolkit — Índice
status: current
---

# Vibe Security Toolkit

Mapa de conocimiento del repositorio `vibe-security-toolkit`, elaborado a partir del código y la configuración versionados. El código fuente está en el subdirectorio `vibe-security-toolkit/` dentro de la raíz Git.

## Navegación

- [[01-Arquitectura|Arquitectura]] — stack real, límites, componentes y flujos.
- [[02-Modulos|Módulos]] — responsabilidades, interfaces CLI, entradas y salidas.
- [[03-Endpoints-y-Modelos|Endpoints y modelos]] — ausencia de API propia y contratos de datos JSON.
- [[04-Problemas-Conocidos|Problemas conocidos]] — brechas verificadas entre código, README y CI.
- [[05-Informe-INSCOLSST-2026-11-05|Evaluación pasiva de inscolsst.com]] — alcance, resultado y artefactos del informe del 5 de noviembre de 2026.

## Resumen ejecutivo

Vibe Security Toolkit es una colección de siete scripts CLI de Python orientados a seguridad defensiva y divulgación responsable. Sus capacidades reales son:

1. escaneo local de archivos mediante expresiones regulares para detectar secretos y configuraciones inseguras;
2. análisis pasivo de cabeceras HTTP mediante una petición `GET`;
3. generación de consultas manuales para Google y GitHub Code Search;
4. generación de reportes Markdown/JSON y plantillas de notificación;
5. orquestación de demostración de los módulos anteriores;
6. integración declarativa con GitHub Actions, GitLab CI y Gitleaks.

No es una aplicación web ni un servicio. No incluye Next.js, Node.js, servidor HTTP, API propia, base de datos, ORM, migraciones, autenticación, colas ni contenedores. Tampoco existe un paquete Python instalable ni un archivo de dependencias; el código usa únicamente la biblioteca estándar.

## Stack real

| Capa | Tecnología verificada | Uso |
|---|---|---|
| Runtime | Python 3; CI fija Python 3.11 | Scripts CLI y librerías importables por archivo |
| CLI | `argparse` | Parámetros y ayuda de los siete ejecutables |
| HTTP cliente | `urllib.request` / `urllib.error` | Una petición `GET` en el analizador de cabeceras |
| Datos | `dict`, listas, JSON, Markdown y texto plano | Datos en memoria y artefactos locales |
| Persistencia | `pathlib.Path` | Escritura de reportes a directorios locales |
| Detección | `re` y Gitleaks | Patrones locales y escaneo de historial en CI |
| CI/CD | GitHub Actions y GitLab CI | Escaneo de secretos en `push` y pull/merge request |
| Configuración | YAML y TOML | Pipelines y reglas de Gitleaks |

## Fuentes de verdad analizadas

- `vibe-security-toolkit/*.py` — implementación efectiva.
- `vibe-security-toolkit/.github/workflows/security-scan.yml` — pipeline GitHub.
- `vibe-security-toolkit/.gitlab-ci.yml` — pipeline GitLab.
- `vibe-security-toolkit/.gitleaks.toml` — reglas de secretos.
- `vibe-security-toolkit/README.md` — intención declarada; contiene diferencias frente al código registradas en [[04-Problemas-Conocidos]].

## Estado de la evidencia

- Los siete archivos Python se validaron sintácticamente mediante `ast.parse`.
- Las interfaces documentadas se contrastaron con la salida real de `--help`.
- No se ejecutaron escaneos contra objetivos externos ni se generaron reportes de aplicación.
- No hay suite de pruebas automatizadas en el repositorio.

## Términos canónicos

- **Hallazgo:** coincidencia o condición de riesgo producida por un módulo; no implica por sí sola una vulnerabilidad confirmada.
- **Dork:** consulta generada para ejecución manual en un motor de búsqueda.
- **Reporte:** representación local Markdown o JSON de datos de investigación o demostración.
- **Objetivo:** dominio, URL, organización, usuario o repositorio que delimita una investigación autorizada.
- **Workflow de demostración:** orquestador local con hallazgos hipotéticos; no es un motor integrado de validación.

