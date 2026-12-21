# Proyecto 02: Facturas PDF a Excel

Carga de 16 facturas de proveedores en PDF a una planilla de Excel, con control de duplicados y resumen de totales e IVA.

> Todos los datos (empresas, CUIT, importes) son **ficticios**. El proyecto es una práctica para portfolio.

![Del PDF a la planilla](04_documentation/Antes_y_Despues.png)

## El pedido

Un cliente necesita pasar sus facturas de proveedores a Excel para que su contador cargue el IVA. Ver [PEDIDO_DEL_CLIENTE.md](PEDIDO_DEL_CLIENTE.md).

## El resultado

| Concepto | Valor |
|---|---|
| Archivos PDF recibidos | 16 |
| Facturas válidas | 15 |
| Duplicadas detectadas | 1 |
| Neto gravado | $ 5.406.065,00 |
| IVA | $ 834.070,65 |
| **Total facturado** | **$ 6.240.135,65** |

## Estructura

| Carpeta / archivo | Contenido |
|---|---|
| `01_raw_data/facturas_pdf/` | Facturas originales, sin modificar (3 diseños distintos) |
| `02_processed_data/facturas_transcritas.xlsx` | Planilla final: hoja de facturas y hoja `Resumen` |
| `03_quality_control/Control_de_Calidad.md` | Controles aplicados y errores corregidos |
| `04_documentation/Documentacion_Carga_Facturas.md` | Columnas, criterios y fórmulas |
| `04_documentation/mensaje_entrega.md` | Mensaje de entrega al cliente |
| `04_documentation/*.png` | Portada, antes y después y galería para el portfolio |

## Herramientas

Excel: tabla con formato, fórmulas (`SI`, `CONTAR.SI`, `SUMAR.SI.CONJUNTO`, `CONTARA`) y formato condicional.
