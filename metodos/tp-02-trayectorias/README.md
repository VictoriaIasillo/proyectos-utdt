# Optimización de trayectorias

Métodos Computacionales · TP 2 · Trabajo en equipo

## Contexto y objetivo

Una ruta corta puede pasar demasiado cerca de un obstáculo. El proyecto buscó trazar un recorrido suave para una podadora robótica que mantuviera un margen de seguridad.

## Solución desarrollada

El equipo representó los recorridos mediante curvas de Bézier y comparó el efecto de penalizar la cercanía a obstáculos. A partir de las simulaciones también diseñó una alternativa manual.

## Metodologías y tecnologías

**Python, NumPy y Matplotlib.** Mínimos cuadrados, regularización y descenso por gradiente para ajustar los puntos de control.

**Competencias aplicadas** · Optimización con restricciones, simulación y evaluación de alternativas.

## Resultados y aprendizajes

La propuesta manual de grado 3 dejó aproximadamente **0,51 unidades libres** frente al mínimo exigido de **0,30**. Cumplió el requisito en el escenario simulado. La comparación muestra que para elegir una ruta hay que mirar tanto su longitud como su distancia al obstáculo más cercano.

## Materiales y documentación

[Notebook de trayectorias](materiales/tp2.ipynb) · El ejercicio 13 presenta los experimentos y el apartado E explica la propuesta manual.

El notebook de consulta conserva el código y el desarrollo escrito. Las salidas gráficas seleccionadas se muestran a continuación.

El gráfico siguiente corresponde al cálculo de grado 6 con penalización 100. La segunda imagen compara distintas trayectorias en la presentación del equipo.

![Curva calculada que pasa por encima del conjunto de obstáculos](trayectoria.png)

![Trayectorias evaluadas en la presentación de la entrega](materiales/comparacion.png)

---

[Índice académico](../../README.md) · [Perfil de Victoria](https://github.com/VictoriaIasillo)
