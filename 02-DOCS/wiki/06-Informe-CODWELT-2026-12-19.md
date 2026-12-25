---
id: okf/vibe-security-toolkit/audits/codwelt-2026-12-19
type: security-assessment
title: Evaluación pasiva profunda de codwelt.com — 2026-12-19
status: current
---

# Evaluación pasiva profunda de codwelt.com — 2026-12-19

## Resultado

La página principal obtuvo un riesgo heurístico **MEDIUM (35/100)** en
`header_analyzer.py`. No se confirmaron vulnerabilidades explotables dentro del
alcance pasivo, pero sí cinco riesgos potenciales y tres observaciones técnicas
accionables:

1. Faltan cinco cabeceras de seguridad (`Strict-Transport-Security`,
   `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`,
   `Permissions-Policy`) y `Content-Security-Policy` solo incluye
   `upgrade-insecure-requests`.
2. Ninguno de los 36 scripts externos usa SRI (`integrity=`); `axios` se carga
   sin versión fijada desde `cdn.jsdelivr.net` y `jquery.mask.min.js` desde
   `raw.githubusercontent.com`.
3. `_dmarc.codwelt.com` está en `p=none` y el SPF termina en `~all`.
4. La portada realiza hotlinking de un recurso externo ajeno
   (`www.davidsonsilva.com.br/.../load.gif`) y consulta
   `extreme-ip-lookup.com/json/`.
5. Se divulgan versiones y rutas en cabeceras (`X-Powered-By: PHP/8.4.29`,
   `x-seraph-accel-cache: 2.32.1`, `platform: hostinger`, `panel: hpanel`),
   544 rutas en `/wp-json/` y un HTML de portada de ~920 KB (159 `data:` URIs,
   66 `<style>`, 39 `<script>` inline, `codiIntlTel` duplicado y 3 etiquetas
   de Google Site Kit). Como punto positivo, `/wp-json/wp/v2/users` devuelve
   `403 Forbidden` y TLS 1.2/1.3 están activos.

## Artefactos

En `vibe-security-toolkit/reports/codwelt-2026-12-19/`:

- `security-report.html` — informe autocontenido en HTML con recomendaciones;
- `responsible_disclosure_report.md` — resumen ejecutivo y mensaje listo para enviar;
- `header_analysis.json` — salida original de `header_analyzer.py`;
- `homepage-analysis.json` y `homepage-secret-scan.json` — análisis de HTML y `ci_secret_check.py`;
- `dorks.json`, `dorks_report.md`, `github_secrets_dorks.json`, `github_secrets_dorks.md` — dorks OSINT y GitHub;
- `vulnerability_report.json`, `vulnerability_report.md`, `notification.txt` — salidas de plantilla del toolkit;
- `response-headers.txt`, `http-redirect-chain.txt`, `tls-certificate.txt`, `dns-records.txt`, `robots.txt`, `sitemap_index.xml`, `wp-json-root.json`, `wp-json-users.json`, `llms.txt`, `homepage.html` — evidencia pasiva capturada.
