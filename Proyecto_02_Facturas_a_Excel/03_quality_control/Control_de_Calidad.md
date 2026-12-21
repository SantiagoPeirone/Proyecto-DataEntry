# Control de calidad

## Controles aplicados

| Control | Resultado |
|---|---|
| Número, fecha, proveedor, CUIT, importes y medio de pago contra el texto de cada PDF | 16 de 16 filas coinciden |
| Suma de los totales por proveedor contra el total general | Coincide ($ 6.240.135,65) |
| Facturas duplicadas | 1: `Factura_016.pdf` repite `Factura_004.pdf` (N° 0002-00006024) |

La comparación contra los PDF se hizo con un script en Python, fuera de la planilla.

## Errores encontrados en la primera carga y corregidos

| Error | Corrección | Cómo evitarlo |
|---|---|---|
| Se cargaron los datos del cliente como proveedor y CUIT (16 filas) | Se reemplazaron por los del emisor | Revisar quién emite y quién recibe antes de empezar |
| La fila duplicada no estaba marcada y tenía descuento `0` | Descuento corregido y columna `Estado` agregada | Control automático por número de factura |
| La fórmula de IVA no era igual en todas las filas | Unificada como `Neto × % IVA` | Usar una sola fórmula en toda la columna |
