# Actualizar publicaciones existentes en Mercado Libre

## Preparar stock y cruce

1. Guardar una copia de `MERCADO LIBRE.xlsx` y del inventario del día. En el corte documentado se usó `STOCK-LIMA-MALL-24.11.2026.xls`. Identificar por encabezado `CODIGO`, `PRODUCTO`, `LIMA`, `MALL DEL SUR`, `PRECIO` y `PROMO`. Validar los dos saldos como enteros no negativos y sumar `LIMA + MALL DEL SUR` por código exacto. Conservar el saldo cero para detectar publicaciones sin unidades vendibles.
2. Aplicar las exclusiones de surtido acordadas. Registrar en `Consultar` las familias parecidas a la lista de exclusión o con saldo inválido antes de decidir. Conservar la razón por SKU. Ver [decisiones del corte](historial.md#24-de-noviembre--depuración-y-actualización-de-stock).
3. Cruzar con la hoja `Publicaciones`, desde la fila 6 en la exportación documentada. Usar el SKU existente en `E` cuando coincida con inventario y variante. Si falta, cotejar título, modelo, número de parte, color y presentación antes de escribir un SKU. Las coincidencias ambiguas y los códigos ausentes quedan en revisión.
4. Conservar número de publicación y número de producto de Mercado Libre. Usar ambos para distinguir variantes y publicaciones que comparten saldo.

## Calcular cantidades publicables

| Saldo físico combinado por SKU | Cupo publicable |
|---:|---:|
| 0 a 2 | 0 |
| 3 a 4 | 1 |
| 5 o más | 2 |

Si varias filas tienen el mismo número de producto y el mismo SKU confirmado, reflejar la cantidad correspondiente a ese saldo compartido. Para números de producto distintos con el mismo SKU, distribuir el cupo entre los activos y comprobar que la suma asignada a los números distintos respete el máximo por SKU. Si el número de producto falta, comprobar la identidad antes de asumir saldo compartido. Los SKU identificados como excluidos del surtido reciben cero. Los casos pendientes necesitan una decisión antes de cargar la cantidad.

Comparar `H` de la plantilla con `Z` del control por fila y por número de publicación. En `Validacion_ML.xlsx`, `I` contiene el saldo combinado, `K` el cupo por SKU y `AA` el número de producto. Para filas con `Z` vacía, comparar `H` contra el archivo original y registrar cualquier cambio. El [historial](historial.md#diferencias-antes-de-la-importación) recoge seis casos de esta verificación.

## Revisar precios de las publicaciones vigentes

1. En el control del 24/11, tomar `PROMO` positiva y usar `PRECIO` cuando no hay promoción. Usar el corte anterior del 23/11 para medir el aumento de base y conservar el precio publicado como referencia.
2. Tomar la comisión de la publicación y del tipo que figura en la exportación. `S` calcula el precio mínimo que cubre solo esa comisión. `T` traslada al precio publicado el aumento de base cuando se puede comparar ambos cortes.
3. Confirmar en el simulador el cargo fijo en `U` y el envío y otros cargos por unidad en `V`. Introducir cero cuando el simulador confirme ese valor. `W` calcula el mayor de tres valores cuando están los datos necesarios. Compara el precio publicado, la referencia con el aumento de base y el precio que recupera la base más los cargos, redondeado hacia arriba a dos decimales. Volver a simular si el precio propuesto cambia el envío o el cargo fijo.
4. Comprobar el importe **Recibes** antes de decidir el nuevo precio. El Excel de actualización de stock del 24/11 conserva los 469 precios publicados. La revisión de precios quedó en el control.

## Validar la entrega y la importación

Reabrir la copia, cotejar las filas por publicación y variante, comprobar SKU y stock contra el control y preservar las celdas ajenas al cambio. Resolver las cantidades pendientes y las diferencias antes de importar. Después de la importación, guardar el resultado del portal y comprobar qué publicaciones, saldos y precios quedaron aplicados.
