# Campanas verdes

TD I · Introducción a la Programación · TP 2 · Trabajo en equipo

Una persona quiere encontrar dónde dejar materiales reciclables cerca de su casa. El objetivo fue responder consultas por barrio y material, ordenar los puntos cercanos y exportar una selección.

## Solución

El equipo modeló cada campana y la colección de puntos como clases de Python. A partir de registros CSV, el programa filtra opciones y usa la fórmula de Haversine para comparar distancias geográficas y elegir las tres más cercanas. El informe analiza el costo de las operaciones.

## Evidencia y reproducción

En una copia de la variante local, con los módulos y siete CSV de prueba en la misma carpeta, se ejecutaron ambos archivos.

```bash
python3 campana_verde_test.py
python3 dataset_test.py
```

Pasaron 11 y 28 pruebas respectivamente. Las distancias son geográficas y no representan recorridos a pie. El alcance se reconstruyó a partir del informe y el código. Existen variantes de la implementación y no se pudo identificar la enviada al campus.

## Evidencia de la entrega

![Consulta por barrio en la entrega de Campanas verdes](materiales/consulta.png)

---

[Índice académico](../../README.md)
