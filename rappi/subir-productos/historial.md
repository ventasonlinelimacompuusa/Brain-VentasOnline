# Historial de alta de productos

## Piloto · inventario del 21 de noviembre de 2026

Se revisaron 4.127 códigos únicos del stock consolidado. La clasificación inicial identificó 488 candidatos, 452 excluidos, 143 por revisar y 3.044 sin stock vendible en las seis tiendas. De los candidatos se separaron los que ya aparecían en las exportaciones y los nombres coincidentes con otro código. Se prepararon seis fichas piloto y quedaron 246 candidatos adicionales para la ampliación.

| SKU piloto | Tiendas con unidades calculadas en el control piloto |
|---|---|
| `APUG221ST` | Plaza Norte 1, Mall del Sur 2, Cusco 1 |
| `CA11262NW` | Plaza Norte 1, Mall del Sur 2, Arequipa 2, Cerro Colorado 1 |
| `MKGDT64NM` | Plaza Norte 1, Mall del Sur 2 |
| `MKGDT64RS` | Cerro Colorado 1 |
| `MNF128NZL` | Mall del Sur 2, Arequipa 1 |
| `TIHP664TRI` | Arequipa 2 |

Las seis fichas quedaron verificadas con categoría, marca, texto e imagen. El control registró 13 combinaciones de SKU y tienda en cinco sucursales y el recargo fijo de S/ 10. Plaza Lima Sur quedó sin saldo vendible en la muestra. La instrucción posterior incluyó las seis tiendas para la asociación de fichas. La carga piloto en MiTienda quedó sin confirmar.

## Ampliación inicial · 246 casos revisados

Se prepararon 233 fichas adicionales, únicas y fuera del piloto. El libro de control conserva el estado de los 246 candidatos y los motivos de los 13 que quedaron fuera de la plantilla.

| Estado | SKU | Detalle |
|---|---:|---|
| En plantilla | 233 | 16 descripciones tomadas del ERP y 217 redactadas. 17 fichas con enlace de foto disponible y 216 pendientes de foto. Cinco presentaciones de dos piezas. |
| Revisar alta previa | 3 | `MS128CS3C`, `M256DCS3L` y `MEN128DTM` aparecen en una exportación histórica de Rappi. |
| Revisar condición | 6 | `PLCNPBT01P`, `PARCNCCSRJ`, `PARCPCSAZL`, `PARLCNCSGR`, `PLTCNCSRJO` y `PRLCOCSAMR` figuran en el reporte de revisión física. |
| Revisar ficha | 3 | `CBLC026NL` tiene conectores contradictorios entre el título y el ERP. `PRLXA28RS` tiene un conflicto de modelo S28H/S28D. `TIBRH1BK` aparece como tinta en el nombre y como altavoz en el texto del ERP. |
| Excluido por peso y valor | 1 | `PARJBLBOMX4N`, JBL Boombox 4. |

De las fichas redactadas, 193 se basaron en el stock, 23 se redactaron tras una búsqueda del ERP sin ficha y una tras encontrar una ficha sin texto. En el control se aplicaron S/ 5 a 13 SKU, S/ 10 a 195 y S/ 50 a 25. Se validaron los precios contra el stock original y se confirmó el cierre de las pestañas del ERP al terminar la ampliación.

## Ampliación corregida · 46 fichas vigentes

Tras la aclaración del surtido, se retiraron 187 SKU de las 233 fichas de la primera ampliación. Se excluyeron 186 cases, estuches, fundas, micas, protectores, vidrios o láminas de hidrogel, además del router `RTZTMF937`, ZTE OLO MF937 blanco con chip Claro. El control corregido conserva las 246 filas, con 46 en plantilla, 187 excluidas por surtido y los otros 13 casos de la revisión inicial.

De las 46 fichas corregidas, 16 usan descripción del ERP y 30 usan texto redactado. Hay 17 enlaces de imagen disponibles, 29 fichas pendientes de foto y una presentación de dos piezas. El control registra 22 recargos de S/ 10 y 24 de S/ 50. Se verificó que los SKU retirados correspondieran al surtido descartado y que el Excel de alta conservara solo los SKU permitidos.

Quedaron 52 fichas preparadas entre los 6 SKU del piloto y los 46 de la ampliación corregida. Sigue pendiente el cotejo con el catálogo vigente, completar las fotos indicadas, confirmar la carga y la asociación en MiTienda y luego regularizar disponibilidad y unidades por sucursal.

## Archivos de trabajo y entregables

Los siguientes nombres son referencias del espacio de trabajo `Actualzar Stock`.

| Archivo | Contenido |
|---|---|
| `STOCKGENERAL21-11-2026.xls` | Inventario consolidado de Lima y Provincia, precios y promociones de origen. |
| `ProductosPersonalizados-es.xlsx` | Plantilla de creación de fichas. |
| `ProductosActualizacion-es (6).xlsx` y `ProductosActualizacion-PROVINCIA.xlsx` | Exportaciones de actualización utilizadas para el cruce inicial de catálogo. |
| `productos.xlsx` | Exportación del ERP usada para revisar marcas y números de parte. |
| `Reporte_de_Productos.xlsx` | Evidencia de revisión física para candidatos con condición pendiente. |
| `Productos_Personalizados_Piloto.xlsx` | Plantilla preparada con las seis fichas piloto. |
| `Control_Rappi_Lima_y_Provincia.xlsx` | Selección de candidatos, cantidades del piloto por tienda, precios y enlaces a fotos del piloto. |
| `Productos_Personalizados_Ampliacion.xlsx` | Plantilla histórica de 233 fichas, previa a la corrección de surtido. |
| `Control_Alta_Rappi_Seis_Tiendas.xlsx` | Control histórico de la primera ampliación. |
| `Productos_Personalizados_Ampliacion_Corregida.xlsx` | Plantilla vigente para las 46 fichas de la ampliación corregida. |
| `Control_Alta_Rappi_Seis_Tiendas_Corregido.xlsx` | Control vigente de los 246 candidatos con precios, fotos, exclusiones e incidencias. |

Los seis Excel de salida quedaron en `outputs/01a1ffa3-4b7a-7e23-bbd2-e60966d51503/`. Los datos intermedios de clasificación y de control estaban en `.stock-work/rappi/`. La revisión más reciente queda en los archivos con nombre `Corregida` o `Corregido`. El cotejo de catálogo previo a una nueva carga requiere exportaciones vigentes.
