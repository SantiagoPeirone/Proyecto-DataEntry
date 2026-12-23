# Pedido del cliente (simulado)

> Hola, estoy por abrir mi tienda online. Trabajo con tres proveedores y cada uno me manda la lista como quiere. Necesito **un solo catálogo** para cargar en la tienda.
>
> Si un producto lo venden dos proveedores, quiero que aparezca **una sola vez**, con el **costo más bajo** y el **stock sumado**.
>
> El precio de venta es el costo más mi margen, **redondeado hacia arriba a múltiplos de $100**:
>
> | Categoría | Margen |
> |---|---|
> | Librería | 60 % |
> | Computación | 35 % |
> | Limpieza | 50 % |
> | Ferretería | 45 % |
>
> Cada producto necesita un código (SKU): tres letras de la categoría y un número, por ejemplo `LIB-001`, `COM-001`, `LIM-001`, `FER-001`, numerados en orden alfabético dentro de cada categoría.

**Datos** (ficticios), en `01_raw_data/`: `proveedor_A.xlsx`, `proveedor_B.csv`, `proveedor_C.xlsx`.

## Qué entregar

1. `02_processed_data/catalogo.xlsx` con estas columnas: SKU, Nombre, Categoría, Costo, Precio, Stock, Descripción.
2. `02_processed_data/catalogo_tienda.csv`, para importar en la tienda: SKU, Nombre, Categoría, Precio, Stock, Descripción (**sin el costo**).
3. `04_documentation/mensaje_entrega.md`: cuántos productos quedaron, cuántos estaban repetidos y qué cosas raras encontraste.

## Criterios

- Nombres prolijos: sin espacios de más, con mayúscula inicial y tildes.
- Sin stock se anota como `0`.
- La descripción es una frase corta. Buscá la forma de armarla sin escribir una por una.
- Los archivos originales no se modifican.

## Pistas de herramientas

`ESPACIOS`, `MAYUSC`, `BUSCARV` o `BUSCARX`, `SUMAR.SI`, `MIN.SI.CONJUNTO`, `REDONDEAR.MAS` y *Datos > Desde texto/CSV*.

Anotá cuánto tardás.
