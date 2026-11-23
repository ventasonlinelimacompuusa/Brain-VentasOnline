# Historial de asociación por tienda

## Corte del 23/11/2026

La exportación `ProductosAsociacion-es23-11-2026.xlsx` tenía 704 filas. Se retiraron las 92 de `COMPUUSA RAYMONDI` por instrucción expresa. El cálculo usó el inventario `STOCK-23-11-2026.xls` y procesó las 612 filas de las seis tiendas restantes.

La primera revisión validó 579 precios. Quedaron 33 sin código exacto y 23 con stock pendiente. La corrección posterior resolvió el cruce de 12 filas con equivalencias confirmadas. También aplicó las desactivaciones indicadas y revisó las filas `SI` sin unidades.

### Equivalencias y desactivaciones

| SKU en MiTienda, sin prefijo | Código consultado en inventario | Filas |
|---|---|---:|
| `ROANAC1C50` | `ROUTV6AC12` | 1 |
| `SMPLS108G` | `SWTPLS8PS` | 3 |
| `798302161443` | `CADEPOXT12` | 3 |
| `MEAX10PU` | `MEAX10GR` | 3 |
| `CASAT4511SN` | `CRGSMG4511` | 1 |
| `AUDIFONOSWIWUTD-10ANCNEGRO` | `ADWITD10N` | 1 |

El cable Xtech con SKU `798302161443` se calculó con `CADEPOXT12`. Su base de promoción fue S/ 10 y el precio quedó en S/ 20. Con dos unidades físicas en Cerro Colorado quedó `NO` y 0, con tres en Cusco quedó `SI` y 1, y con cinco en Plaza Lima Sur quedó `SI` y 2.

Por indicación del usuario, `CBXT359HD`, `4549292041842`, `KTH5352X4`, `DTX128GBME` y los parlantes Conceptronic `PRCNCCSNNJ` naranja, `PARCNCSRSD` rosa y `PARCNCSROJ` rojo quedaron `NO` y 0. Esas decisiones cubrieron 18 filas. Otras tres filas del SKU numérico `4549292041828` quedaron `NO` y 0 por la regla de SKU numérico sin equivalencia. Las 21 filas conservaron el valor original de `K` y quedaron con precio pendiente.

### Resultado de la copia corregida

| Tienda | `SI`, 1 | `SI`, 2 | `NO`, 0 | Precio pendiente | Filas |
|---|---:|---:|---:|---:|---:|
| Plaza Norte | 18 | 2 | 61 | 3 | 81 |
| Plaza Lima Sur | 6 | 2 | 94 | 4 | 102 |
| Mall del Sur | 6 | 27 | 23 | 0 | 56 |
| Arequipa | 16 | 9 | 70 | 3 | 95 |
| Cerro Colorado | 13 | 1 | 106 | 6 | 120 |
| Cusco | 18 | 4 | 136 | 5 | 158 |
| **Total** | **77** | **45** | **490** | **21** | **612** |

Se validaron las 612 filas de disponibilidad y unidades y **591 precios**. El descuento quedó en 0 en las 612. El criterio de `TIENDA MA.` en cero se verificó en 43 filas de Arequipa. Los recargos de los precios validados fueron S/ 5 en 3 filas, S/ 10 en 329 y S/ 50 en 259.

Los 46 SKU que Rappi reportó como creados o ya registrados aparecen al menos una vez en la exportación y en la copia corregida. El Excel está preparado para asociación. El resultado de su importación y la disponibilidad efectiva en el portal siguen pendientes de confirmación.

### Archivos del corte

| Versión | Ubicación local en `Actualzar Stock` |
|---|---|
| Plantilla corregida | `outputs/asociacion-2026-11-23-corregida/Productos_Asociacion_23-11-2026_corregidos.xlsx` |
| Control corregido | `outputs/asociacion-2026-11-23-corregida/Control_Asociacion_23-11-2026_corregido.xlsx` |
| Primera revisión | `outputs/asociacion-2026-11-23/Productos_Asociacion_23-11-2026_actualizados.xlsx` y `Control_Asociacion_23-11-2026.xlsx` |
| Registro de cálculo | `.stock-work/asociacion-2026-11-23/corrections.json` y `verification.json` |
