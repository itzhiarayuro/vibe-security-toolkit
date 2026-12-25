---
id: okf/vibe-security-toolkit/known-issues
type: known-issues
title: Vibe Security Toolkit — Problemas conocidos
status: current
---

# Problemas conocidos

Esta página registra problemas observables por inspección estática. No afirma que exista una vulnerabilidad explotable; distingue fallos funcionales, brechas documentales y riesgos de diseño.

## Prioridad alta

### OKF-VST-001 — Rutas de Gitleaks incompatibles con el layout del repositorio

**Estado:** abierto  
**Evidencia:** la raíz Git contiene el subdirectorio `vibe-security-toolkit/`, donde está `.gitleaks.toml`. Los jobs ejecutan Gitleaks con `--config .gitleaks.toml` desde la raíz del checkout.

**Impacto:** el job puede no encontrar la configuración. Además, el allowlist TOML mezcla rutas con y sin el prefijo del subdirectorio, por lo que su comportamiento depende del directorio de ejecución.

**Mitigación documental:** ejecutar desde el subdirectorio o pasar la ruta completa de configuración y revisar las rutas allowlisted.

### OKF-VST-002 — Artifact JUnit de GitLab no se genera

**Estado:** abierto  
**Evidencia:** `.gitlab-ci.yml` declara `artifacts.reports.junit: gitleaks-report.xml`, pero el comando `gitleaks detect` no incluye una opción que escriba ese archivo.

**Impacto:** GitLab no puede publicar el reporte JUnit esperado y puede emitir errores/avisos de artifact inexistente.

### OKF-VST-003 — Los reportes pueden exponer secretos detectados

**Estado:** abierto  
**Evidencia:** `ci_secret_check.py` almacena `line.strip()` o un fragmento alrededor de la coincidencia en `snippet`; la salida JSON se conserva como artifact de CI durante 30 días. No existe una función general de redacción.

**Impacto:** una credencial encontrada puede copiarse a logs o artifacts, ampliando su exposición.

### OKF-VST-004 — No hay pruebas automatizadas

**Estado:** abierto  
**Evidencia:** no existen directorios o archivos de tests ni configuración de pytest/unittest. CI ejecuta escáneres, no pruebas del toolkit.

**Impacto:** cambios en regex, scores, formatos JSON y plantillas pueden romper contratos sin detección temprana.

## Prioridad media

### OKF-VST-005 — El README describe capacidades no implementadas

**Estado:** abierto

| Afirmación | Comportamiento real |
|---|---|
| Uso de `requests` | Se usa `urllib` de biblioteca estándar |
| Escaneo de commits/diffs | Solo se recorre el árbol de trabajo; Gitleaks cubre historial en CI |
| Enumeración de subdominios, puertos y tecnologías | `osint_scanner.py` solo genera Google dorks |
| Reportes Markdown, HTML y JSON | No existe generador HTML |
| `report_generator.py --input ...` | La CLI no acepta `--input`; genera hallazgos de demostración |
| Comandos desde la raíz | Los scripts están dentro de `vibe-security-toolkit/` |

**Impacto:** operadores pueden esperar cobertura inexistente o ejecutar comandos inválidos.

### OKF-VST-006 — No existe manifiesto de runtime o versión mínima comprobable

**Estado:** abierto  
**Evidencia:** no hay `pyproject.toml`, `requirements.txt`, `setup.py`, lockfile ni archivo de versión de Python. El README dice Python 3.8+, mientras CI usa 3.11.

**Impacto:** instalación, compatibilidad y reproducción dependen del entorno del operador.

### OKF-VST-007 — Modelos sin validación ni versionado

**Estado:** abierto  
**Evidencia:** los contratos son diccionarios libres y no incluyen `schema_version`.

**Impacto:** consumidores externos no pueden detectar de forma fiable campos faltantes o cambios incompatibles.

