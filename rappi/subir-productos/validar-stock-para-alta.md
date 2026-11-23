# Validar stock consolidado y físico para el alta

## Criterio vigente · mínimo físico por tienda

Admitir un SKU cuando al menos una de las seis tiendas de Rappi tenga **3 unidades físicas o más**. Evaluar cada sucursal por separado. El saldo consolidado se conserva como referencia. Los saldos de almacenes, puntos ajenos a Rappi y las unidades repartidas entre sucursales quedan fuera del cálculo de admisión. Usar las columnas físicas `PLAZA NORTE`, `P. LIMA SUR`, `MALL DEL SUR`, `TIENDA MA.`, `T. CERRO` y `RP. CUSCO` del inventario. `TAUF75BDS`, Aula F75 Max, es la única excepción solicitada. Verificar el saldo de cada sucursal al [regularizar disponibilidad](../actualizar-stock/README.md).

Para repetir el cruce en otro corte, consultar el [mapeo de columnas y la comprobación en Excel](replicar-alta.md#3-validar-el-saldo-físico-por-tienda).

Desde el corte del 23/11/2026, comprobar primero que `TOTAL` sea de al menos dos unidades. Luego usar los saldos directos de cada tienda para comprobar el mínimo físico. En el control, `Y:Z` separa los almacenes `LIMA` y `PRINCIPAL`, y `AB` registra la diferencia entre `TOTAL` y la suma visible. La excepción del Aula aplica al mínimo físico. [Archivos y resultados del 23/11/2026](historial.md#corte-del-23112026)

### Resultado del cruce del 21/11/2026

Con el corte `STOCKGENERAL21-11-2026.xls`, se validaron 416 SKU del control y se volvió a filtrar la plantilla de 67 fichas. Quedaron 42, con 41 que cumplen el mínimo físico y una excepción. Se retiraron 25, de las cuales cuatro tenían cero en las seis tiendas y 21 tenían un máximo de una o dos unidades en cualquier sucursal. Nueve RAM tienen saldo físico suficiente y siguen pendientes de categoría. Tres fichas de la plantilla requieren foto.

| SKU | Total de referencia | Saldo físico relevante | Resultado |
|---|---:|---|---|
| `CABLUTPCT5`, cable Dixon | 75 | 75 en Tacna, cero en las seis tiendas | Fuera del alta. |
| `AHUBCM693`, hub Ugreen | 16 | Máximo de 2 en Arequipa, 1 en cada una de las otras tiendas | Fuera del alta. |
| `TAUF75BDS`, Aula F75 Max | 10 | 10 en el almacén LIMA, cero en tiendas | Única excepción de alta. Confirmar el saldo físico antes de activar disponibilidad. |
| `CBS061ERJO`, cable Superaz | 7 | 4 en Mall del Sur | En plantilla, califica en Mall del Sur. |

| Tienda | Fichas con 3 o más unidades físicas |
|---|---:|
| Plaza Norte | 12 |
| Plaza Lima Sur | 5 |
| Mall del Sur | 18 |
| Arequipa | 19 |
| Cerro Colorado | 13 |
| Cusco | 12 |

Un mismo SKU puede calificar en varias tiendas. El control registra el saldo por sucursal en `Q:V`, el máximo en `W` y las tiendas que alcanzan el mínimo en `X`. El valor de la columna `TOTAL` del inventario se muestra en `L` como referencia. Antes de entregar, se comprobaron los saldos de los 416 SKU contra el inventario y los campos de las 42 fichas contra la versión anterior.

Los archivos de ese corte son `Productos_Personalizados_Rappi_Saldo_Fisico.xlsx` y `Control_Alta_Rappi_Saldo_Fisico.xlsx`, en `outputs/01a2000a-0250-73d0-8c9b-3470080ceb13/`. Las fotos pendientes correspondían a `ADBSTPCV8`, `ADAPINT2UM` y `CBS061ERJO`.

## Revisión anterior · 13 unidades totales o 3 en tienda

Esta revisión del 21 de noviembre de 2026 produjo la versión histórica de 67 fichas. Admitía productos desde 13 unidades de stock total o desde 3 unidades físicas en una de las seis tiendas.

### Cómo se aplicó el criterio anterior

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

### Resultado de la revisión anterior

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

### Archivos de la revisión anterior

Se entregaron `Productos_Personalizados_Rappi_Stock_Por_Tienda.xlsx` y `Control_Alta_Rappi_Stock_Por_Tienda.xlsx`, en `outputs/01a1ffa3-4b7a-7e23-bbd2-e60966d51503/`. La plantilla previa `Productos_Personalizados_Rappi.xlsx` contenía 30 fichas y quedó abierta en Excel al entregar el lote de 67.

En la hoja `Productos` del control, `L` contiene el total, `Q:V` los seis saldos físicos, `W:X` los saldos de `LIMA` y `PRINCIPAL`, e `Y` el criterio aplicado. El control mantiene SKU, categoría, marca, precio, fuente de descripción y observación. Antes de entregar, verificar los saldos de cada código contra el inventario, las fichas de la plantilla contra el control y que las 30 filas previas se hayan conservado celda por celda. La evidencia intermedia está en `.stock-work/rappi/store-stock.json`.
