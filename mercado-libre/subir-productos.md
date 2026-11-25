# Preparar altas masivas de Mercado Libre

## Elegir los SKU

1. Tomar el inventario depurado y aplicar el [cupo por SKU](actualizar-publicaciones.md#calcular-cantidades-publicables) al saldo de `LIMA + MALL DEL SUR`. Conservar en el control Lima, Mall del Sur, total combinado y unidades para alta como columnas distintas.
2. Apartar SKU que figuren en publicaciones activas o inactivas para revisar la ficha existente. Cuando coincidan título o modelo con otro código, confirmar variante antes de crear una nueva publicación.
3. Aplicar el surtido acordado y apartar referencias sin foto utilizable. En el [lote del 25/11](historial.md#25-de-noviembre--galerías-y-lote-final-de-alta) se cerró un listado de 39 SKU. Descargar desde **Publicar masivamente** una plantilla oficial con las categorías que necesita el lote.

## Preparar imágenes y vínculos

1. Buscar el SKU exacto en Productos Web del ERP. Confirmar que la portada y las secundarias coincidan con modelo, color y presentación. Si una foto falla o corresponde a otra variante, registrar el motivo y dejar el SKU pendiente hasta conseguir una imagen utilizable.
2. Para convertir las fotos, usar `redimensionar_mercado_libre.py` con Pillow. El script genera JPG RGB de 1200 × 1200, con fondo blanco y el producto centrado sin deformarlo, y comprueba el tamaño de salida. Conserva los originales. Sus carpetas por defecto son `Escritorio/Antes` y `Escritorio/Despues/Mercado Libre`. Se pueden indicar carpetas con `--origen` y `--destino`.
3. En el Gestor de fotos, crear o recuperar un grupo por SKU. Verificar una portada y el resto como secundarias. Registrar las URL generadas para ese grupo y pegarlas en `Fotos`, separadas por coma con la portada primero. La hoja `Ayuda` de las planillas del lote indica un plazo de dos días desde la generación de las URL para pegarlas y cargar el Excel. Verificar que la galería siga vigente al preparar el envío.

## Completar la plantilla y validar el precio

1. Cargar una fila por SKU en su categoría oficial. En las plantillas usadas, los datos comienzan en la fila 9. Confirmar los encabezados y los campos obligatorios en cada pestaña. Mantener las hojas `Ayuda`, metadatos y desplegables.
2. Usar el SKU exacto, stock publicable, título de hasta 60 caracteres en el formato trabajado, marca, modelo, presentación, descripción y atributos confirmados por variante. Abreviar el título sin perder datos que distingan la referencia. Buscar EAN, UPC o GTIN cuando corresponda. Para declarar un producto sin código, usar el motivo que permita la plantilla. En el lote se registró `Otra razón` en las 39 fichas.
3. Usar el **precio web del ERP** como mínimo neto del alta. Simular el precio con la categoría, el tipo de publicación y la opción de envío de esa fila. Ajustar el precio hasta que **Recibes** cubra la base después de comisión y envío. Guardar el SKU, la base, el precio propuesto y el neto simulado para reproducir la decisión.
4. Reabrir las planillas y cotejar sus SKU con el listado final. Revisar que cada precio sea positivo, que el stock sea 1 o 2, que el código universal tenga una opción válida y que cada variante tenga fotos. Pasar los Excel por la validación de **Publicar masivamente**. Registrar filas aceptadas, observaciones y, si se publica, el ID asignado. Las tres planillas del 25/11 quedaron preparadas para esa validación.