### OKF-VST-008 — Manejo de múltiples `Set-Cookie` incompleto

**Estado:** abierto  
**Evidencia:** las cabeceras se convierten a `dict(response.headers)` y `_check_cookies` procesa un único valor por clave.

**Impacto:** respuestas con varias cookies pueden perder valores o evaluar solo una cookie, dejando flags inseguros sin reportar.

### OKF-VST-009 — Fallos HTTP no producen estado de proceso fallido

**Estado:** abierto  
**Evidencia:** `header_analyzer.py` captura `HTTPError`, `URLError` y excepciones generales dentro del JSON, pero `main()` termina normalmente.

**Impacto:** una automatización puede interpretar como exitosa una ejecución que no analizó el objetivo.

### OKF-VST-010 — Artefactos de distintos módulos no están integrados

**Estado:** abierto  
**Evidencia:** `example_workflow.py` guarda el análisis real de cabeceras, pero añade al reporte tres hallazgos hipotéticos fijos. `report_generator.py` tampoco acepta JSON de entrada.

**Impacto:** el reporte consolidado puede confundirse con resultados observados aunque sea demostrativo.

## Prioridad baja

### OKF-VST-011 — Codificación de URLs de búsqueda parcial

**Estado:** abierto  
**Evidencia:** Google reemplaza espacios por `+`; GitHub reemplaza espacios y comillas manualmente. No se usa `urllib.parse.urlencode` o `quote_plus`.

**Impacto:** scopes, nombres o consultas con caracteres reservados pueden generar enlaces inválidos o con significado alterado.

### OKF-VST-012 — IDs de reporte pueden colisionar

**Estado:** abierto  
**Evidencia:** `report_id` usa fecha y minuto (`VCT-YYYYMMDD-HHMM`) sin aleatoriedad ni contador.

**Impacto:** dos reportes creados en el mismo minuto reciben el mismo prefijo de IDs.

### OKF-VST-013 — Creación de directorios no siempre admite padres ausentes

**Estado:** abierto  
**Evidencia:** los CLIs individuales usan `Path.mkdir(exist_ok=True)`; solo `example_workflow.py` usa `parents=True`.

**Impacto:** una ruta de salida anidada cuyo padre no exista falla en los módulos individuales.

### OKF-VST-014 — El allowlist del escáner puede ocultar coincidencias reales

**Estado:** abierto  
**Evidencia:** si cualquier patrón allowlisted aparece en una línea, se omite la línea completa antes de evaluar reglas.

**Impacto:** una línea que contenga a la vez un marcador como `example` y un secreto real puede producir un falso negativo.

### OKF-VST-015 — El analizador evalúa presencia, no calidad completa

**Estado:** abierto  
**Evidencia:** las cabeceras de seguridad presentes se consideran válidas sin analizar directivas; CORS solo detecta el valor exacto `*`; no se correlaciona HSTS con HTTPS ni cookies con contexto.

**Impacto:** configuraciones débiles pueden aparecer como presentes y reducir artificialmente el riesgo calculado.

## Limitaciones operativas conocidas

- Los dorks requieren ejecución y validación manual con autorización explícita.
- El escáner regex produce falsos positivos y falsos negativos; no valida si una credencial está activa.
- El score de cabeceras es heurístico y no equivale a CVSS.
- Las referencias y cifras escritas en catálogos/plantillas no se verifican en tiempo de ejecución.
- Los scripts usan hora local ingenua, sin zona horaria, en IDs y timestamps.
- `reports/` existe como contenido no versionado en el workspace; no forma parte del código analizado ni de los contratos oficiales.

## Ausencias que no son defectos por sí mismas

No hay Next.js, Node.js, base de datos, API, Docker o UI. Son límites del producto actual, no dependencias faltantes. Cualquier incorporación futura debería actualizar [[01-Arquitectura]], [[02-Modulos]] y [[03-Endpoints-y-Modelos]].

