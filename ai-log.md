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
  > vas a ajustar el archivo AGENTS.md de acuedo a lo que te pase, vas a responder en español , además vás a generar entradas en el archivo ai-log.md CÓMO EL EJMPLO QUE ESTÁ DEFINIDO EN ENTRADA 1 del mismo archivos. Revisa el código catalogo.py y reporte.py sin modificarlo.
- **Qué propuso el agente:** la versión inicial de la guía estaba en inglés e incluía una descripción de archivos.
- **Decisión:** ajustado. Reescribí la guía en español, quité la descripción archivo por archivo y añadí las restricciones del ejercicio y el orden RED/GREEN.
- **Cómo lo verifiqué:** revisé la guía completa; `python -m pytest` pasó los 10 tests iniciales y `python reporte.py` mostró la tabla inicial.

### Entrada 2

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** plan para `devolver` y `calcular_multa`
- **Prompt clave (literal):**
  > Obligatorio: implementar devolver y calcular_multa de prestamos.py con TDD, una función a la vez.
- **Qué propuso el agente:** cubrir éxito y errores para `devolver`; y préstamo abierto, sin atraso, un día de atraso y tope monetario para las multas.
- **Decisión:** aceptado. El plan cubre las reglas del docstring y mantiene RED antes de GREEN. También contemplé demostrar y corregir por separado el defecto encontrado en la función auxiliar.
- **Cómo lo verifiqué:** contrasté los casos con las reglas y límites de los docstrings antes de implementar.

### Entrada 3

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** RED de `devolver`
- **Prompt clave (literal):**
  > El RED y el GREEN van en commits separados, y cada RED va antes de su GREEN.
- **Qué propuso el agente:** tres pruebas para devolución correcta, ID inexistente y devolución duplicada.
- **Decisión:** aceptado. Las tres fallaron con `NotImplementedError`, y las diez pruebas iniciales siguieron pasando.
- **Cómo lo verifiqué:** `python -m pytest` reportó 3 fallos esperados y 10 aprobados; commit `test: devolver (RED)`.

### Entrada 4

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** GREEN de `devolver`
- **Prompt clave (literal):**
  > Obligatorio: implementar devolver y calcular_multa de prestamos.py con TDD, una función a la vez.
- **Qué propuso el agente:** buscar el préstamo por ID, rechazar devoluciones duplicadas y actualizar/devolver el préstamo encontrado.
- **Decisión:** aceptado. La implementación conserva los mensajes exactos del docstring y no cambia las pruebas.
- **Cómo lo verifiqué:** `python -m pytest` (13 aprobados), `python reporte.py` y revisión del diff; commit `feat: devolver`.

### Entrada 5

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** error detectado en `dias_de_atraso`
- **Prompt clave (literal):**
  > Nunca cambies un test para que pase.
- **Qué propuso el agente:** el reporte evidenció que devolver en la fecha límite contaba erróneamente como un día de atraso.
- **Decisión:** corregir en origen. Agregué un test que demuestra la discrepancia con el docstring y confirmé que fallaba antes del fix.
- **Cómo lo verifiqué:** `python reporte.py` mostró el desfase; `python -m pytest` falló únicamente en el nuevo caso de igualdad de fechas. Commit RED `test: fecha límite sin atraso (RED)`.

### Entrada 6

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** fix de `dias_de_atraso`
- **Prompt clave (literal):**
  > Nunca cambies un test para que pase.
- **Qué propuso el agente:** contar cero días en la fecha límite y usar la diferencia de fechas para devoluciones posteriores.
- **Decisión:** aceptado. Es el comportamiento indicado por el docstring; el día posterior cuenta como un día.
- **Cómo lo verifiqué:** `python -m pytest` pasó los 14 tests tras el fix; commit `fix: corregir días de atraso en fecha límite`.

### Entrada 7

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** RED de `calcular_multa`
- **Prompt clave (literal):**
  > python -m pytest todo en verde, incluidos tus tests de devolver y calcular_multa, con los casos límite que indican los docstrings.
- **Qué propuso el agente:** pruebas para préstamo sin devolver, devolución temprana y en el límite, un día de atraso, el tope exacto y un valor sobre el tope.
- **Decisión:** aceptado. Los resultados se derivan del docstring y de `dias_de_atraso`, ya corregida; 20 días por 50 céntimos alcanzan el máximo.
- **Cómo lo verifiqué:** `python -m pytest` mostró 5 fallos esperados de `NotImplementedError` y 14 aprobados; commit `test: calcular_multa (RED)`.

### Entrada 8

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** GREEN de `calcular_multa`
- **Prompt clave (literal):**
  > El RED y el GREEN van en commits separados, y cada RED va antes de su GREEN.
- **Qué propuso el agente:** rechazar préstamos abiertos, calcular días con `dias_de_atraso` y limitar el resultado entero a 1000 céntimos.
- **Decisión:** aceptado. El cálculo usa céntimos enteros y conserva el mensaje de error del docstring.
- **Cómo lo verifiqué:** `python -m pytest` pasó los 19 tests, `python reporte.py` mostró los montos esperados y revisé el diff; commit `feat: calcular_multa` separado del RED.

### Entrada 9

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** RED de `renovar` (opcional)
- **Prompt clave (literal):**
  > Implementar los test RED, y muestra los resultado. si hay incidente, preguntarme.
- **Qué propuso el agente:** probar renovación en fecha límite, ID inexistente, préstamo devuelto, renovación repetida y préstamo vencido.
- **Decisión:** aceptado como trabajo opcional; los casos cubren las reglas del docstring.
- **Cómo lo verifiqué:** `python -m pytest` mostró 5 fallos esperados en la función pendiente y 19 aprobados; commit `test: renovar (RED)`.

### Entrada 10

- **Fecha:** 2026-11-28
- **Paso del laboratorio:** GREEN de `renovar` (opcional)
- **Prompt clave (literal):**
  > El RED y el GREEN van en commits separados, y cada RED va antes de su GREEN.
- **Qué propuso el agente:** validar las condiciones del docstring, sumar siete días al límite vigente y marcar `renovado`.
- **Decisión:** aceptado. La renovación en el mismo día del límite se permite; días posteriores se consideran vencidos.
- **Cómo lo verifiqué:** `python -m pytest` pasó los 24 tests, `python reporte.py` mostró el informe esperado y `git diff --check` no encontró errores; commit `feat: renovar` separado del RED.


## Declaración de uso de IA

- **Modelo y proveedor:** GPT-6-luna Default de OpenAI, mediante Codex.
- **Qué hizo la IA:** revisó el repositorio; redactó y ajustó `AGENTS.md`; propuso casos de prueba; implementó `devolver`, `calcular_multa`, `renovar` y la corrección de `dias_de_atraso`; ejecutó las verificaciones y registró los cambios en commits separados según RED/GREEN.
- **Qué hice yo:** definí el alcance y las restricciones, pedí TDD con commits RED/GREEN separados, indiqué las reglas de documentación y orienté la corrección del defecto conforme a los docstrings, además aprobé cada proceso de test tanto como RED Y GREEN.
