# La autopista invisible

Visualización · TP 7 · Trabajo en equipo

¿Dónde se concentran los satélites y quiénes los operan? El trabajo convirtió una tabla técnica en un relato web que permite recorrer las órbitas y comparar su ocupación.

## Diseño de la visualización

El equipo organizó datos de la base satelital de la Union of Concerned Scientists (UCS) en tablas CSV. La entrega en HTML, JavaScript y SVG acompaña el desplazamiento del lector con representaciones gráficas. Separar los recuentos de la presentación permite comprobar las cifras sin depender de la animación.

## Una concentración que se puede medir

| Órbita | Registros | Proporción aproximada |
| :--- | ---: | ---: |
| Baja (LEO) | 6.768 | 89,52 % |
| Geoestacionaria (GEO) | 590 | 7,80 % |
| Media (MEO) | 143 | 1,89 % |
| Alta o elíptica, según la tabla | 59 | 0,78 % |
| Total | 7.560 | 100 % |

Casi nueve de cada diez registros se concentran en órbita baja. Esta distribución explica por qué una vista general necesita complementarse con detalles de las categorías menos frecuentes.

## Evidencia y límites

La tabla resume el archivo de distribución orbital utilizado por el equipo en la pieza web final. Los porcentajes se redondearon por separado. El conjunto es un corte histórico. No permite inferir la cantidad actual de satélites ni el riesgo de colisión a partir de esos recuentos.

## Recorrido por la visualización

![Portada de La autopista invisible](materiales/portada.png)

| Evolución temporal | Usos y destinos |
| :--- | :--- |
| ![Vista orbital en 2013](materiales/orbita.png) | ![Visualización de los destinos](materiales/usos.png) |

Capturas de la pieza interactiva original.

---

[Índice académico](../../README.md)
