# Reporte de seguridad — Omnivías

**Objetivo evaluado:** `https://omnivias-gilt.vercel.app/login`  
**Fecha de observación:** 2026-10-28 (America/Bogota)  
**Método:** revisión pasiva de una respuesta HTTP pública, sin autenticación, fuerza bruta, evasión de controles ni modificación de datos.  
**Estado:** hallazgos preliminares; requieren validación y autorización antes de realizar pruebas activas.

## Resumen ejecutivo

La ruta pública `/login` responde correctamente mediante HTTPS y aplica HSTS. No se encontró evidencia de un mecanismo para eludir la autenticación ni de acceso no autorizado.

Sí se observó ausencia de varios encabezados de endurecimiento. El hallazgo de mayor interés es la falta simultánea de una Content Security Policy emitida por el servidor y de protección explícita contra framing, lo que aumenta la exposición ante clickjacking y reduce la defensa en profundidad frente a inyecciones en el navegador. La existencia e impacto real deben validarse dentro de un alcance autorizado.

El valor `Access-Control-Allow-Origin: *` corresponde al documento HTML estático de login. Por sí solo no demuestra exposición de datos ni constituye un bypass de autenticación. Debe revisarse por separado en endpoints API que devuelvan información sensible.

## Hallazgo 1 — Protección de navegador incompleta en `/login`

**Severidad propuesta:** Baja (defensa en profundidad)  
**CWE:** CWE-693 / CWE-1021  
**Estado:** Confirmado en la respuesta observada

### Evidencia

La respuesta HTTP 200 no incluyó:

- `Content-Security-Policy`
- `X-Frame-Options`
- `X-Content-Type-Options`
- `Referrer-Policy`
- `Permissions-Policy`

Sí incluyó:

```http
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
Cache-Control: public, max-age=0, must-revalidate
```

### Impacto

- Sin `frame-ancestors` en CSP ni `X-Frame-Options`, un tercero podría intentar mostrar el login dentro de un frame y construir una interfaz engañosa. No se validó una explotación ni una acción sensible.
- Sin CSP se pierde una capa de mitigación ante XSS; esto no prueba que exista XSS.
- Los demás encabezados reducen riesgos secundarios de MIME sniffing, filtración de referencias y uso innecesario de APIs del navegador.

### Recomendación

Aplicar los encabezados desde Vercel o desde la aplicación, por ejemplo:

```http
Content-Security-Policy: default-src 'self'; frame-ancestors 'none'; object-src 'none'; base-uri 'self'; form-action 'self'
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

Si la aplicación necesita ser embebida, sustituir `frame-ancestors 'none'` por una lista explícita de orígenes autorizados. La CSP completa debe adaptarse a los recursos reales de la aplicación y probarse primero con `Content-Security-Policy-Report-Only`.

## Observación 2 — CORS abierto en el HTML estático

**Severidad propuesta:** Informativa  
**Estado:** Confirmado, sin impacto demostrado

### Evidencia

```http
Access-Control-Allow-Origin: *
Content-Type: text/html; charset=utf-8
```

### Evaluación

Permitir lectura cross-origin de un documento público no expone por sí mismo información protegida. No se observaron `Access-Control-Allow-Credentials: true`, cookies de sesión ni datos privados en esta respuesta. No debe reportarse como vulnerabilidad de severidad media sin demostrar que un endpoint sensible acepta orígenes no confiables y entrega datos de otro usuario.

### Recomendación

Eliminar el wildcard si no es necesario. Revisar especialmente endpoints `/api/*`, respuestas autenticadas y operaciones que modifiquen estado, dentro de un pentest autorizado.

## Observaciones informativas

- `Server: Vercel` identifica el proveedor, pero no revela una versión vulnerable; su impacto es mínimo.
- `Cache-Control: public, max-age=0, must-revalidate` es habitual para un HTML estático. Las respuestas autenticadas o que contengan datos personales deberían usar `Cache-Control: no-store`.
- La política CSP que contiene dominios de LastPass, Microsoft, Okta y Google aportada desde DevTools parece pertenecer a una extensión del navegador. No estuvo presente en la respuesta HTTP capturada y no se atribuye al sitio.
- `X-Vercel-Id`, `Age`, `ETag` y `Last-Modified` son metadatos normales de CDN; no se identificó impacto de seguridad directo.

## Limitaciones y siguientes pasos autorizados

Esta revisión no probó credenciales, restablecimiento de contraseña, MFA, autorización entre usuarios, IDOR/BOLA, rate limiting, sesiones, CSRF, APIs ni lógica de negocio. Para evaluar la seguridad del acceso se necesita autorización escrita, cuentas de prueba y un alcance que identifique dominios, endpoints, horarios y técnicas permitidas.

Con autorización, las pruebas prioritarias serían:

1. Controles de enumeración y rate limiting en login y recuperación de contraseña.
2. Gestión de sesión: rotación de identificadores, expiración, logout y atributos de cookies.
3. Autorización horizontal y vertical usando exclusivamente cuentas de prueba.
4. CORS en endpoints API con datos o acciones sensibles.
5. Validación de clickjacking mediante una prueba inocua, sin capturar credenciales.

## Evidencia técnica adjunta

El resultado bruto del analizador se conserva en `header_analysis.json/header_analysis.json`. El score automático de 45/100 no debe presentarse como una métrica de riesgo definitiva: sobrevalora la ausencia de CSP y el CORS wildcard sin considerar el contexto del contenido estático.

## Texto sugerido para notificación

**Asunto:** Divulgación responsable: encabezados de seguridad ausentes en `omnivias-gilt.vercel.app/login`

Hola, equipo de Omnivías:

Durante una revisión pasiva de la ruta pública de inicio de sesión observé que la respuesta no incluye CSP ni protección explícita contra framing, además de otros encabezados de endurecimiento. No intenté acceder a cuentas, eludir autenticación ni modificar datos. Adjunto evidencia, impacto acotado y recomendaciones. La severidad que propongo es baja porque no confirmé una explotación ni exposición de información.

¿Podrían confirmar el canal autorizado para compartir detalles adicionales y si cuentan con una política o programa de divulgación responsable?

Saludos.
