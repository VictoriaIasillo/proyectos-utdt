# Redimensionamiento de imágenes

TD V · Diseño de Algoritmos · TP 1 · Trabajo en equipo

Al reducir el ancho de una imagen, recortar un borde puede eliminar una parte importante de la escena. El desafío fue localizar un recorrido vertical de baja energía y retirar los píxeles que menos alteraran el contenido.

## Comparación de estrategias

El equipo implementó *seam carving* por fuerza bruta, búsqueda con poda y programación dinámica en C++. También implementó los últimos dos métodos en Python. Comparó las mediciones con el costo teórico y revisó las imágenes resultantes.

## Resultado y límite

El informe recomienda programación dinámica porque reutiliza soluciones parciales y escala mejor. Los métodos exponenciales no terminaron todas las instancias. Las salidas gráficas permiten revisar el efecto del recorte, aunque la evaluación visual fue cualitativa. El código y las imágenes de salida documentan las dos partes del experimento.

## Evidencia de la entrega

![Comparación de tiempos de ejecución de los algoritmos de redimensionamiento](materiales/tiempos.png)

---

[Índice académico](../../README.md)
