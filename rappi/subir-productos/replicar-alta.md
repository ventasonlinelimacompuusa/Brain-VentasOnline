# Replicar el alta masiva de productos en Rappi

La preparación termina con dos Excel del mismo corte. La plantilla oficial contiene una ficha por SKU. El control conserva los saldos, precios, fuentes y motivos de cada decisión. Las seis tiendas son Plaza Norte, Plaza Lima Sur, Mall del Sur, Arequipa, Cerro Colorado y Cusco.

## 1. Preparar los archivos de trabajo

| Insumo | Qué comprobar al abrirlo |
|---|---|
| Inventario del corte | En el corte vigente se usó `STOCK-23-11-2026.xls`. Ubicar la hoja `STOCK ALMACENES` y registrar fecha, nombre del archivo y fila de origen de cada código. |
| Exportaciones de `Productos` de MiTienda | Obtener Lima y Provincia y comprobar que cubran las seis sucursales. Conservar SKU, nombre, tienda e ID de producto. |
| Plantilla `Productos personalizados` | Hacer una copia de `ProductosPersonalizados-es.xlsx`. Confirmar las cabeceras, la primera fila de datos y los desplegables. |
| Última plantilla y último control | Si se retoma un lote, abrir ambos y comprobar qué SKU quedaron en el archivo guardado, cuáles están pendientes y cuáles ya fueron cargados. |
| ERP de Compuusa | Tener acceso a **Productos Web** y a la ficha de producto. El control debe guardar la referencia a la ficha y el resultado de la consulta. |

Hacer el cruce en una copia del control. Mantener `CODIGO` como texto desde la importación y copiar `PRODUCTO` tal como aparece. Para comparar el corte del 23/11 se usó el código completo convertido a mayúsculas y sin espacios en los extremos. Conservar el código original para el alta. Si el código de origen necesita esa corrección para coincidir, dejarlo en revisión. Detectar duplicados antes de buscar saldos. Si falta una ficha del lote previo en el nuevo inventario, conservarla en el control con estado `No figura en el nuevo stock` y dejar vacíos los saldos de origen.

## 2. Elegir los candidatos y descartar altas repetidas

