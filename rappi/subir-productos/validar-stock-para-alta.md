# Validar stock consolidado y físico para el alta

El criterio aplicado en la última revisión del 21 de noviembre de 2026 admite productos desde 13 unidades de stock total o desde 3 unidades físicas en una de las seis tiendas. Se aplica por SKU antes de crear su ficha. Las fichas elegidas se preparan para las seis tiendas. La disponibilidad se calcula después del alta con el [procedimiento de actualización de stock](../actualizar-stock/README.md).

## Cómo aplicar el criterio

1. Cruzar los candidatos por código exacto con `STOCKGENERAL21-11-2026.xls`, hoja `STOCK ALMACENES`. Leer `TOTAL` y los saldos físicos de `PLAZA NORTE`, `P. LIMA SUR`, `MALL DEL SUR`, `TIENDA MA.`, `T. CERRO` y `RP. CUSCO`. Registrar `LIMA` y `PRINCIPAL` como almacenes en columnas propias.
2. Si `TOTAL` es mayor o igual a 13, registrar `Stock total`. Si `TOTAL` es menor que 13 y una de las seis columnas de tienda tiene al menos 3, registrar `Stock en tienda`. Evaluar cada sucursal por separado con su saldo físico directo. Los almacenes contribuyen al total consolidado. Las sumas compartidas de Mall del Sur y Arequipa se aplican durante la regularización de disponibilidad.
3. Si el usuario indica una inclusión específica, registrar `Excepción indicada`, conservar los saldos de origen y anotar la discrepancia que deba confirmarse. Registrar `Fuera del mínimo` en el resto y conservar esos SKU en el control con estado `Excluido por stock`.
4. Entre los SKU que cumplen la regla, llevar a la plantilla las fichas con categoría y descripción validadas. Conservar los pendientes de categoría, modelo o variante en el control. Cotejar el catálogo vigente por SKU y tienda antes de cargar.

| Caso | Stock consolidado | Saldo físico relevante | Cómo se trató |
|---|---:|---|---|
| Ejemplo del criterio | 6 | Mall del Sur tiene 5 | Califica por stock en tienda. |
| `CBS061ERJO`, cable Superaz | 7 | Mall del Sur tiene 4 | Admitido por stock en tienda. |
| `TCMUHGT12`, combo Havit GTK12CM | 15 | Las 15 unidades están en Tacna | Admitido por stock total, con ficha exacta verificada en el ERP. |
| `TAUF75BDS`, Aula F75 Max RGB Black/Degraded S/Reaper | 10 | El inventario muestra 10 en `LIMA` y cero en las seis tiendas | Inclusión solicitada. Confirmar la sucursal y el saldo físico al regularizar. |

## Resultado y pendientes

Se revisaron los 416 registros del control consolidado. Se conservaron las 30 fichas de la revisión de mínimo 20 y se agregaron 37. De las agregadas, 28 entraron por stock total, ocho por saldo físico en una tienda y una por inclusión solicitada. De esas 37, 36 se recuperaron del consolidado inicial y una fue el combo Havit, verificado en el ERP durante esta revisión.

| Resultado | SKU |
|---|---:|
| En plantilla por stock total | 58 |
| En plantilla por stock en tienda | 8 |
| En plantilla por inclusión solicitada | 1 |
| **Total en plantilla** | **67** |
| Excluidos por stock | 337 |
| Memorias RAM pendientes de categoría | 10 |
| Fichas con descripción ERP contradictoria | 2 |
| **Total en el control** | **416** |

Los dos conflictos que cumplen la regla de stock corresponden a `PRCNCCSPAZ`, parlante Conceptronic cuyo color azul difiere del naranja descrito en el ERP, y `TCLGPRG213`, Logitech G213 Prodigy cuya descripción corresponde a otro modelo. Las 10 RAM que cumplen la regla siguen pendientes de categoría. Las seis fichas pendientes de foto son `PDMOCDENC`, `CACA6CACOD`, `CABLUTPCT5`, `ADBSTPCV8`, `ADAPINT2UM` y `CBS061ERJO`.

De las 67 fichas, 61 conservan la descripción del ERP, cuatro se redactaron tras búsquedas sin ficha y dos tras comprobar que la ficha estaba vacía. El control registra 33 recargos de S/ 10 y 34 de S/ 50 en las fichas admitidas.

## Archivos vigentes y comprobación

Usar `Productos_Personalizados_Rappi_Stock_Por_Tienda.xlsx` y `Control_Alta_Rappi_Stock_Por_Tienda.xlsx`, en `outputs/01a1ffa3-4b7a-7e23-bbd2-e60966d51503/`. La plantilla previa `Productos_Personalizados_Rappi.xlsx` contiene 30 fichas y quedó abierta en Excel al entregar el lote de 67.

En la hoja `Productos` del control, `L` contiene el total, `Q:V` los seis saldos físicos, `W:X` los saldos de `LIMA` y `PRINCIPAL`, e `Y` el criterio aplicado. El control mantiene SKU, categoría, marca, precio, fuente de descripción y observación. Antes de entregar, verificar los saldos de cada código contra el inventario, las fichas de la plantilla contra el control y que las 30 filas previas se hayan conservado celda por celda. La evidencia intermedia está en `.stock-work/rappi/store-stock.json`.
