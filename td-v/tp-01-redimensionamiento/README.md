# Redimensionamiento de imágenes

Diseño de Algoritmos · TP 1 · Trabajo en equipo

## Contexto y objetivo

Al reducir el ancho de una imagen, un recorte fijo puede eliminar una parte importante de la escena. El objetivo fue preservar los detalles relevantes.

## Solución desarrollada

El equipo implementó un método que retira recorridos verticales de píxeles de baja energía. Comparó tres formas de buscar esos recorridos en imágenes de distinto tamaño.

## Metodologías y tecnologías

**C++ y Python.** Redimensionamiento sensible al contenido (*seam carving*), fuerza bruta, búsqueda con poda y programación dinámica.

**Competencias aplicadas** · Análisis de algoritmos, rendimiento y procesamiento de imágenes.

## Resultados y aprendizajes

La programación dinámica reutilizó soluciones parciales y permitió abordar tamaños que las búsquedas exponenciales no completaron. La recomendación combinó tiempos de ejecución con una revisión visual cualitativa de las imágenes.

## Materiales y documentación

Tiempos medidos al variar el tamaño de las imágenes.

![Comparación de tiempos de ejecución de los algoritmos de redimensionamiento](materiales/tiempos.png)

---

[Índice académico](../../README.md) · [Perfil de Victoria](https://github.com/VictoriaIasillo)