1. Cruzar con la exportación vigente de MiTienda por código y tienda. Para comparar, retirar únicamente las repeticiones iniciales de `compuusape_` de los SKU de esa exportación. Preservar el SKU original del portal y el `CODIGO` original del inventario.
2. Si MiTienda ya tiene la ficha, registrar su ID y las sucursales en que aparece. Usar esa ficha para revisar asociaciones pendientes. Una coincidencia por nombre requiere comprobar modelo, color, capacidad o número de parte.
3. En un lote nuevo, revisar el inventario completo. Al retomar un lote, comparar los SKU de la última plantilla con el control. Volver a comprobar saldo, surtido, catálogo y precio con el corte nuevo. Reutilizar la ficha validada cuando el código y el nombre coincidan. Si cambia el nombre, verificar la variante en el ERP. Conservar los motivos de exclusión y los pendientes.
4. Aplicar el [surtido acordado](seleccionar-productos.md#surtido-acordado), incluidas las exclusiones de garantía, repuestos, cases, estuches, micas, protectores, vidrios y el router `RTZTMF937`. Una memoria RAM puede ser candidata. Si falta una categoría oficial aplicable, registrar `Pendiente categoría`. Una variante o condición física dudosa también queda para revisión.

## 3. Validar el saldo físico por tienda

Copiar el `TOTAL` a la columna `L` del control como referencia y leer las seis cantidades físicas de la misma fila del inventario. Confirmar por encabezado, ya que la posición de las columnas puede cambiar entre archivos.

En el corte del 23/11/2026, filtrar primero por `TOTAL`. El alta requiere un total de al menos dos unidades. Después aplicar el mínimo de tres unidades físicas en una misma tienda. [Aplicación del criterio y archivos del 23/11/2026](historial.md#corte-del-23112026)

| Tienda Rappi | Encabezado físico del inventario | Columna del control vigente |
|---|---|---|
| Plaza Norte | `PLAZA NORTE` | `Q` |
| Plaza Lima Sur | `P. LIMA SUR` | `R` |
| Mall del Sur | `MALL DEL SUR` | `S` |
| Arequipa | `TIENDA MA.` | `T` |
| Cerro Colorado | `T. CERRO` | `U` |
| Cusco | `RP. CUSCO` | `V` |

1. Validar que las seis celdas contengan enteros desde cero. Una celda vacía, un texto o un saldo inválido requiere verificar el origen. Usar cero cuando la fuente registre cero.
2. En la hoja `Productos` del control, calcular `W5` con `=MAX(Q5:V5)` en las filas con inventario. En `X`, escribir las tiendas con tres o más unidades, en el orden de la tabla.
3. Con un máximo de **3 o más**, el SKU supera la revisión de stock. Con máximo de **1 o 2**, registrar `Saldo menor a 3 en cada tienda`. Si las seis tiendas tienen **0**, registrar `Sin saldo en tiendas Rappi`. El máximo se calcula sobre las seis columnas físicas. `TOTAL`, `LIMA`, `PRINCIPAL`, Tacna y otros almacenes se usan como datos de referencia cuando explican el saldo.
4. Conservar `TAUF75BDS` como única excepción al mínimo físico. En el corte del 23/11 pasó el filtro de `TOTAL` con 10 unidades, tiene 8 en `LIMA` y cero en las seis tiendas. Registrar `En plantilla por excepción` con la observación de disponibilidad pendiente de verificación por sucursal.
5. El saldo suficiente permite revisar el alta. Registrar `En plantilla` solo cuando también se hayan validado la categoría, el precio, la marca, la ficha y su variante. Las fotos pendientes se anotan para completar antes de publicar.

Registrar `LIMA` en `Y` y `PRINCIPAL` en `Z`. Calcular la suma visible `AA5` con `=SUMA(Q5:V5;Y5:Z5)` y la diferencia `AB5` con `=L5-AA5`. Guardar la fila original del inventario en `AC`. La diferencia es un dato de conciliación. La decisión por tienda se calcula con `Q:V`.

| Ejemplo | Stock total | Saldos comprobados | Decisión en el corte del 21/11/2026 |
|---|---:|---|---|
| Cable Superaz `CBS061ERJO` | 7 | Mall del Sur 4, Plaza Lima Sur 1, Arequipa 1 | Supera el mínimo en Mall del Sur. |
| Adaptador Baseus `ADBSTPCV8` | 10 | Arequipa 5, Cerro Colorado 3 | Supera el mínimo en dos tiendas. Se crea una sola ficha. |
| Hub Ugreen `AHUBCM693` | 16 | Arequipa 2 y una unidad en cada una de las otras cinco tiendas | Su máximo físico es 2 y quedó fuera del alta. |
| Cable Dixon `CABLUTPCT5` | 75 | Tacna 75, las seis tiendas en 0 | Quedó fuera del alta. |
| Teclado Aula F75 Max `TAUF75BDS` | 10 | Almacén `LIMA` 10, las seis tiendas en 0 | Excepción para crear la ficha. Confirmar saldo por sucursal antes de activar disponibilidad. |

El umbral de 13 unidades consolidadas corresponde al [lote anterior de 67 fichas](validar-stock-para-alta.md#revisión-anterior--13-unidades-totales-o-3-en-tienda). En el lote de 42 del 21/11 y en los cortes posteriores se usa el saldo físico y la excepción indicada.

## 4. Completar la ficha y calcular el precio

1. Buscar el SKU exacto en **Productos Web** del ERP y abrir la ficha con la flecha. Confirmar código, modelo y variante. Copiar íntegramente la descripción web y anotar la referencia y el enlace de la foto. Usar la pauta de la [guía de fichas](completar-fichas.md#descripción-y-marca) para documentar búsquedas sin ficha, fichas vacías y textos contradictorios. Ante un fallo de acceso, dejar la consulta pendiente. Cerrar las pestañas abiertas para la revisión al terminar.
2. En `Productos`, llenar desde `B6:K6` hacia abajo. Usar la categoría exacta del desplegable, nombre del inventario, SKU como texto, marca confirmada o `Generico` si se desconoce y el portal lo admite, EAN vacío, descripción, `NO` en pesable, `NO` en preempaquetado, cantidad de la presentación y `Und (unidades)`. Un cable individual lleva cantidad 1. Un conjunto de teclado y mouse vendido como dos piezas lleva 2. Las cantidades por tienda quedan en el control.
3. En el control, registrar `PRECIO` y `PROMO` en `F:G`. Usar una promoción numérica positiva como base en `H`. Cuando está vacía o vale cero, tomar un precio regular válido. Registrar el origen en `I` y el recargo en `J`. Los importes inválidos quedan pendientes.
4. Aplicar un solo recargo según la [regla de precios acordada](calcular-precios.md). En este corte se usó S/ 50 para discos externos y otros artículos de base desde S/ 100, S/ 5 para un artículo pequeño con base de S/ 20 y S/ 10 en los demás artículos de base inferior a S/ 100. En `K5` se puede calcular el resultado con `=REDONDEAR(H5+J5;2)` cuando ambos importes están confirmados. Por ejemplo, el Superaz `CBS061ERJO` tomó S/ 19 de promoción y quedó en **S/ 29**. El parámetro de comisión quedó fuera de esta etapa.

## 5. Cotejar los archivos antes de entregar

- Reabrir ambos libros desde disco. Verificar que el conjunto de SKU de la plantilla coincida con la unión de `En plantilla` y `En plantilla por excepción` en el control, sin filas duplicadas. Los pendientes conservan su motivo en el control.
- Cotejar SKU, nombre, seis saldos y total contra la fila del inventario registrada en `AC`. Comprobar la exclusión con `TOTAL` de una unidad y los límites físicos de 0, 2 y 3. Para cada admitido ordinario debe figurar al menos una tienda en `X`. Para la excepción Aula debe constar la observación de disponibilidad pendiente.
- Verificar categoría oficial, descripción y su origen, modelo de la foto, marca, EAN, los dos indicadores, cantidad comercial y unidad. Comprobar que la plantilla mantenga las hojas oficiales y que los desplegables lleguen a la última fila.
- Comparar la base y el recargo con el inventario y recalcular el precio final. Distinguir los pendientes de foto de los pendientes de categoría, descripción, condición o cruce con MiTienda.
- Guardar la plantilla y el control juntos. Registrar fecha del corte, archivos de origen, regla aplicada, número de SKU seleccionados, incidencias y nombre de los entregables. Identificar la versión vigente antes de conservar las copias anteriores en el historial.

### Comprobación del corte del 23/11/2026

Conciliar 1.846 SKU del inventario y un SKU ausente del lote previo en el control. De los 42 SKU de la plantilla anterior, 41 se conservan y `UGR50654` queda como ausente. Las siete altas nuevas dejan 48 filas en la plantilla. Los [resultados del corte](historial.md#corte-del-23112026) registran los estados, las incorporaciones y las rutas de ambos Excel.

### Referencia del corte del 21/11/2026

El inventario tenía 4.127 códigos únicos. El recorte físico partió de los **416 SKU** del control ya consolidado y de las **67 fichas** de la etapa anterior. El resultado fue **42 fichas** en la plantilla y **416** filas en el control.

| Estado del control del 21/11/2026 | SKU |
|---|---:|
| En plantilla | 41 |
| En plantilla por excepción | 1 |
| Pendiente categoría | 9 |
| Saldo menor a 3 en cada tienda | 314 |
| Sin saldo en tiendas Rappi | 51 |
| **Total** | **416** |

De las 67 fichas anteriores se retiraron 25. Veintiuna tenían un máximo de 1 o 2 en una tienda y cuatro tenían 0 en las seis. Quedaron tres fotos por completar, de `ADBSTPCV8`, `ADAPINT2UM` y `CBS061ERJO`. El [historial del 21/11/2026](historial.md#revisión-del-21112026--saldo-físico-en-tiendas-rappi) y la [validación por tienda](validar-stock-para-alta.md#resultado-del-cruce-del-21112026) identifican el inventario y los dos archivos de ese corte.

## 6. Registrar la carga y regularizar después

Cuando se ejecute la carga, usar el archivo de alta vigente y registrar por SKU el resultado, el ID de producto o el motivo del rechazo. Comprobar las asociaciones en las seis tiendas y conservar las aceptadas antes de reintentar las rechazadas. La carga y sus asociaciones siguen pendientes de confirmación.

Para ajustar la disponibilidad, partir de una exportación posterior de MiTienda y un inventario reciente. Aplicar la [guía de actualización de stock](../actualizar-stock/README.md) y las reglas de [Lima](../actualizar-stock/lima.md) y [Provincia](../actualizar-stock/provincia.md). Esas reglas incluyen, en su etapa correspondiente, el uso de `LIMA` para Mall del Sur y la condición de `TIENDA MA.` para usar `PRINCIPAL` en Arequipa. Registrar por tienda las unidades vendibles, los productos inhabilitados y cualquier saldo pendiente.

| Registro para el siguiente lote | Qué completar |
|---|---|
| Fuentes | Fecha del inventario y exportaciones, hoja y sucursales cubiertas. |
| Preparación | Cantidad de candidatos, admitidos, excepciones y pendientes por motivo. |
| Entrega | Nombre de los dos Excel y fecha de verificación. |
| MiTienda | Fecha de carga, SKU aceptados y rechazados, ID de ficha y asociaciones por tienda. |
| Disponibilidad | Corte usado, saldo por tienda y resultado de la importación de disponibilidad. |
