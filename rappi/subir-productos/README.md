# Subir productos nuevos a las seis tiendas

El flujo confirmado prepara una ficha por SKU para asociarla a Plaza Norte, Plaza Lima Sur, Mall del Sur, Arequipa, Cerro Colorado y Cusco. La disponibilidad de cada sucursal se regulariza después con la [guía de actualización de stock](../actualizar-stock/README.md).

La [guía para replicar el alta en Excel](replicar-alta.md) reúne los archivos, el cruce por SKU, las columnas por tienda, los ejemplos del último corte y los controles de entrega.

| Paso | Instrucciones | Resultado esperado |
|---|---|---|
| 1. Elegir SKU | [Seleccionar y revisar duplicados](seleccionar-productos.md) y [validar stock para el alta](validar-stock-para-alta.md) | Lista de candidatos con saldo, criterio de ingreso y motivos de exclusión. |
| 2. Preparar catálogo | [Completar fichas, descripciones e imágenes](completar-fichas.md) | Copia de `ProductosPersonalizados-es.xlsx` con una fila por SKU. |
| 3. Preparar precios | [Calcular el precio de venta](calcular-precios.md) | Control por código con precio regular, promoción, base, recargo y precio final. |
| 4. Verificar y cargar | [Validación y continuidad](#validación-y-continuidad) | Registro por SKU y sucursal de la importación, la asociación y cualquier rechazo. |
| 5. Consolidar versiones | [Procedimiento de consolidación](consolidar-lote.md) | Una plantilla con los SKU verificados y un control para retomar pendientes. |

## Validación y continuidad

1. Cotejar los SKUs contra el catálogo vigente de las seis tiendas. Si un SKU existe, reutilizar su ficha y revisar las asociaciones pendientes. Confirmar las variantes y registrar cualquier conflicto o SKU histórico.
2. Validar cada fila contra `CODIGO` y `PRODUCTO` del stock. Comprobar la unicidad, las categorías de la plantilla, la marca, el EAN vacío, los dos indicadores en `NO`, la presentación del producto y la procedencia de la descripción. Verificar las fotos por variante y comparar los importes del control con el inventario de origen.
3. Volver a abrir la plantilla y el control. Verificar que se conserven las instrucciones y las listas desplegables, que las validaciones cubran todas las filas nuevas y que los SKU de la plantilla coincidan con los admitidos en esa versión del control. Resolver los rechazos de formato con una copia corregida y mantener el detalle de lo ya aceptado para evitar repetir altas.
4. Si se ejecuta la carga, empezar por el lote piloto. Registrar qué aceptó MiTienda, los identificadores de las fichas creadas, los rechazos y las asociaciones confirmadas en cada sucursal. Confirmar en el portal las imágenes, las fichas y el precio antes de ampliar el lote.
5. Para regularizar la disponibilidad tras el alta, obtener una exportación de actualización de las seis tiendas y un corte reciente del inventario. Usar los SKU tal como figuren en las filas del portal y aplicar el procedimiento por región. Registrar el resultado de la importación de stock aparte del resultado de alta.

## Punto de partida para retomar el trabajo

Para retomar el alta, usar `Productos_Personalizados_Rappi_23-11-2026.xlsx` y `Control_Alta_Rappi_23-11-2026.xlsx`. La plantilla contiene 48 fichas. Se excluyen los SKU con `TOTAL` de una unidad y se mantiene el mínimo físico de tres unidades en una misma tienda, con el Aula F75 Max como excepción de alta. El control incluye los 1.846 SKU del nuevo corte y un SKU de la plantilla previa ausente del inventario. El [registro del 23/11/2026](historial.md#corte-del-23112026) detalla los cambios y la ubicación local de los Excel. Quedan por confirmar el catálogo vigente, la carga y la asociación en el portal.

El [historial](historial.md) conserva las etapas anteriores. Para actualizar la selección con un nuevo corte, consultar el [criterio de stock total y físico por tienda](validar-stock-para-alta.md) y verificar los datos que cambiaron.
