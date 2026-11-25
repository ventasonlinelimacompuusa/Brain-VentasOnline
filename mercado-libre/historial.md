# Historial de Mercado Libre

## 24 de noviembre · depuración y actualización de stock

El inventario `STOCK-LIMA-MALL-24.11.2026.xls` contiene 4.137 SKU. Para este canal se usó el saldo conjunto de `LIMA` y `MALL DEL SUR`. La primera depuración dejó 1.474 SKU en `Stock preliminar` y 40 en `Consultar`. La copia final del inventario depurado contiene 1.432 preliminares y 38 en consulta, correspondientes a 34 coolers y cuatro cargadores originales de laptop.

Se aplicó la [lista de exclusión de Rappi](../rappi/subir-productos/seleccionar-productos.md#surtido-acordado) con las decisiones específicas para Mercado Libre. Se apartaron ventosas, varas de luz, transmisores FM, tóneres, soportes para celular, skins de laptop, sets de espátulas, cigarreras, accesorios GoPro y cuatro sets de herramientas de uso interno. Los kits de limpieza `KITLIMAIRL`, `KITMANLIEJE` y `KILIMAC100` se confirmaron como productos de venta. Solo `KILIMAC100` alcanzó el mínimo en ese corte, con tres unidades físicas. Para las altas se excluyeron además software y antivirus, juegos de Nintendo, dedales, baterías de celulares y laptops, fundas, bombillas, bolsas, los kits de alarma `KTAMWF48P` y `KTCONTEG2` y la sirena Hagroy `SRHYS200B`.

| Resultado de la actualización | Publicaciones |
|---|---:|
| Filas revisadas | 469 |
| SKU completados de 193 inicialmente vacíos | 181 |
| Con cupo cero en el control | 216 |
| Con cupo uno en el control | 60 |
| Con cupo dos en el control | 163 |
| Con cantidad validada y cambio respecto del original | 374 |
| Con cantidad validada e igual a la original | 65 |
| Pendientes de surtido o identificación | 30 |

El control calcula 451 pisos de precio con la comisión informada. De esas publicaciones, 95 están por debajo de la base incluso considerando solo la comisión. La copia de stock conserva los 469 precios de la exportación. Los cargos adicionales se confirman en el simulador antes de usar el precio final propuesto.

### Diferencias antes de la importación

La columna `Z` del control coincide con `H` del Excel de stock en las 439 filas resueltas. De las 30 filas pendientes, 24 conservan su cantidad de origen y seis difieren. Esas seis explican la diferencia entre los 374 cambios validados y las 380 celdas con stock distinto al archivo original. Deben reconciliarse antes de importar.

| Fila de `Publicaciones` | SKU completado | Stock original | Stock en la copia |
|---:|---|---:|---:|
| 160 | `ALVT780NR` | 1 | 0 |
| 304 | `G502XHERONE` | 1 | 0 |
| 320 | `LOG5HEGB69` | 1 | 0 |
| 338 | `TINEPL200C` | 1 | 2 |
| 380 | `ALVT780NR` | 1 | 0 |
| 385 | `ALVT780NG` | 1 | 2 |

## 25 de noviembre · galerías y lote final de alta

La selección llegó a 58 candidatos tras aplicar el surtido y el cupo por SKU. Se retiraron siete parlantes Conceptronic y el listado pasó a 51. También se eliminaron, con confirmación, tres grupos de Conceptronic y sus cinco fotos del Gestor de fotos. Del listado de 51 se apartaron 12 SKU sin galería utilizable. El CSV filtrado contiene **39 SKU únicos**, con 13 de una unidad y 26 de dos unidades.

| Plantilla oficial | Fichas |
|---|---:|
| `Altas_ML_actualizado.xlsx` | 21 |
| `Altas_ML_16_adicionales.xlsx` | 16 |
| `Altas_ML_Carcasa_y_Keycaps.xlsx` | 2 |
| **Total, sin SKU duplicados** | **39** |

Las tres planillas coinciden con los 39 SKU del CSV filtrado. Cada fila tiene precio, stock de una o dos unidades, URL de fotos y `Otra razón` en código universal. El DisplayPort UGREEN `CUGDP118` y el sujetacables `CAMADEIINEGS` quedaron en la plantilla de 16. El adaptador UGREEN `APUG221ST` se preparó en `Cases, Cofres y Carry Disks` y los keycaps `SCARABROS` en `Otros`. Las galerías de `CUGDP118`, `CAMADEIINEGS` y el parlante Micronics `PARS31MLNO` se revisaron con cinco fotos cada una y una sola portada.

El simulador se usó para comprobar el neto contra la base web del ERP. Para el Milano S310 `PARS31MLNO`, la base fue S/ 49, el precio se dejó en S/ 106 y el neto simulado fue S/ 49,60. Para el UGREEN CD361 `CS3665WNG`, la base fue S/ 129, el precio se dejó en S/ 168 y el neto simulado fue S/ 129,48.

Los 12 SKU apartados por fotos fueron `CABLDERDTP`, `DSVRHXVR1`, `FMSS36012`, `FPMATX250`, `HBATM2881`, `HMJSQ08MS`, `HRVALMO`, `KILOITECIN`, `LCTDNIPCG`, `MLDAXPRRS`, `PASTESERVI1` y `PILASHORAX4`. En particular, el enlace de la foto del hub Astrom `HBATM2881` devolvió 404 durante la revisión. El reporte de fotos conserva el estado por SKU y las URL capturadas. Para comprobar los 39 SKU de la entrega, usar el CSV filtrado y las tres planillas.

La carga de actualización y la validación de las tres planillas de alta en Mercado Libre siguen pendientes de confirmación.

## Archivos del corte

Los archivos de trabajo se agruparon en la Biblioteca, en **Actualzar Stock → Mercado Libre**. Las copias locales verificadas están en estas ubicaciones dentro del espacio de trabajo.

| Uso | Archivo o carpeta local |
|---|---|
| Insumos | `MERCADO LIBRE.xlsx`, `MERCADO LIBRE SUBIR.xlsx`, `STOCK-LIMA-MALL-24.11.2026.xls` y `STOCK-23-11-2026.xls` como referencia de precios anterior |
| Inventario depurado | `outputs/mercado-libre-2026-11-24/Stock_Lima_Mall_revision.xlsx` |
| Actualización y control | `outputs/mercado-libre-2026-11-24/Publicaciones_ML_stock.xlsx` y `Validacion_ML.xlsx` |
| Alta y listado filtrado | Las tres planillas de la tabla y `Altas_Mercado_Libre_Compuusa_filtrado.csv`, en `outputs/mercado-libre-2026-11-24/` |
| Fotos | `Reporte_fotos_pendientes_Mercado_Libre.xlsx` y `Fotos_Mercado_Libre_JPG.zip` |
| Conversión de fotos | `redimensionar_mercado_libre.py` |

`Altas_Mercado_Libre_Compuusa.csv` en el directorio de salida conserva los 51 SKU de la etapa previa. `Altas_Mercado_Libre_Compuusa_filtrado.csv` identifica el lote de 39.
