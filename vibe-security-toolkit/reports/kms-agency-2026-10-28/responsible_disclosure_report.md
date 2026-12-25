# Reporte de seguridad — KMS Agency

**Objetivo evaluado:** `https://kms-agency.com/`  
**Fecha de observación:** 2026-10-28 (America/Bogota)  
**Método:** revisión pasiva de una respuesta HTTP pública. Se realizó una sola petición GET, sin autenticación, evasión de controles, envío de formularios ni modificación de datos.  
**Estado:** hallazgo preliminar de endurecimiento; cualquier prueba activa requiere autorización.

## Resumen ejecutivo

La página principal responde correctamente mediante HTTPS y cuenta con HSTS, protección contra MIME sniffing y una política de referrer apropiada. No se observó una configuración CORS abierta ni cookies sin los atributos básicos de seguridad.

La respuesta no incluye una Content Security Policy ni protección explícita contra framing. Esto reduce la defensa en profundidad del navegador y podría permitir que la página sea embebida por un sitio externo. No se confirmó XSS, robo de información, ejecución de acciones sensibles ni una explotación de clickjacking, por lo que se propone severidad baja.

## Hallazgo 1 — Ausencia de CSP y protección contra framing

**Severidad propuesta:** Baja  
**CWE:** CWE-693 / CWE-1021  
**Estado:** Confirmado en la respuesta observada

### Evidencia

La respuesta HTTP 200 no incluyó:

- `Content-Security-Policy`
- `X-Frame-Options`
- `Permissions-Policy`

Sí incluyó los siguientes controles:

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Cache-Control: no-cache, must-revalidate, max-age=0
```

### Impacto

- Sin `frame-ancestors` en CSP ni `X-Frame-Options`, otro origen podría intentar mostrar la página dentro de un frame y superponer elementos engañosos.
- Sin CSP se pierde una capa de mitigación ante inyecciones de contenido. La ausencia de este header no demuestra que exista XSS.
- Sin `Permissions-Policy`, el navegador conserva sus permisos predeterminados para funciones que quizá el sitio no necesite.

No se probaron interacciones, formularios ni acciones sensibles, de modo que no existe evidencia de impacto más allá de la falta de defensa en profundidad.

### Recomendación

Definir una CSP adaptada a los recursos reales del sitio. Como punto de partida:

```http
Content-Security-Policy: default-src 'self'; frame-ancestors 'none'; object-src 'none'; base-uri 'self'; form-action 'self'
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

Si la página debe poder ser embebida, reemplazar `frame-ancestors 'none'` por los orígenes autorizados. Para reducir el riesgo de bloquear recursos legítimos, desplegar primero la política como `Content-Security-Policy-Report-Only`, revisar los reportes y luego hacerla obligatoria.

Como compatibilidad adicional para navegadores antiguos puede añadirse:

```http
X-Frame-Options: DENY
```

## Controles observados correctamente

- HSTS durante un año e inclusión de subdominios.
- `X-Content-Type-Options: nosniff`.
- `Referrer-Policy: strict-origin-when-cross-origin`.
- No se observó `Access-Control-Allow-Origin: *`.
- La cookie de mitigación de Cloudflare `__cf_bm` incluye `Secure`, `HttpOnly` y `SameSite=None`. Este último valor es coherente con ciertos flujos de protección de Cloudflare y no constituye por sí solo una vulnerabilidad.

## Observaciones informativas

- `Server: cloudflare` identifica al proveedor CDN, pero no revela una versión vulnerable.
- `CF-RAY` es un identificador normal de trazabilidad de Cloudflare.
- `x-deployment-id` expone un identificador interno de despliegue. No se demostró que permita acceder a recursos, predecir secretos o alterar el servicio; se recomienda retirarlo si no es necesario para soporte o diagnóstico.
- `Cache-Control: no-cache, must-revalidate, max-age=0` exige revalidación, pero no equivale a `no-store`. Las respuestas que incluyan datos privados deberían usar `Cache-Control: no-store`.

## Limitaciones y siguientes pasos autorizados

Esta revisión no analizó formularios, paneles administrativos, autenticación, APIs, dependencias JavaScript, lógica de negocio, autorización, carga de archivos ni infraestructura de origen. No se intentaron técnicas para evadir Cloudflare.

Con autorización escrita y un alcance definido, las validaciones prioritarias serían:

1. Comprobar de forma inocua si el sitio puede ser embebido por un origen externo y si existen acciones sensibles susceptibles a clickjacking.
2. Construir una CSP compatible con los scripts, estilos, fuentes e integraciones realmente utilizados.
3. Revisar formularios públicos: validación, CSRF, rate limiting y tratamiento de datos personales.
4. Evaluar controles de autenticación y autorización únicamente con cuentas de prueba proporcionadas por el propietario.
5. Verificar que respuestas privadas o personalizadas no sean almacenadas por cachés compartidas.

## Evidencia técnica adjunta

La captura estructurada se conserva en `header_analysis.json`. El score automático del toolkit fue `31/100 (MEDIUM)`, pero no debe presentarse como severidad final: asigna peso alto a la ausencia de CSP sin considerar que no se confirmó ninguna inyección o acción explotable.

## Texto sugerido para notificación

**Asunto:** Divulgación responsable: encabezados de seguridad ausentes en `kms-agency.com`

Hola, equipo de KMS Agency:

Durante una revisión pasiva de la página pública observé que la respuesta no incluye Content Security Policy ni protección explícita contra framing. No intenté acceder a sistemas restringidos, evadir Cloudflare, enviar formularios ni modificar datos. Adjunto evidencia y recomendaciones. Propongo severidad baja porque no confirmé una explotación ni exposición de información.

¿Podrían indicarme el canal autorizado para compartir detalles adicionales y si disponen de una política de divulgación responsable?

Saludos.
