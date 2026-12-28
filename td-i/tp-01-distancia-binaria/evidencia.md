# Distancia binaria · Código y pruebas

## Evidencia y reproducción

En una copia de la variante local, ejecutar `python3 distancia_binaria_tests.py` junto a `distancia_binaria.py`. De 30 pruebas, 21 pasaron y 9 dieron errores por diferencias entre nombres importados con ñ y llamadas con n. En una comprobación separada, al unificar esos nombres quedaron tres discrepancias entre el resultado y lo esperado.

El alcance se reconstruyó a partir del código y del informe. Esta verificación corresponde a la variante conservada y no acredita cuál se entregó.

## Fragmento de la entrega

Comparación de los dígitos de dos números después de igualar la longitud de sus representaciones binarias. Se omitieron los comentarios de línea.

```python
def distancia_binaria (n:int, m:int) -> int:
    """
    Requiere: n>=0 y m>=0.
    Devuelve: la cantidad de diferencias entre los dígitos para cada índice
              de la representación binaria de dos números decimales, es decir,
              la distancia binaria.
    """
    bin1:str = bin(n).replace('0b','')
    bin2:str = bin(m).replace('0b','')
    i:int = 0
    res:int = 0
    ceros_extra:str = "0"
    if len(bin1)>len(bin2) :
        bin2 = ceros_extra*((len(bin1))-(len(bin2)))+bin2
    if len(bin2)>len(bin1) :
        bin1 = ceros_extra*((len(bin2))-(len(bin1)))+bin1
    while i<len(bin1) :
        if not (bin1[i]==bin2[i]) :
            res = res + 1
        i = i + 1
    return res
```

[Volver al caso](README.md) · [Índice académico](../../README.md)
