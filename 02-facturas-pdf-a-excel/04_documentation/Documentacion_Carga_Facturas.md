# Documentación de la carga de facturas

Cómo se pasó de los PDF (`01_raw_data/facturas_pdf/`) a la planilla (`02_processed_data/facturas_transcritas.xlsx`).

## 1. Proceso

1. Leer cada PDF y cargar **una fila por factura**.
2. Calcular neto, IVA y total con fórmulas.
3. Marcar duplicados.
4. Armar el resumen con las facturas válidas.
5. Controlar la planilla contra los PDF y redactar el mensaje de entrega.

## 2. Columnas

| Columna | Origen | Criterio |
|---|---|---|
| `N° Facturas` | PDF ("Factura N°", "Comprobante Nro." o "FC N°") | Texto, para conservar los ceros |
| `Tipo` | Letra del encabezado | A o B |
| `Fecha` | "Fecha de emision", "Fecha" o "Emitida el" | Fecha real de Excel, `dd/mm/aaaa` |
| `Proveedor` | Encabezado de color | El que **emite** la factura, no el cliente |
| `CUIT Provedor` | Encabezado de color | CUIT del emisor |
| `Subtotal` | Bloque de totales | Valor cargado |
| `Descuento` | Bloque de totales | `0` si la factura no tiene |
| `Neto gravado` | Fórmula | `Subtotal - Descuento` |
| `Porcentaje de IVA` | Bloque de totales | 21 % o 10,5 % |
| `Importe de IVA` | Fórmula | `Neto × % IVA` |
| `Total` | Fórmula | `Neto + IVA` |
| `Condicion/medio de pago` | "Condicion de pago" | Efectivo, Transferencia, Cheque o Tarjeta |
| `Estado` | Fórmula | `OK` o `DUPLICADA` |

## 3. Fórmulas principales

Para la fila 2:

```
Importe de IVA:  =H2*I2
Total:           =H2+J2
Estado:          =SI(CONTAR.SI($A$2:A2;A2)>1;"DUPLICADA";"OK")
```

El rango de `Estado` crece fila por fila: la primera aparición queda `OK` y las siguientes `DUPLICADA`.

## 4. Hoja `Resumen`

Cuenta las facturas recibidas, duplicadas y válidas, y suma neto, IVA y total **solo de las filas `OK`** con `SUMAR.SI.CONJUNTO`.

## 5. Totales por proveedor (sin la duplicada)

| Proveedor | Facturas | Total |
|---|---|---|
| Distribuidora Norte S.A. | 5 | $ 1.612.807,10 |
| Ferreteria Central S.A. | 2 | $ 315.906,80 |
| Limpieza Total S.R.L. | 2 | $ 916.726,25 |
| Papelera del Sur S.R.L. | 4 | $ 1.560.948,00 |
| TecnoPlus Argentina S.A. | 2 | $ 1.833.747,50 |
| **Total** | **15** | **$ 6.240.135,65** |

## 6. Alcance y pendientes

- Se carga la cabecera de cada factura; el detalle de productos no se incluye.
- El duplicado se detecta por número de factura. Con datos reales conviene comparar también el CUIT, porque dos proveedores pueden repetir un número.
- Posible siguiente paso: automatizar la extracción de datos de los PDF.
