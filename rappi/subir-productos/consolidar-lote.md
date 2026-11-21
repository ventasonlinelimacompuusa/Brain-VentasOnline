# Consolidar la plantilla de alta y el control

La primera consolidación del 21 de noviembre de 2026 reunió las filas de la ampliación guardada, el piloto y las nuevas fichas verificadas. Se entregó con los nombres `Productos_Personalizados_Rappi.xlsx` y `Control_Alta_Rappi.xlsx`. Esta página conserva el procedimiento y los resultados de esa etapa. Los archivos vigentes figuran en la [revisión de stock total y por tienda](validar-stock-para-alta.md).

## Preparación y verificación

1. Leer los SKU y las celdas de la ampliación guardada y del piloto. Conservar los cambios de la copia guardada y cotejarla con el control previo. En este lote quedaron fuera `ASISALX5TO` y `ACDA2598B0`, ausentes en la copia guardada de la ampliación.
2. Revisar la lista de candidatos por SKU exacto en el ERP. Copiar su descripción cuando coincida con el producto del stock. Redactar solamente tras verificar que la ficha está vacía o ausente. Apartar los conflictos de variante o modelo y conservar el motivo en el control. Ver la [guía de fichas](completar-fichas.md).
3. Crear la plantilla con una fila por SKU. Comprobar que los campos de las fichas previas se hayan conservado, que cada nueva fila corresponda al nombre y código exactos del inventario, y que las categorías, indicadores, cantidades y validaciones de la plantilla cubran todas las filas.
4. Volver a abrir la plantilla y el control y cotejar el conjunto de SKU. Comprobar que los pendientes estén en el control, el EAN esté vacío en la plantilla y el precio del control corresponda a la base más el recargo. Verificar que la descripción de cada ficha nueva coincida con la evidencia del ERP o con el estado documentado de ficha vacía. Validar los archivos antes de retirar versiones previas de la carpeta de entrega.

## Resultado del lote

| Estado | SKU |
|---|---:|
| De la ampliación guardada | 49 |
| Del piloto | 6 |
| Fichas nuevas incorporadas | 34 |
| **Total en la plantilla de alta** | **89** |
| Pendiente de verificación en ERP | 298 |
| Ficha contradictoria | 4 |
| Revisar condición física | 3 |
| Pendiente de categoría de RAM | 22 |
| **Total pendiente en el control** | **327** |

El control contiene 416 registros en total. Conserva los 339 candidatos de la [revisión adicional](revisar-candidatos.md). De ellos, 34 pasaron a la plantilla y 305 quedaron pendientes. También conserva las 22 memorias RAM pendientes de categoría y las 55 fichas de las versiones anteriores incorporadas al lote.

De las 34 fichas nuevas, 33 usan descripción del ERP y una (`PDMOCDENC`) se redactó después de confirmar que su ficha tenía el campo vacío. En todo el lote, 84 descripciones provienen del ERP, tres se redactaron tras confirmar una ficha vacía y dos tras una búsqueda por código sin ficha. Hay cinco fotos pendientes, correspondientes a `ADBSTPCV8`, `ADAPINT2UM`, `CBS061ERJO`, `PDMOCDENC` y `TINEPS67L80`.

| SKU pendiente | Diferencia detectada |
|---|---|
| `PRCNCCSPAZ` | El stock indica azul y la descripción del ERP dice naranja. |
| `TCLGPRG213` | El stock indica Logitech G213 Prodigy y el ERP describe Atlas Spectrum sin teclado numérico. |
| `PRXIACTAZ` | El stock indica Xiaomi Pocket S28H azul/gris y el ERP describe S28D gris. |
| `TINEPS673M` | El stock indica T6733 magenta y el ERP describe T6736 magenta claro. |

El control conserva las observaciones de condición física de `PARLCNCPVD`, `PRCNCCSAMR` y `PRCLPBT1NG`. Los precios del lote se registraron en soles, con `PROMO` positiva o `PRECIO` regular como base. Hay 40 fichas con recargo de S/ 10 y 49 con S/ 50. Para los pendientes, el precio del control sirve de referencia para la evaluación.

Los dos Excel de esta etapa se entregaron en `outputs/01a1ffa3-4b7a-7e23-bbd2-e60966d51503/`. Después de la validación se movieron los nueve Excel de etapas anteriores a `.stock-work/rappi/versiones-reemplazadas/`. La copia de 89 fichas y su control están en la subcarpeta `antes-minimo-20-d923328718d5/` de ese archivo histórico. La evidencia de la consolidación quedó en `.stock-work/rappi/mass-consolidated.json` y las consultas del ERP en `.stock-work/rappi/mass-erp-captures.json`.

Antes de publicar, cotejar el catálogo vigente de MiTienda, completar las fotos pendientes y registrar la carga y asociación por sucursal. Regularizar disponibilidad y unidades por tienda después del alta.
