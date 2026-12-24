# Distancia binaria

TD I · Introducción a la Programación · TP 1 · Trabajo en equipo

El objetivo fue reconocer números cuyas representaciones binarias difieren en una posición y contar cuántos cumplen esa condición dentro de un intervalo.

## Solución y ejemplo

El equipo separó en funciones de Python el cálculo de distancia, la búsqueda de vecinos menores y el cálculo de densidad. Por ejemplo, 4 y 5 se escriben `100` y `101`. Solo difieren en el último dígito. El informe justifica las funciones y la selección de casos de prueba.

## Evidencia y reproducción

En una copia de la variante local, ejecutar `python3 distancia_binaria_tests.py` junto a `distancia_binaria.py`. De 30 pruebas, 21 pasaron y 9 dieron errores por diferencias entre nombres importados con ñ y llamadas con n. En una comprobación separada, al unificar esos nombres quedaron tres discrepancias entre el resultado y lo esperado.

El alcance se reconstruyó a partir del código y del informe. Esta verificación corresponde a la variante conservada y no acredita cuál se entregó.

---

[Índice académico](../../README.md)
