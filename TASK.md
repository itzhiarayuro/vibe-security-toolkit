# Contrato de tarea — evaluación pasiva profunda de codwelt.com

## Objetivo

Evaluar de forma no destructiva y a profundidad la configuración pública de
seguridad de `https://codwelt.com/` utilizando `vibe-security-toolkit`, y
entregar un informe autocontenido en HTML con recomendaciones accionables para
el propietario, acompañado de la evidencia estructurada producida por el toolkit
y los análisis pasivos complementarios.

## Alcance autorizado para esta tarea

- Ejecución de los módulos del toolkit:
  - `header_analyzer.py` sobre `https://codwelt.com/`
  - `osint_scanner.py` para `codwelt.com` / `Codwelt`
  - `github_secrets_dorks.py` para `codwelt`
  - `report_generator.py` y `notification_templates.py` para reporte y divulgación responsable
- Consultas públicas y pasivas de DNS, TLS/SSL, redirecciones HTTP, cookies,
  `robots.txt`, `sitemap.xml` y recursos estáticos/JS cargados públicamente en
  la página principal.
- Consultas OSINT públicas en buscadores web para detectar posibles exposiciones
  indexadas de `codwelt.com`.
- No se realizarán explotación, autenticación, fuerza bruta, fuzzing agresivo,
  escaneo de puertos ni modificación del objetivo.

## Criterios de aceptación

- [ ] Se conservan las salidas originales JSON/MD/TXT generadas por el toolkit en
      `vibe-security-toolkit/reports/codwelt-2026-12-19/`.
- [ ] Se incluye evidencia pasiva complementaria: cabeceras completas, cadena de
      redirecciones, certificado TLS/protocolos, registros DNS, `robots.txt`,
      `sitemap.xml`, inspección de recursos/JS públicos y hallazgos OSINT.
- [ ] El informe HTML autocontenido (`security-report.html`) distingue
      claramente observaciones, riesgos potenciales y vulnerabilidades
      confirmadas, con evidencia, impacto, recomendación priorizada y
      limitaciones.
- [ ] Se incluye plantilla de notificación / recomendaciones lista para enviar
      (`notification.txt` / `responsible_disclosure_report.md`).
- [ ] Se documenta la auditoría en `02-DOCS/wiki/` dentro del worktree.
- [ ] Las verificaciones del repositorio (`ci_secret_check.py`, `git diff --check`)
      terminan limpiamente.

## Fuera de alcance

- Confirmar vulnerabilidades mediante payloads o explotación.
- Auditar rutas autenticadas, paneles privados, código fuente privado o
  infraestructura interna.
- Afirmar cumplimiento normativo o ausencia total de vulnerabilidades.
