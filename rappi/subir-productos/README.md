# Subir productos nuevos a las seis tiendas

El flujo confirmado prepara una ficha por SKU para asociarla a Plaza Norte, Plaza Lima Sur, Mall del Sur, Arequipa, Cerro Colorado y Cusco. La disponibilidad de cada sucursal se regulariza después con la [guía de actualización de stock](../actualizar-stock/README.md).

La [guía para replicar el alta en Excel](replicar-alta.md) reúne los archivos, el cruce por SKU, las columnas por tienda, los ejemplos del último corte y los controles de entrega.

| Paso | Instrucciones | Resultado esperado |
|---|---|---|
| 1. Elegir SKU | [Seleccionar y revisar duplicados](seleccionar-productos.md) y [validar stock para el alta](validar-stock-para-alta.md) | Lista de candidatos con saldo, criterio de ingreso y motivos de exclusión. |
| 2. Preparar catálogo | [Completar fichas, descripciones e imágenes](completar-fichas.md) | Copia de `ProductosPersonalizados-es.xlsx` con una fila por SKU. |
| 3. Preparar precios | [Calcular el precio de venta](calcular-precios.md) | Control por código con precio regular, promoción, base, recargo y precio final. |
| 4. Verificar y cargar | [Validación y continuidad](#validación-y-continuidad) y [revisar el reporte de Rappi](revisar-reporte-de-alta.md) | Resultado de alta por SKU, ID y observaciones para la asociación. |
| 5. Consolidar versiones | [Procedimiento de consolidación](consolidar-lote.md) | Una plantilla con los SKU verificados y un control para retomar pendientes. |

## Validación y continuidad

1. Cotejar los SKUs contra el catálogo vigente de las seis tiendas. Si un SKU existe, reutilizar su ficha y revisar las asociaciones pendientes. Confirmar las variantes y registrar cualquier conflicto o SKU histórico.
2. Validar cada fila contra `CODIGO` y `PRODUCTO` del stock. Comprobar la unicidad, las categorías de la plantilla, la marca, el EAN vacío, los dos indicadores en `NO`, la presentación del producto y la procedencia de la descripción. Verificar las fotos por variante y comparar los importes del control con el inventario de origen.
3. Volver a abrir la plantilla y el control. Verificar que se conserven las instrucciones y las listas desplegables, que las validaciones cubran todas las filas nuevas y que los SKU de la plantilla coincidan con los admitidos en esa versión del control. Resolver los rechazos de formato con una copia corregida y mantener el detalle de lo ya aceptado para evitar repetir altas.
4. Al ejecutar la carga, guardar el `-SUMMARY...csv` y cotejarlo con la plantilla enviada. Registrar las fichas creadas, las existentes, las categorías asignadas y los rechazos según la [guía de revisión del reporte](revisar-reporte-de-alta.md).
5. Para configurar precio y disponibilidad por sucursal después del alta, partir de la [exportación de asociación](../asociar-productos/README.md) y del inventario reciente. Registrar el resultado de esa importación por SKU y tienda.

## Punto de partida para retomar el trabajo

El lote del 23/11/2026 ya tiene [resultado de carga](historial.md#resultado-de-la-carga-en-rappi). Rappi creó 22 fichas, identificó 24 existentes y dejó dos pendientes por imágenes. Usar el control de ese corte para resolver las incidencias y el [Excel de asociación corregido](../asociar-productos/historial.md#archivos-del-corte) para los SKU por sucursal. La importación de ese Excel queda por confirmar.

El [historial](historial.md#corte-del-23112026) identifica la plantilla y el control de las 48 fichas enviadas. Para actualizar la selección con un nuevo corte, consultar el [criterio de stock total y físico por tienda](validar-stock-para-alta.md) y verificar los datos que cambiaron.
