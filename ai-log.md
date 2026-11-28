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

### Entrada 2

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** plan para `devolver` y `calcular_multa`
- **Prompt clave (literal):**
  > Implementar `devolver` y `calcular_multa` de `prestamos.py` con TDD, una función a la vez.
- **Qué propuso el agente:** cubrir en `devolver` éxito, ID inexistente y duplicado; para multas, préstamo abierto, sin atraso, un día de atraso y multa limitada a S/ 10.00.
- **Decisión:** aceptado. El plan sigue los docstrings y asegura RED antes de cada GREEN; si la prueba del caso a tiempo detecta un error en `dias_de_atraso`, se demostrará y corregirá por separado.
- **Cómo lo verifiqué:** contrasté los casos con las reglas y límites de los docstrings antes de escribir implementación.

### Entrada 3

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** RED de `devolver`
- **Prompt clave (literal):**
  > Implementa primero las pruebas de `devolver`: éxito, préstamo inexistente y préstamo ya devuelto. No implementes la función todavía.
- **Qué propuso el agente:** tres pruebas en `test_prestamos.py`, una por cada regla del docstring.
- **Decisión:** aceptado. Las tres fallaron con `NotImplementedError`, que confirma RED; las diez pruebas existentes siguieron pasando.
- **Cómo lo verifiqué:** `python -m pytest` reportó 3 fallos esperados y 10 aprobados.

### Entrada 4

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** GREEN de `devolver`
- **Prompt clave (literal):**
  > Implementa `devolver` para que pasen los tests. No modifiques los tests.
- **Qué propuso el agente:** buscar el ID, rechazar devoluciones duplicadas y registrar/devolver el préstamo encontrado.
- **Decisión:** aceptado. La implementación conserva los mensajes literales del docstring y no altera los tests.
- **Cómo lo verifiqué:** `python -m pytest` y `python reporte.py`; revisaré también el diff antes del commit.

### Entrada 5

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** error detectado en `dias_de_atraso`
- **Prompt clave (literal):**
  > Corrige en su origen cualquier error provisto: primero agrega un test que lo demuestre, comprueba el fallo y no cambies el test para que pase.
- **Qué propuso el agente:** el reporte mostró 1 día de atraso en una devolución hecha exactamente en la fecha límite; el docstring dice que debe ser 0.
- **Decisión:** aceptado. Agregué un test específico para la igualdad de fechas y aislaré el arreglo en su commit `fix` antes de continuar con las multas.
- **Cómo lo verifiqué:** `python reporte.py` mostró el desfase; el nuevo `python -m pytest` debe fallar antes del arreglo.

### Entrada 6

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** fix de `dias_de_atraso`
- **Prompt clave (literal):**
  > Corrige el defecto en `dias_de_atraso` en su origen y deja intactas las pruebas.
- **Qué propuso el agente:** contar como cero los días cuando la devolución es en la fecha límite y usar la diferencia natural de días después del límite.
- **Decisión:** aceptado. El cambio hace que la igualdad dé 0 y el día siguiente dé 1, tal como especifica el docstring.
- **Cómo lo verifiqué:** el test que antes fallaba ahora pasa con `python -m pytest`; comprobé además el diff de la función.

### Entrada 7

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** RED de `calcular_multa`
- **Prompt clave (literal):**
  > Escribe pruebas para `calcular_multa`: errores y límites del docstring, incluido el máximo de 1000 céntimos. No modifiques `prestamos.py`.
- **Qué propuso el agente:** pruebas para préstamo no devuelto, devolución antes y en el límite, un día de atraso, el tope exacto y un valor por encima del tope.
- **Decisión:** aceptado. Los resultados esperados se derivan del docstring y de `dias_de_atraso`, ya corregido y probado; 20 días × 50 céntimos alcanzan el tope.
- **Cómo lo verifiqué:** `python -m pytest` debe mostrar fallos de `NotImplementedError` únicamente para la nueva función, antes de implementarla.

### Entrada 8

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** GREEN de `calcular_multa`
- **Prompt clave (literal):**
  > Implementa `calcular_multa` para que pasen los tests. No modifiques los tests.
- **Qué propuso el agente:** validar que haya devolución, calcular los días mediante `dias_de_atraso` y limitar la multiplicación entera al máximo configurado.
- **Decisión:** aceptado. El cálculo conserva unidades enteras en céntimos y respeta los mensajes del docstring.
- **Cómo lo verifiqué:** `python -m pytest`, `python reporte.py` y revisión del diff; luego registraré GREEN en un commit separado del RED.

### Entrada 9

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** RED de `renovar` (opcional)
- **Prompt clave (literal):**
  > Si queda tiempo, implementa `renovar` con TDD y un commit RED antes del GREEN, cubriendo las reglas de su docstring.
- **Qué propuso el agente:** casos de éxito en la fecha límite (extensión desde el límite anterior), ID inexistente, devolución previa, renovación repetida y préstamo vencido.
- **Decisión:** aceptado como trabajo opcional; las condiciones siguen exactamente el docstring.
- **Cómo lo verifiqué:** ejecutaré `python -m pytest` antes de la implementación y confirmaré que los cinco casos fallan por la función pendiente.

### Entrada 10

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** GREEN de `renovar` (opcional)
- **Prompt clave (literal):**
  > Implementa `renovar` según sus reglas, sin modificar los tests.
- **Qué propuso el agente:** aplicar las validaciones documentadas y sumar siete días al límite vigente, marcando `renovado`.
- **Decisión:** aceptado. La renovación en la fecha límite sigue permitida; solo fechas posteriores se consideran vencidas.
- **Cómo lo verifiqué:** `python -m pytest`, `python reporte.py` y `git diff --check` antes del commit GREEN.
