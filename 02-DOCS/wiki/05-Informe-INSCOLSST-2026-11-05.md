---
id: okf/vibe-security-toolkit/audits/inscolsst-2026-11-05
type: security-assessment
title: Evaluación pasiva de inscolsst.com — 2026-11-05
status: current
---

# Evaluación pasiva de inscolsst.com — 2026-11-05

## Resultado

La página principal obtuvo un riesgo heurístico **LOW (5/100)** en
`header_analyzer.py`. Se observaron las siete cabeceras del catálogo del
toolkit y no se confirmó una vulnerabilidad explotable dentro del alcance.

Las mejoras propuestas son retirar `'unsafe-inline'` de la CSP, evaluar
`includeSubDomains` para HSTS, habilitar TLS 1.3 y suprimir la identificación
genérica `Server: Apache`. Las tres primeras son endurecimiento o modernización;
la última es informativa.

## Artefactos

Los artefactos se encuentran en
`vibe-security-toolkit/reports/inscolsst-2026-11-05/`:

- `security-report.html` — informe autocontenido para entrega;
- `header_analysis.json` — salida original del toolkit;
- `response-headers.txt` — cabeceras observadas con `curl`;
- `tls-certificate.txt` — identidad, emisor, vigencia y SAN del certificado;
- `dns-addresses.txt` — resolución observada;
- `homepage.html` — captura puntual de la página pública revisada.

## Alcance y límites

La evaluación fue no destructiva: página principal, redirección HTTPS,
cabeceras y TLS público. No incluyó explotación, fuerza bruta, fuzzing, escaneo
de puertos, autenticación, pagos, campus externo ni infraestructura interna.
El score es heurístico y no equivale a CVSS ni a una auditoría completa.

## Nota sobre HTML

El informe HTML se preparó como artefacto autocontenido. El toolkit todavía no
implementa un generador HTML reutilizable, tal como registra
[[04-Problemas-Conocidos#OKF-VST-005 — El README describe capacidades no implementadas]].
