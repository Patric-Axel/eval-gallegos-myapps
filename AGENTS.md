# Repository Guidelines

## Desarrollo y verificación

Trabaja desde la raíz del repositorio con Python 3.10 o superior. Ejecuta `python -m pytest` para correr la suite y `python reporte.py` para revisar el flujo y la tabla de ejemplo. No hay paso de build independiente. `reporte.py` genera `prestamos.json`; no lo agregues a Git.

## Estilo y dependencias

Usa cuatro espacios de indentación, nombres `snake_case` y constantes en mayúsculas, siguiendo el estilo existente. La aplicación solo puede usar la biblioteca estándar de Python; `pytest` se permite únicamente para los tests. El dinero se representa en céntimos enteros (50 equivale a S/ 0.50).

## TDD y pruebas

Implementa `devolver` y `calcular_multa` una función a la vez: primero agrega pruebas que demuestren las reglas y límites del docstring, confirma RED, y haz ese commit antes de implementar y confirmar GREEN. Ejecuta `python -m pytest` y `python reporte.py` al verificar los cambios. Nunca cambies ni elimines un test solo para hacer que pase.

## Restricciones del proyecto

No modifiques `catalogo.py` ni `reporte.py`. Conserva exactamente los mensajes de error especificados en los docstrings de `prestamos.py`. No agregues dependencias ni subas `prestamos.json`.

## Commits

Usa commits pequeños con el estilo Conventional Commit del ejercicio: `test: devolver (RED)`, `feat: devolver`, `test: calcular_multa (RED)` y `feat: calcular_multa`. Cada commit RED debe preceder al GREEN correspondiente.
