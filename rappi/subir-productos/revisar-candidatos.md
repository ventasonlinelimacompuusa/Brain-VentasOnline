# Revisar candidatos adicionales

## Procedimiento aplicado el 21 de noviembre de 2026

1. Tomar los 4.127 SKU únicos de `STOCKGENERAL21-11-2026.xls`. Verificar que `TOTAL` coincida con la suma de los saldos del consolidado. Conservar el SKU exacto, el nombre y la fila de origen.
2. Cruzar contra los SKU presentes en las filas del piloto y de la ampliación auditada. Comparar también con los SKU marcados `En plantilla` en el control. Si un SKU está previsto en el control pero falta en la copia de la plantilla, registrar una diferencia de archivos para resolverla en ese lote.
3. Cruzar los códigos restantes con las exportaciones disponibles de Lima y Provincia del 17 y 18 de noviembre y con las descargas históricas. Quitar `compuusape_` únicamente para comparar. Registrar por separado los posibles alias de SKU o nombres que coincidan con otro producto.
4. Para esta revisión, apartar los SKU con menos de dos unidades en `TOTAL`, siguiendo el criterio de revisar artículos con más de una unidad. Informar el saldo en las seis tiendas y los almacenes `LIMA` y `PRINCIPAL` por separado del total. La regularización posterior aplica los [umbrales por tienda](../actualizar-stock/README.md#calcular-disponibilidad-y-unidades).
5. Aplicar las exclusiones de surtido y evaluar familia, categoría oficial, código apto para la plantilla y precio base válido. Tomar `PROMO` positiva o, si está vacía o en cero, `PRECIO`. Mantener en revisión las familias sin mapeo, los artículos con estado físico o variante dudosa y los productos con posible alta previa o duplicado.
6. Cotejar los candidatos de interés con el catálogo vigente antes de generar otra carga. Buscar la variante exacta en el ERP y seguir el [procedimiento de descripción e imagen](completar-fichas.md). Registrar el estado antes de incorporar el SKU y conservar la referencia de la revisión.

## Resultado del cruce

| Estado en el resumen | SKU |
|---|---:|
| Candidato adicional | 339 |
| Revisión de categoría | 22 |
| Diferencia entre archivos | 1 |
| Posible duplicado | 2 |
| Revisión de ficha previa | 9 |
| Revisión comercial | 243 |
| En archivos de alta | 56 |
| En exportaciones de MiTienda | 437 |
| Saldo total menor a dos | 1.064 |
| Excluido por surtido | 1.954 |
| **Total** | **4.127** |

De los 339 candidatos, 335 habían quedado fuera por los umbrales por tienda del filtro inicial. Hay 293 con saldo en el conjunto de las seis tiendas, `LIMA` y `PRINCIPAL`, y 46 con saldo en otros puntos del consolidado. Los grupos más numerosos son teclados y mouse (122), audífonos (40) y parlantes (32). Las 22 memorias RAM siguen en revisión de categoría. Los nueve casos de revisión de ficha arrastran observaciones de condición física o variante. Las 56 fichas contadas en archivos de alta son las 50 filas de la copia de la ampliación y las seis del piloto.

Se confirmó ficha, descripción e imagen en el ERP para estos seis candidatos. El saldo indicado corresponde al corte analizado.

| SKU | Producto | Stock total | Saldo en las seis tiendas y almacenes indicados |
|---|---|---:|---:|
| `AECSW84NG` | Amazon Echo Show 8 de 4.ª generación, negro | 50 | 40 |
| `MDKMSD6410` | MicroSD SanDisk de 64 GB | 19 | 6 |
| `DISOTE1TCX` | SSD TeamGroup CX2 de 1 TB | 15 | 5 |
| `CBUGRS177` | Cable Ugreen US177, 1 m (30875) | 13 | 4 |
| `TCK250RSA` | Teclado Logitech K250 Bluetooth, rosa | 13 | 7 |
| `HBST7134N` | Hub Teros TE-7134N 7 en 1, negro | 12 | 4 |

El reporte histórico `Revision_Productos_Adicionales_Rappi.xlsx` tuvo una hoja `Resumen` con el total de 4.127 SKU y una hoja `Detalle` con 616 filas. El detalle incluía SKU, nombre, estado, familia, saldo total, saldo en tiendas y almacenes, precio base y origen, categoría propuesta, observación, referencia ERP cuando se verificó y fila del inventario. La evidencia intermedia de clasificación está en `.stock-work/rappi/review-remaining.json`.

En esa revisión, la diferencia de archivos correspondía a `ASISALX5TO`. Al volver a leer la copia guardada para la consolidación también faltaba `ACDA2598B0`. El recuento actualizado pasó a 55 fichas en archivos de alta y dos diferencias, con el resto de totales igual. En la [primera consolidación](consolidar-lote.md), 34 de los 339 candidatos pasaron al Excel de alta y 305 quedaron pendientes. El [control vigente por tienda](validar-stock-para-alta.md) refleja la clasificación posterior.
