# Completar fichas, descripciones e imágenes

Usar una copia de `ProductosPersonalizados-es.xlsx`. En la versión de noviembre, se trabajó en la segunda hoja desde la fila 6, columnas `B:K`. Verificar las cabeceras y los desplegables si se recibe otra versión y preservar las hojas de instrucciones y catálogos de referencia.

| Columna | Campo | Qué registrar |
|---|---|---|
| `B` | Categoría | Texto exacto de la lista de Rappi para el tipo de artículo. Si hay duda, revisar antes de incluirlo. |
| `C` | Nombre | Copiar `PRODUCTO` tal como figura en el inventario. |
| `D` | SKU | Copiar `CODIGO` como texto y conservar letras, separadores y ceros iniciales. |
| `E` | Marca | Marca de la variante comprobada en el ERP o en el inventario. Usar `Generico` cuando no se pueda identificar y verificar que el portal acepte ese valor, que no figuraba en el desplegable revisado. |
| `F` | EAN | Dejar en blanco. |
| `G` | Descripción | Texto de la descripción web del ERP para el SKU exacto. Redactar solo tras verificar que la ficha está vacía o que la búsqueda exacta no devuelve ficha. |
| `H` | Es pesable | `NO`. |
| `I` | Preempaquetado | `NO`. |
| `J` | Cantidad | Unidades de la presentación comercial. Por ejemplo, 1 para un cable individual y 2 para un conjunto vendido como dos piezas. |
| `K` | Unidad de medida | `Und (unidades)`. |

Ejemplos de categorías verificadas en la plantilla utilizada

| Familia | Valor del desplegable |
|---|---|
| Adaptador | `Tecnología > Accesorios de Tecnología > Adaptadores y Convertidores` |
| Cable | `Tecnología > Cargadores, Cables y Pilas > Cables` |
| Disco o SSD | `Tecnología > Dispositivos De Almacenamiento > Disco duro y Unidades Solidas` |
| Memoria USB | `Tecnología > Dispositivos De Almacenamiento > USB` |
| Tarjeta de memoria | `Tecnología > Dispositivos De Almacenamiento > Tarjetas de Memoria` |
| Teclado o mouse | `Tecnología > Accesorios de Tecnología > Teclados y Mouse` |
| Amazon Echo Dot | `Tecnología > Audio y sonido > Parlantes o bocinas` |
| Amazon Echo Show y presentador Ugreen | `Tecnología > Accesorios de Tecnología > Otros Accesorios de Tecnología` |

## Descripción y marca

1. Entrar al módulo Productos del ERP de Compuusa con acceso autorizado. Buscar por `CODIGO` exacto, abrir la ficha con la flecha y bajar hasta la descripción web. Revisar modelo, número de parte, color, capacidad, conectores o cualquier dato que distinga la variante.
2. Si el contenido coincide con la variante, copiar íntegramente la descripción visible. Conservar la redacción, el orden, los signos, las tildes y los párrafos. Registrar `ERP web` y la referencia de la ficha. Cuando el título y el texto del ERP señalen variantes diferentes, mandar la ficha a revisión. La exportación del ERP se usó también como apoyo para marcas y números de parte. La marca de un accesorio puede ser distinta de la marca del equipo compatible.
3. Redactar únicamente después de comprobar uno de dos resultados en el ERP. Si aparece el SKU y la descripción web está vacía, registrar `Redactada tras verificar ficha sin texto`. Si la búsqueda exacta no devuelve la ficha, registrar `Redactada tras búsqueda ERP sin ficha`. Ante un error de conexión, acceso o consulta inconclusa, dejar pendiente la verificación. Para redactar, incluir el nombre en la primera línea, un beneficio principal, un párrafo breve con uso y características comprobadas y una sección `¿Por qué elegirlo?` con beneficios concretos. Usar datos confirmados del inventario o de la variante.
4. Consultar la imagen de la variante y registrar su enlace en el Excel de control. Si falta, marcar la ficha como pendiente de foto antes de publicar. Precios y unidades disponibles se gestionan por tienda en MiTienda. La cantidad de la plantilla sigue siendo el contenido del producto.
5. Al finalizar la consulta del ERP, cerrar las pestañas abiertas durante el trabajo y verificar el cierre.

Para la ampliación, verificar que las reglas de validación y los desplegables cubran hasta la última fila. En el corte de noviembre se conservaron las demás hojas del archivo de origen y se comprobó que cada ficha incluyera una categoría válida y un SKU único. En la corrección se cotejó el conjunto de SKU retirados con la primera plantilla y se comprobó que los productos excluidos quedaran fuera del Excel de alta. En la auditoría posterior, se comparó el texto guardado con la descripción visible capturada por SKU, normalizando solo saltos de línea y espacios de formato. Volver a cotejar los SKU de la plantilla final con los marcados `En plantilla` en el control, especialmente si se edita el Excel después de la auditoría.
