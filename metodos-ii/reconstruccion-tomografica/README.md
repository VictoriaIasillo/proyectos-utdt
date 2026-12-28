# Reconstrucción tomográfica

Métodos II · Proyecto aplicado · Trabajo en equipo

Reconstruir una imagen a partir de mediciones con ruido exige equilibrar el ajuste a los datos con la preservación de la estructura visual.

## Decisiones técnicas

El equipo formuló la reconstrucción como un sistema lineal y comparó soluciones por mínimos cuadrados con variantes regularizadas en Python. Aumentar la regularización puede amortiguar ruido, pero también borrar detalles relevantes.

## Resultado y alcance

En el ejercicio 10, el equipo eligió **λ = 30** como compromiso visual entre ruido y estructura. Los once notebooks y la presentación del proyecto documentan el proceso. La elección depende de las mediciones y del modelo de ese ejercicio. No se evaluó utilidad clínica.

## Evidencia de la entrega

![Reconstrucción con regularización para λ = 30](materiales/regularizacion.png)

---

[Índice académico](../../README.md)
