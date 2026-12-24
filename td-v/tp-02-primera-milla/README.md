# Logística de primera milla

TD V · Diseño de Algoritmos · TP 2 · Trabajo en equipo

ThunderPack, la empresa del caso, quiere centralizar la asignación de vendedores a depósitos. Antes de recomendar una estrategia había que responder tres preguntas. ¿Alcanza la capacidad disponible? ¿Qué asignación reduce la distancia? ¿Cuánto tarda en calcularse?

## Mi aporte

Me encargué de gran parte de la organización del trabajo y propuse una heurística que descartamos porque no funcionó como esperábamos. El equipo comparó las alternativas y formuló la recomendación final.

## Cómo comparamos las alternativas

Modelamos el problema como una **asignación generalizada con restricciones de capacidad**. Usamos C++17 y Make para construir un simulador y comparar instancias de referencia con el escenario de ThunderPack.

- **H1** recorre vendedores y elige para cada uno el depósito factible de menor costo. **H2** recorre depósitos y considera cuántas alternativas tiene cada vendedor.
- **Swap** intercambia dos asignaciones. **Relocate** mueve un vendedor a otro depósito. Ambos respetan las capacidades.
- **GRASP** explora distintas soluciones iniciales con un componente aleatorio y luego las mejora mediante búsqueda local.

## Recomendación y límites

Para la simulación de **1.100 vendedores y 310 depósitos**, el equipo recomendó H1 con intercambio. El costo bajó de **788,20 a 730,40**, una reducción del **7,33 %** frente a H1 en la reproducción del caso. Las dos estrategias asignaron a todos los vendedores.

Con capacidad holgada, el intercambio mejoró la distancia sin sacrificar cobertura. En instancias más ajustadas, evitar vendedores sin asignación podía cambiar el orden de las alternativas. El resultado corresponde al costo del modelo en una simulación. No se midieron ahorros monetarios ni se demostró un óptimo global.

[Comparar los nueve resultados y consultar las instrucciones del simulador](evidencia.md) · [Cómo esta experiencia inspiró LOGI](../../diseno-interactivo/logi/README.md)

---

[Índice académico](../../README.md)
