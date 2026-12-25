# Contrato de tarea — evaluación pasiva de inscolsst.com

## Objetivo

Evaluar de forma no destructiva la configuración pública de seguridad de
`https://inscolsst.com/` y entregar un informe autocontenido en HTML, acompañado
por la evidencia estructurada producida por el toolkit.

## Alcance autorizado para esta tarea

- Una solicitud HTTP del analizador de cabeceras del toolkit.
- Consultas públicas y pasivas de DNS, TLS y redirecciones HTTP.
- Inspección de recursos que carga públicamente la página principal.
- No se realizarán explotación, autenticación, fuerza bruta, fuzzing, escaneo de
  puertos, enumeración agresiva ni modificación del objetivo.

## Criterios de aceptación

- [x] Se conserva la salida JSON original del analizador de cabeceras.
- [x] El informe HTML distingue observaciones, riesgos potenciales y
      vulnerabilidades confirmadas.
- [x] Cada hallazgo incluye evidencia, impacto, recomendación y prioridad.
- [x] El informe documenta alcance, fecha, metodología y limitaciones.
- [x] El HTML es autocontenido y puede abrirse localmente sin dependencias.
- [x] La documentación viva registra el análisis y la brecha de generación HTML.
- [x] Las verificaciones disponibles del repositorio terminan correctamente.

## Fuera de alcance

- Confirmar vulnerabilidades mediante payloads o explotación.
- Auditar rutas autenticadas, código fuente privado, infraestructura interna o
  dependencias del servidor.
- Afirmar cumplimiento normativo o ausencia total de vulnerabilidades.
