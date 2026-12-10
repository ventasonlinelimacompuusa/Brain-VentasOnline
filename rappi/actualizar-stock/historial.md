# Historial de actualización de stock

Los Excel se generaron y verificaron localmente. La importación en MiTienda queda sin confirmar. Las rutas de esta página parten de la carpeta de trabajo `Actualzar Stock`.

## Cambio de regla del 10 de diciembre de 2026

Por instrucción del usuario, Mall Arequipa utiliza `TIENDA MA.` y Raymondi utiliza `PRINCIPAL`, con los umbrales aplicados de forma independiente a cada sede. La guía vigente está en [Provincia](provincia.md). El cambio se documentó para las siguientes ejecuciones.

## Corte del 30 de noviembre de 2026

La suma condicionada aplicada a Arequipa en este corte corresponde a la regla histórica de noviembre.

El [registro completo](corte-30-11-2026.md) documenta la auditoría del archivo recibido, el recálculo con `STOCKTOTAL30.11.2026.xls`, las equivalencias y el cierre de pendientes. Se verificaron las 2.811 filas de disponibilidad y unidades y 2.751 precios. Los 60 precios pendientes conservaron su valor anterior y sus productos quedaron `NO`, 0 por indicación del usuario. El descuento quedó en 0 en todas las filas.

La versión final es `outputs/rappi-final-2026-11-30/Rappi_final_30-11-2026.xlsx`, acompañada por `Control_Rappi_30-11-2026.xlsx` en la misma carpeta. El control incluye las pestañas `Control`, `Pendientes` y `84 precios revisados`.

## Lima · 17 de noviembre de 2026

Se revisaron 1.177 filas. Se verificaron 1.161 y 535 cambiaron de valor, con 863 celdas modificadas. Se desactivaron 31 filas por SKU exclusivamente numérico. Tras la confirmación de Mall del Sur y la corrección de seis filas con doble prefijo, quedaron 16 pendientes de coincidencia exacta.

| Tienda | `SI`, 1 | `SI`, 2 | `NO`, 0 | Pendientes | Total |
|---|---:|---:|---:|---:|---:|
| Mall del Sur | 56 | 150 | 204 | 6 | 416 |
| Plaza Norte | 93 | 50 | 243 | 5 | 391 |
| Plaza Lima Sur | 93 | 32 | 240 | 5 | 370 |
| **Total** | **242** | **232** | **687** | **16** | **1.177** |

Las 16 filas corresponden a seis códigos. `CAB244W`, `DTX128GBME`, `ADRMLG35H` y `AUDIFONOSWIWUTD-10ANCNEGRO` aparecen en las tres tiendas. `CBXT359HD` aparece en Mall del Sur y Plaza Norte. `MEAX10PU` aparece en Mall del Sur y Plaza Lima Sur. De esas filas, seis conservan `SI` con stock sin validar, tres de `CAB244W` y tres de `ADRMLG35H`. Diez conservan `NO` y 0.

- Excel `outputs/mitienda-2026-11-17/MiTienda_actualizado_validado.xlsx`
- Incidencias `outputs/mitienda-2026-11-17/Incidencias_por_aclarar.csv`
- Resumen de verificación `.stock-work/verification.json`

## Provincia · 18 de noviembre de 2026

Se revisaron 1.043 filas. Se verificaron 1.027 y 531 cambiaron de valor, con 897 celdas modificadas. Se desactivaron 31 filas por SKU numérico y se resolvieron seis con doble prefijo. Se comprobó `NO`, 0 en las 41 filas identificadas de Arequipa con `TIENDA MA.` en cero, incluidas tres con más de dos unidades en `PRINCIPAL`.

| Tienda | `SI`, 1 | `SI`, 2 | `NO`, 0 | Pendientes | Total |
|---|---:|---:|---:|---:|---:|
| Arequipa | 79 | 133 | 158 | 7 | 377 |
| Cerro Colorado | 105 | 25 | 217 | 5 | 352 |
| Cusco | 54 | 31 | 225 | 4 | 314 |
| **Total** | **238** | **189** | **600** | **16** | **1.043** |

Las 16 filas sin coincidencia exacta corresponden a ocho códigos. `ADRMLG35H`, `CAB244W` y `ROANAC1C50` tienen tres filas cada uno. `AUDIFONOSWIWUTD-10ANCNEGRO` y `SMPLS108G` tienen dos cada uno. `CBXT359HD`, `DTX128GBME` y `MEAX10PU` tienen una cada uno. Once filas conservan `SI` con stock pendiente de validar.

- Excel `outputs/mitienda-provincia-2026-11-18/MiTienda_Provincia_actualizado_validado.xlsx`
- Incidencias `outputs/mitienda-provincia-2026-11-18/Incidencias_Provincia_por_aclarar.csv`
- Resumen de verificación `.stock-work/provincia/verification.json`

Para cerrar una incidencia de cualquiera de los cortes, localizar el código exacto en el inventario vigente o registrar la decisión confirmada para ese SKU y tienda. Después recalcular la fila y volver a verificar el Excel.
