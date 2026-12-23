# Documentación del catálogo

## 1. Datos de entrada

| Archivo | Filas | Particularidades |
|---|---|---|
| `proveedor_A.xlsx` | 45 | Espacios de más y mayúsculas inconsistentes |
| `proveedor_B.csv` | 45 | Mayúsculas sin tildes, rubros abreviados, precio como texto, "sin stock" |
| `proveedor_C.xlsx` | 30 | Título arriba de la tabla, otro orden de columnas, 8 categorías vacías, precios como texto |

## 2. Proceso

1. Unificar las tres listas en una hoja con las columnas Proveedor, Nombre, Categoría, Costo y Stock.
2. Convertir a número los costos y cambiar "sin stock" por `0`.
3. Normalizar categorías y completar las vacías.
4. Crear una clave de cada nombre (minúsculas, sin tildes ni espacios de más).
5. Quitar repetidos, con el costo más bajo y el stock sumado.
6. Calcular el precio, asignar el SKU y corregir los nombres.
7. Generar la descripción y exportar.

## 3. Reglas

| Categoría | Margen |
|---|---|
| Librería | 60 % |
| Computación | 35 % |
| Limpieza | 50 % |
| Ferretería | 45 % |

El precio se redondea hacia arriba a múltiplos de $100. El SKU son tres letras de la categoría y un número correlativo en orden alfabético.

## 4. Fórmulas principales

```
Categoría:    =SI(C2="";"";SI(C2="LIBR.";"Librería";SI(C2="COMPU";"Computación";SI(C2="LIMP.";"Limpieza";SI(C2="FERR.";"Ferretería";C2)))))
Clave:        =SUSTITUIR(SUSTITUIR(SUSTITUIR(SUSTITUIR(SUSTITUIR(MINUSC(ESPACIOS(B2));"á";"a");"é";"e");"í";"i");"ó";"o");"ú";"u")
Costo:        =MIN.SI.CONJUNTO(Hoja1!$D$2:$D$121;Hoja1!$F$2:$F$121;A2)
Stock:        =SUMAR.SI(Hoja1!$F$2:$F$121;A2;Hoja1!$E$2:$E$121)
Precio:       =REDONDEAR.MAS(REDONDEAR(C2*(1+SI(B2="Librería";60%;SI(B2="Computación";35%;SI(B2="Limpieza";50%;45%))));2);-2)
SKU:          =MAYUSC(IZQUIERDA(C2;3))&"-"&TEXTO(CONTAR.SI($C$2:C2;C2);"000")
Descripción:  =B2&". Categoría: "&C2&"."
```

En la entrega las fórmulas están pegadas como valores.

## 5. Control de calidad

- 100 productos, sin repetidos.
- Nombre, costo, precio y stock de `Catalogo.xlsx` verificados contra una solución de referencia calculada por separado.
