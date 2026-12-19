# Documentación de limpieza de datos: `customers`

Este documento describe qué se hizo para pasar de los datos originales (`01_raw_data/customers_raw.xlsx`) a los datos procesados (`02_processed_data/customers_clean.xlsx`).

## 1. Resumen

| Concepto | Raw | Processed |
|---|---|---|
| Archivo | `01_raw_data/customers_raw.xlsx` | `02_processed_data/customers_clean.xlsx` |
| Hoja | `customers_raw` | `customers_clean` (tabla de Excel `Tabla1`) |
| Registros | 300 | 300 (no se eliminó ninguna fila) |
| Columnas | 7 | 9 (se agregaron `Phone_Status` y `Duplicate_Status`) |
| Método | Datos cargados a mano, sin normalizar | Fórmulas de Excel que leen de la hoja raw |

El archivo raw **no se modificó**. Cada celda del archivo clean es una fórmula que referencia la celda equivalente en `customers_raw.xlsx` (por ejemplo `[1]customers_raw!B2`). Si se corrige un dato en raw, el clean se actualiza al recalcular.

> Para que las fórmulas funcionen, `customers_raw.xlsx` debe estar disponible en la ubicación vinculada. Si Excel muestra una advertencia de vínculos externos, hay que elegir *Actualizar* o revisar *Datos > Editar vínculos*.

## 2. Problemas detectados en los datos raw

| Columna | Problema | Cantidad aproximada |
|---|---|---|
| `First_Name` | Mayúsculas y minúsculas inconsistentes (ej. `micaela`, `Sofia`) | casi todos los registros |
| `First_Name` | Espacios sobrantes al inicio o al final | 48 |
| `First_Name` | Celdas vacías | 9 |
| `Last_Name` | Mayúsculas inconsistentes | 271 |
| `Email` | Mayúsculas y caracteres no imprimibles posibles | 295 con alguna mayúscula |
| `Phone` | Tres formatos mezclados: `1136434414`, `(11) 5962 7281` y `+54 9 11 3071-4555` | 143 / 43 / 103 |
| `Phone` | Celdas vacías | 11 |
| `City` | Espacios sobrantes (ej. ` Arrecifes `) y mayúsculas inconsistentes | 26 con espacios |
| `City` | Celdas vacías | 5 |
| `Registration_Date` | Tres tipos mezclados: fecha real de Excel, texto `dd/mm/aaaa` y texto `aaaa-mm-dd` | 158 / 101 / 36 |
| `Registration_Date` | Celdas vacías | 5 |

Otros controles hechos sobre raw:

- `Customer_ID` no tiene duplicados (300 IDs únicos).
- Hay **33 emails repetidos** (comparando sin mayúsculas ni espacios). Ver sección 5.

## 3. Transformaciones aplicadas

Todas las fórmulas se muestran para la fila 2; en el resto de las filas cambia solo el número de fila.

| Columna clean | Origen en raw | Fórmula | Qué hace |
|---|---|---|---|
| `Customer_ID` | `Customer_ID` | valor copiado | Se mantiene como clave única |
| `First_Name` | `First_Name` | `=TRIM(LOWER(raw!B2))` | Pasa a minúsculas y quita espacios sobrantes |
| `Last_Name` | `Last_Name` | `=TRIM(LOWER(raw!C2))` | Igual que el nombre |
| `Email` | `Email` | `=LOWER(TRIM(CLEAN(raw!D2)))` | Minúsculas, sin espacios ni caracteres no imprimibles |
| `Phone` | `Phone` | `=IF(raw!E2="","SIN TELÉFONO","+54 9 "&LEFT(N,2)&" "&MID(N,3,4)&"-"&RIGHT(N,4))` (`N` = los 10 dígitos del número) | Quita espacios, guiones, paréntesis y `+`. Si quedan 13 dígitos (prefijo `54 9`), conserva solo los últimos 10. Siempre lo muestra como `+54 9 AA NNNN-NNNN`. Si está vacío, dice `SIN TELÉFONO` |
| `Phone_Status` | `Phone` (ya formateado) | `=IF(E2="SIN TELÉFONO","VACÍO",IF(AND(LEN(E2)=18,LEFT(E2,6)="+54 9 ",ISNUMBER(--SUBSTITUTE(SUBSTITUTE(MID(E2,7,20)," ",""),"-",""))),"OK","REVISAR"))` | Columna nueva de control (ver sección 4) |
| `Duplicate_Status` | `Email` y demás columnas ya limpias | `=IF(D2="","SIN EMAIL",IF(COUNTIF($D:$D,D2)=1,"ÚNICO",IF(AND(COUNTIFS(...)=COUNTIF($D:$D,D2),...),"DUPLICADO","REVISAR")))` | Columna nueva de control (ver sección 5) |
| `City` | `City` | `=TRIM(LOWER(raw!F2))` | Minúsculas y sin espacios sobrantes |
| `Registration_Date` | `Registration_Date` | `=IF(G2="","SIN FECHA",IFERROR(IF(ISNUMBER(G2),G2,IF(MID(G2,5,1)="-",DATE(...aaaa-mm-dd...),DATE(...dd/mm/aaaa...))),"REVISAR"))` | Unifica los tres formatos en una fecha real de Excel |

