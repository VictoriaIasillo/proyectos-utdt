# Logística de primera milla

TD V · Diseño de Algoritmos · TP 2 · Trabajo en equipo

ThunderPack, la empresa del caso, quiere centralizar la asignación de vendedores a depósitos. Antes de recomendar una estrategia había que responder tres preguntas. ¿Alcanza la capacidad disponible? ¿Qué asignación reduce la distancia? ¿Cuánto tarda en calcularse?

[Informe del equipo](materiales/informe.pdf) · [Código C++ de la entrega](https://github.com/IsaacSilva01/TP-2-TD-V/tree/31c06db86f9f2f8237b14c36ef0e2424718447f7/tp2/src) · [Resultados y reproducción](evidencia.md)

## Cómo comparamos las alternativas

Modelamos el problema como una **asignación generalizada con restricciones de capacidad**. Usamos C++17 y Make para construir un simulador y comparar instancias de referencia con el escenario de ThunderPack.

- **H1** recorre vendedores y elige para cada uno el depósito factible de menor costo. **H2** recorre depósitos y considera cuántas alternativas tiene cada vendedor.
- **Swap** intercambia dos asignaciones. **Relocate** mueve un vendedor a otro depósito. Ambos respetan las capacidades.
- **GRASP** explora distintas soluciones iniciales con un componente aleatorio y luego las mejora mediante búsqueda local.

## Recomendación y límites

Para la simulación de **1.100 vendedores y 310 depósitos**, el equipo recomendó H1 con intercambio. El costo bajó de **788,20 a 730,40**, una reducción del **7,33 %** frente a H1 en la reproducción del caso. Las dos estrategias asignaron a todos los vendedores.

![Cuadro 3 del informe con costos y vendedores sin asignar para doce alternativas](materiales/costos.png)

El cuadro muestra costos redondeados. La reducción porcentual se calculó con los valores obtenidos al repetir la simulación.

Con capacidad holgada, el intercambio mejoró la distancia sin sacrificar cobertura. En instancias más ajustadas, evitar vendedores sin asignación podía cambiar el orden de las alternativas. El resultado corresponde al costo del modelo en una simulación. No se midieron ahorros monetarios ni se demostró un óptimo global.

[Comparar los doce resultados y consultar las instrucciones del simulador](evidencia.md) · [Cómo esta experiencia inspiró LOGI](../../diseno-interactivo/logi/README.md)

**Participación personal.** Me encargué de gran parte de la organización y propuse una heurística que el equipo descartó después de probarla.

---

[Índice académico](../../README.md)
