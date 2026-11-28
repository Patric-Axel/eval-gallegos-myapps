# Bitácora de IA

Esta bitácora registra qué se pidió al agente, qué propuso, qué se decidió y cómo se verificó. Agrega una entrada por paso y por cada error detectado.

## Plantilla

Copia este bloque para cada entrada:

```markdown
### Entrada N

- **Fecha:** AAAA-MM-DD
- **Paso del laboratorio:** (memoria del proyecto, plan, RED/GREEN o error detectado)
- **Prompt clave (literal):**
  > Pega aquí el prompt exacto.
- **Qué propuso el agente:** resumen breve.
- **Decisión:** aceptado / rechazado / ajustado. Por qué: ...
- **Cómo lo verifiqué:** comandos, pruebas y/o lectura del cambio.
```

## Entradas

### Entrada 1

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** memoria del proyecto (`AGENTS.md`)
- **Prompt clave (literal):**
  > Ajusta el archivo AGENTS.md de acuerdo con estas restricciones: comandos, archivos protegidos, solo biblioteca estándar, mensajes de error exactos, céntimos enteros y no cambiar tests para que pasen. Sin descripción archivo por archivo.
- **Qué propuso el agente:** una guía genérica en inglés con estructura de archivos y recomendaciones generales.
- **Decisión:** ajustado. La reescribí en español, quité el inventario de archivos y añadí las reglas concretas del ejercicio, incluido el orden RED antes de GREEN.
- **Cómo lo verifiqué:** revisé la guía completa y comprobé `python -m pytest` (10 tests pasan) y `python reporte.py` (muestra la tabla; funciones pendientes al inicio).

## Declaración de uso de IA

- **Modelo y proveedor:** GPT-6 de OpenAI, mediante Codex.
- **Qué hizo la IA:** revisó el repositorio, redactó y ajustó esta guía y la bitácora, y colaborará con las pruebas, la implementación y la verificación solicitadas.
- **Qué hice yo:** definí el alcance, las restricciones y el flujo TDD; revisaré las propuestas, los cambios y sus resultados antes de aceptarlos.
