# Optimización de trayectorias

Métodos Computacionales · TP 2 · Trabajo en equipo

Una ruta corta puede pasar demasiado cerca de un obstáculo. El objetivo del equipo fue construir trayectorias que equilibraran longitud, suavidad y margen de seguridad.

## De los puntos de control a la ruta

Representamos recorridos con curvas de Bézier. Usamos mínimos cuadrados, regularización y descenso por gradiente para ajustar la curva. En el ejercicio 13 variamos el grado y el peso de la penalización por cercanía a obstáculos. El notebook utiliza Python, NumPy y Matplotlib.

## Dos resultados distintos

**Experimento de optimización.** El gráfico del notebook muestra uno de los recorridos calculados con penalización 100 y grado 6. Los círculos representan obstáculos.

![Curva calculada que pasa por encima del conjunto de obstáculos](trayectoria.png)

**Propuesta manual.** A partir de los experimentos, el equipo eligió puntos de control para otra curva, de grado 3. Esta propuesta dejó aproximadamente **0,51 unidades libres** frente al requisito de **0,30**.

## Qué se puede concluir

La alternativa manual cumplió el margen buscado en este ejemplo. El equipo no demostró que minimizara el costo. Para comparar ambos enfoques, el notebook de entrega permite revisar primero los experimentos del ejercicio 13 y después la propuesta del apartado E. Las distancias corresponden al escenario simulado.

## Comparación de recorridos

![Trayectorias evaluadas en la presentación de la entrega](materiales/comparacion.png)

---

[Índice académico](../../README.md)
