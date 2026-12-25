# Informe de Evaluación Pasiva y Recomendaciones — codwelt.com

- **Objetivo:** `https://codwelt.com/`
- **Fecha:** 2026-12-19
- **Metodología:** Evaluación pasiva no destructiva con `vibe-security-toolkit` (`header_analyzer.py`, `ci_secret_check.py`, `osint_scanner.py`, `github_secrets_dorks.py`) + inspección pasiva HTTP, TLS, DNS, `robots.txt`, `sitemap_index.xml`, `/wp-json/` y recursos públicos de portada.
- **Score heurístico (`header_analyzer.py`):** `MEDIUM (35/100)`
- **Estado:** Sin vulnerabilidades explotables confirmadas dentro del alcance pasivo; se identificaron riesgos potenciales de endurecimiento, cadena de suministro frontend, correo (DMARC/SPF) y sobrecarga de HTML/plugins.

---

## Resumen de hallazgos y recomendaciones

| ID | Clasificación | Prioridad | Hallazgo |
|---|---|---|---|
| COD-01 | Riesgo potencial | Alta | Cabeceras de seguridad faltantes (`HSTS`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`) y `Content-Security-Policy` limitada solo a `upgrade-insecure-requests`. |
| COD-02 | Riesgo potencial | Alta | Cadena de suministro frontend sin SRI (`integrity=`): 0 de 36 scripts externos usan SRI; `axios` sin versión fijada (`cdn.jsdelivr.net/npm/axios/dist/axios.min.js`); script cargado desde `raw.githubusercontent.com`. |
| COD-03 | Riesgo potencial | Alta | DMARC en modo monitoreo (`p=none`) y SPF suave (`~all`), sin bloqueo real frente a suplantación de correo (`spoofing`/`phishing`). |
| COD-04 | Riesgo potencial | Media | Hotlinking de recurso externo ajeno (`www.davidsonsilva.com.br/.../load.gif`) y petición geo-IP externa (`extreme-ip-lookup.com/json/`) en carga de página. |
| COD-05 | Observación / Riesgo | Media | Divulgación de stack y rutas internas en cabeceras (`X-Powered-By: PHP/8.4.29`, `x-seraph-accel-cache: 2.32.1` con `dscFile`, `platform: hostinger`, `panel: hpanel`, `x-turbo-charged-by: LiteSpeed`). |
| COD-06 | Observación | Media | Exposición de 544 rutas / 33 namespaces en `/wp-json/` y versiones en `<meta name="generator">` (`WordPress 7.2`, `Elementor 4.4.3`, `Site Kit 1.194.0`). Nota positiva: `/wp-json/wp/v2/users` devuelve `403 Forbidden`. |
| COD-07 | Observación | Media | Sobrecarga de HTML en portada (~920 KB): 159 `data:` URIs (363,5 KB), 66 `<style>` inline (217,2 KB), 39 `<script>` inline (91,4 KB), 36 scripts externos, variable `codiIntlTel` duplicada y 3 etiquetas de Google Site Kit. |
| COD-08 | Observación | Baja | Ausencia de `/.well-known/security.txt` (HTTP 404) y registros DNS TXT duplicados/antiguos de verificación. |

---

## Mensaje sugerido para enviar al equipo de Codwelt

> Hola equipo de Codwelt,
>
> Realicé una revisión pasiva y no destructiva de la configuración pública de `https://codwelt.com/` (cabeceras HTTP, TLS, DNS, recursos públicos y HTML de portada) y quiero compartirles algunas recomendaciones prácticas para endurecer seguridad, limpiar carga innecesaria en portada y reducir superficie de ataque:
>
> 1. **Cabeceras de seguridad (Cloudflare / LiteSpeed):** Faltan `Strict-Transport-Security`, `X-Frame-Options` (o `frame-ancestors` en CSP), `X-Content-Type-Options: nosniff`, `Referrer-Policy` y `Permissions-Policy`. Actualmente `Content-Security-Policy` solo tiene `upgrade-insecure-requests`.
> 2. **Scripts externos y cadena de suministro:** Ninguno de los 36 scripts externos usa `integrity` (SRI). Además, se carga `axios` sin versión fijada (`cdn.jsdelivr.net/npm/axios/dist/axios.min.js`) y `jquery.mask.min.js` directamente desde `raw.githubusercontent.com`. Conviene fijar versiones exactas, servirlos localmente o desde CDN confiable con SRI.
> 3. **Recursos externos ajenos y limpieza ("basura" en portada):** El HTML de portada pesa ~920 KB (incluyendo 363 KB en 159 `data:` URIs, 217 KB de CSS inline, 91 KB de JS inline, `codiIntlTel` duplicado y 3 scripts de medición de Google Site Kit). Además, el CSS referencia un `load.gif` alojado en un dominio externo ajeno (`www.davidsonsilva.com.br`) y `codiIntlTel` consulta `extreme-ip-lookup.com/json/`. Se recomienda alojar el GIF localmente, eliminar duplicados/recursos sin uso y revisar qué plugins realmente necesitan inyectar código en portada.
> 4. **Divulgación de servidor y WordPress:** Se exponen `X-Powered-By: PHP/8.4.29`, `platform: hostinger`, `panel: hpanel`, `x-seraph-accel-cache: 2.32.1` (incluyendo ruta de caché `dscFile`), meta `generator` y 544 rutas en `/wp-json/` (aunque `/wp-json/wp/v2/users` sí está bien bloqueado con `403`). Conviene ocultar `X-Powered-By`, desactivar cabeceras de depuración de Seraphinite Accelerator, retirar meta `generator` y restringir endpoints REST que no usen usuarios anónimos (ej. `setupWizard`, `wp-site-health`, `elementor-mcp-composer`).
> 5. **Correo (DMARC/SPF) y `security.txt`:** `_dmarc.codwelt.com` está en `p=none` y SPF en `~all`; pasar gradualmente a `p=quarantine` / `p=reject` y `-all` protege mejor contra suplantación. También se recomienda publicar `/.well-known/security.txt`.
>
> Adjunto el informe HTML completo con la evidencia técnica y los pasos recomendados.
