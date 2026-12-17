<div align="center">

<img src="assets/incident-handler-icon.png" alt="Icono del diario del manejador de incidentes" width="220">

# Diario del Manejador de Incidentes

**Diario estructurado de respuesta a incidentes — Certificado Profesional de Ciberseguridad de Google**

[English](README.md) · **Español**

</div>

---

## Descripción general

Este repositorio contiene mi **Diario del Manejador de Incidentes** (*Incident Handler's Journal*), un registro estructurado de las actividades prácticas, investigaciones de incidentes y reflexiones realizadas durante el **Certificado Profesional de Ciberseguridad de Google**.

Cada entrada sigue la plantilla estándar de documentación de incidentes:

- **Descripción** — un resumen breve de la entrada.
- **Herramienta(s) utilizada(s)** — las herramientas de ciberseguridad empleadas.
- **Las 5 W** — *Quién, Qué, Cuándo, Dónde y Por qué* del incidente.
- **Notas adicionales** — preguntas abiertas, hallazgos y acciones de seguimiento.

El diario aplica la mentalidad de un respondedor de incidentes en cada escenario: entender qué ocurrió, evaluar el alcance y el impacto, y documentar los siguientes pasos para la contención, recuperación y prevención.

## Estructura del repositorio

```text
.
├── Incident-handler's-journal-.docx   # Documento original del diario (fuente principal)
├── README.md                          # Documentación en inglés
├── README.es.md                       # Documentación en español (este archivo)
└── assets/
    └── incident-handler-icon.png      # Icono de portada extraído del diario
```

## Marcos y conceptos

- **Ciclo de vida de respuesta a incidentes del NIST:** Preparación → Detección y Análisis → Contención, Erradicación y Recuperación → Actividad posterior al incidente.
- **Las 5 W:** documentación estructurada de incidentes (Quién, Qué, Cuándo, Dónde, Por qué).
- **Indicadores de compromiso (IOC):** hashes de archivos, dominios e IP de C2.
- **SIEM e IDS/IPS:** análisis centralizado de registros (Splunk) y detección de red basada en firmas (Suricata).

## Herramientas y habilidades

| Herramienta / Habilidad | Usada en |
| :--- | :--- |
| Documentación de incidentes y las 5 W | Entrada 1 |
| Redacción de firmas y análisis de alertas con Suricata (IDS/IPS) | Entrada 2 |
| Línea de comandos de Linux (`grep`, `jq`, `cat`) | Entrada 2 |
| Investigación de inteligencia de amenazas con hashes de archivos (VirusTotal) | Entrada 3 |
| Filtrado, correlación y búsqueda de anomalías en registros con SPL (Splunk) | Entrada 4 |

## Cómo usar este repositorio

El documento original **`Incident-handler's-journal-.docx`** es la fuente principal y puede abrirse con Microsoft Word, Google Docs, LibreOffice Writer o cualquier visor compatible con `.docx`. Los archivos README ofrecen un resumen rápido y navegable de su contenido en inglés y español.

## Notas

- Este es material educativo elaborado como parte del Certificado Profesional de Ciberseguridad de Google y compartido con fines de portafolio.
- Las entradas documentan escenarios simulados o de curso y laboratorios prácticos; no contienen datos reales de pacientes, organizaciones ni información confidencial.