Detalle de la fecha:

- Si ya es una fecha de Excel, se deja igual.
- Si el texto tiene un guion en la posición 5, se interpreta como `aaaa-mm-dd`.
- En otro caso se interpreta como `dd/mm/aaaa`.
- Si está vacía, queda `SIN FECHA`. Si no se puede interpretar, queda `REVISAR`.

## 4. Columna nueva: `Phone_Status`

Sirve para controlar la calidad del teléfono después de formatearlo:

| Valor | Criterio |
|---|---|
| `OK` | Tiene el formato exacto `+54 9 AA NNNN-NNNN` (18 caracteres, el resto son dígitos) |
| `REVISAR` | No cumple ese formato |
| `VACÍO` | No tiene teléfono (`SIN TELÉFONO`) |

Resultado actual sobre los 300 registros: **289 `OK`** y **11 `VACÍO`**. No hay registros en `REVISAR`.

## 5. Resultados y pendientes

Resultados verificados sobre el archivo clean:

- 300 registros, los mismos que en raw.
- Teléfonos: 289 normalizados y 11 vacíos marcados.
- Fechas: 295 convertidas a fecha real y 5 marcadas como `SIN FECHA`. Ninguna fecha es posterior al 19/12/2026.
- Ciudades: 11 valores distintos antes y después de limpiar, es decir, no quedaron variantes de una misma ciudad.

Pendientes y decisiones abiertas:

1. **Emails duplicados (33 filas de más).** No se eliminaron, pero la columna `Duplicate_Status` los marca. Agrupa los registros con el mismo email y compara nombre, apellido, teléfono, ciudad y fecha:
   - `ÚNICO`: el email aparece una sola vez.
   - `DUPLICADO`: el email se repite y todos los demás datos coinciden.
   - `REVISAR`: el email se repite pero algún dato difiere.
   - `SIN EMAIL`: no hay email.

   Estimación aparte en Python, sin abrir el Excel: unos 239 `ÚNICO`, 53 `REVISAR` y 8 `DUPLICADO`. Falta decidir qué hacer con los `DUPLICADO` (eliminarlos) y los `REVISAR` (revisión manual).
2. **Nombres vacíos (9).** El clean los deja vacíos. Habría que completarlos desde otra fuente o marcarlos.
3. **Capitalización.** Los nombres y ciudades quedan en minúsculas. Si se quieren con inicial mayúscula, se puede usar `PROPER` (en español, `NOMPROPIO`).
4. **Formato de fecha.** Las fechas son valores reales, pero el formato de celda es `mm-dd-yy`. Conviene cambiarlo a `dd/mm/aaaa` para no confundir el día con el mes.
5. **Teléfonos (resuelto).** Todos se muestran con un único formato, `+54 9 AA NNNN-NNNN`, tanto los que venían con prefijo como los de 10 dígitos. Se asume que los números de 10 dígitos son móviles de Argentina; si alguno es fijo, el `9` no corresponde.
6. **Carpeta `03_quality_control`.** Todavía está vacía. Los controles de esta documentación podrían pasar ahí como hoja de verificación.
