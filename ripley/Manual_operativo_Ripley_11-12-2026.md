# Manual operativo Ripley — Compuusa

Última actualización: 11/12/2026 (hora de Perú). Este documento permite reconstruir el proceso y entender el estado del proyecto. Los inventarios, precios, pantallas y permisos cambian: los números de los ejemplos son históricos y deben revisarse antes de actuar. Ver también [README](README.md), [checklist histórico](Checklist_Ripley_03-12-2026.md) y [cola de 356 SKU](Ripley_Cola_operativa_356_SKU.csv).

## 1. Accesos y rutas de trabajo

Las páginas requieren sesión y permisos de Compuusa. Las rutas se observaron durante el trabajo; las interfaces y filtros pueden cambiar. Nunca guardar contraseñas, cookies ni códigos en este repositorio.

| Sistema | URL observada | Uso |
|---|---|---|
| Ripley, ofertas | https://ripleyperu-prod.mirakl.net/mmp/shop/offer | Consultar y editar ofertas, existencias, precio y estado. |
| Ripley, añadir producto y oferta | https://ripleyperu-prod.mirakl.net/mmp/shop/sell/product/create | Crear un producto y su oferta, sujeto a revisión; no se confirmó que permita asociar un PMP público. |
| Ripley, Catalog Manager | https://ripleyperu-prod.mirakl.net/mcm/front/inventory/list | Consultar fichas propias, estados e incidencias. Quitar filtros de búsqueda antes de contar. |
| Ripley, generador de plantillas de producto | https://ripleyperu-prod.mirakl.net/mmp/shop/catalog/template/configure?modelType=PRODUCTS | Generar XLSX oficial para las categorías seleccionadas. |
| Ripley, Seller Vendor Center / RGallery | https://sellercenter.ripleylabs.com/rgallery/upload-images | Crear carpetas por SKU, cargar imágenes y descargar URLs. |
| ERP, Productos Web | https://erp.compuusa.com.pe/web/productos | Buscar SKU y consultar nombre, marca, Part#, precio, descripción y galería. |
| ERP, mantenimiento de productos | https://erp.compuusa.com.pe/producto/mantenimiento | Consultas adicionales del producto, según permisos. |
| Rappi Mi Tienda | https://mitienda.rappi.com.pe/ | Verificar precios y parámetros vigentes del canal de referencia. |

Para importaciones y resultados utilizar los menús de Catalog Manager y **Precios y existencias > Importaciones de archivos**; la ruta de resultados puede depender de la sesión. Guardar el ID de cada envío. En caso de sesión vencida, ingresar normalmente y continuar sin compartir credenciales.

## 2. Archivos y orden de trabajo

1. Obtener el último **STOCK GENERAL** de almacenes y anotar fecha y hora. Conservar original sin editar.
2. Exportar catálogo propio y ofertas Ripley con todos los estados y filtros retirados. Registrar tienda, fecha y cantidad de filas; contrastar conteos con la pantalla.
3. Conservar referencias de precio de ERP/Rappi, lista negra y evidencia de búsqueda de catálogo. Trabajar sobre una copia con una fila por SKU ERP, preservando los códigos como texto y sus ceros iniciales.
4. Usar la cola y el checklist del repositorio como historial, no como prueba de stock o precio actual. Los archivos operativos adicionales pueden estar en el espacio local autorizado, incluida la carpeta Plantillas_Ripley_11-12-2026.
5. Registrar por SKU: descripción, Lima, Mall del Sur, suma, cupo, fecha, SKU de oferta, PMP, EAN/MPN, variante, estado, precio base y fuente, imágenes, categoría, acción y resultado. Distinguir producto/ficha, oferta y publicación.

## 3. Stock y lista negra

- Usar únicamente existencias disponibles de **Lima + Mall del Sur**; no usar la columna TOTAL si incluye otras sedes. Confirmar si el corte descuenta reservas y registrar compromisos conocidos.
- Regla Rappi replicada en el trabajo: 0–2 unidades combinadas → cupo 0; 3–4 → cupo 1; 5 o más → cupo 2. Confirmar que siga vigente antes de aplicar. Ejemplo: Lima 18 + Mall 4 = 22 → cupo 2. No publicar más unidades que el cupo ni duplicarlo entre sedes.
- Excluir las familias explícitas: ventosas, varas de luz, transmisores FM, tóner, soportes para celular, skins de laptop, sets de espátulas, sets de limpieza de uso interno (IDs 1170–1178), cigarreras, accesorios GoPro, software/licencias, juegos Nintendo, dedales, baterías de celulares/laptops, fundas, bombillas, bolsas, kits de alarma, sirenas Hagroy y parlantes Conceptronic identificados para eliminación. Revisar además repuestos, regalos, polos, piezas e insumos de uso interno contra la lista vigente.
- Excluir KITLIMAIRL, KITMANLIEJE y KILIMAC100 por uso interno. SUTX01NRG se excluyó en una revisión por stock insuficiente; verificar nuevamente. No extender automáticamente la prohibición de baterías de celulares/laptops a powerbanks sin confirmar el alcance.
- Una oferta de producto excluido se puede dejar comercialmente inactiva reduciendo cantidad a 0 cuando esa baja haya sido autorizada. Registrar SKU, PMP, estado y cantidad antes/después; confirmar en pantalla “Inactivo / Existencias agotadas”. No confundir esta acción con borrar la ficha.
- Decisión histórica: diez laptops, monitores e impresoras que únicamente estaban fuera del surtido Rappi se conservaron en Ripley; esa exclusión no era automáticamente aplicable a Ripley.

## 4. Conciliación y prevención de duplicados

1. Buscar coincidencia exacta por SKU vendedor/ERP en ofertas y catálogo propio, retirando solo espacios externos y conservando el identificador original. Anotar PMP y estado.
2. Comparar EAN/UPC y MPN/Part#, luego marca, modelo, color, capacidad, longitud, generación y revisión. Un título parecido por sí solo no confirma identidad.
3. Buscar también la variante en el catálogo público de Ripley. Clasificar cada SKU: oferta propia existente; ficha correcta y asociación por confirmar; posible alta nueva; coincidencia dudosa; excluido; sin cupo; incidencia.
4. Si hay oferta propia, revisar su precio, cantidad y estado antes de crear otra. Si hay ficha pública de otro vendedor, comprobar que el Seller Center permita asociarla. No duplicar mientras la coincidencia y el método de asociación sigan sin resolver.
5. La exportación de fichas del 03/12 contenía 411 filas; no representa el catálogo completo para siempre. Repetir la búsqueda vigente antes de importar. La ausencia en una sola búsqueda no prueba que no exista con otro identificador.
6. K552WKRSPT y TEGAKUBLNO: el ERP distingue K552W-KR-SP y K552-KR-SP; comprobar EAN antes de decidir equivalencia. MOM240BLCH no debe vincularse automáticamente a PMP20000241228: se observó un MPN distinto.

## 5. Ficha y plantilla oficial

1. Consultar el SKU exacto en Productos Web. Tomar nombre, descripción comercial, marca, Part#, garantía y fotos. Confirmar que marca, color y variante coincidan con el producto físico; usar fabricante como apoyo y no inventar información. Si falta información, dejarla pendiente.
2. En el generador de plantillas seleccionar la categoría exacta y descargar el XLSX oficial vigente. El 11/12 se generó una plantilla de 14 categorías, entre ellas mouse, mouse gamer, pads, parlantes, memorias, tarjetas, teclados, kits, hubs USB, webcam, micrófonos y audífonos gamer.
3. Revisar hojas de instrucciones, columnas obligatorias, listas permitidas, códigos de categoría, nombres de campos y ejemplos. Conservar las validaciones de Excel; una copia de prueba perdió sus 63 validaciones y no debe utilizarse. Trabajar con Excel nativo o comprobar explícitamente que la herramienta mantenga las validaciones y estructura.
4. Incorporar SKU, nombre, descripción ERP, marca aceptada, modelo, atributos, garantía, imágenes y demás campos obligatorios. Las dimensiones de **empaque** y el peso son del producto embalado, no del artículo sin caja. Si faltan, medir o confirmar; las fuentes referenciales deben identificarse.
5. Mantener EAN/MPN vacío solo si el campo lo permite y la evidencia no es fiable; no fabricar identificadores. Registrar fuente, discrepancias y decisión. Para MRGM16DD4 el usuario indicó omitir el MPN y usar datos ERP; es una decisión de ese caso, no una regla general.
6. Validar URL de cada imagen, caracteres acentuados, celdas obligatorias y número de filas. El archivo de producto no necesariamente contiene precio ni stock: preparar oferta por separado cuando corresponda.
7. Subir el XLSX oficial mediante la importación de productos de Ripley. Guardar fecha, nombre, categoría, número de filas e ID. Consultar historial e informe de errores; corregir únicamente los rechazos y reenviar. “En curso” no significa completado. Verificar finalmente la ficha en Catalog Manager, su PMP y estado.

### Rutas de categoría observadas

En **Añadir una oferta**, una ruta verificada fue: Tecnología > Computación y softwares > Accesorios computación > Mouse y teclados > Mouses. Al seleccionar Mouses, se abrió un formulario de creación de producto y oferta con nombre, descripciones, marca, imágenes, EAN, empaque, tipo y oferta. No apareció búsqueda para asociar un PMP público. Esa observación no demuestra que la asociación sea imposible por otra ruta. MXTC218NE figura como MOUSE GAMER en ERP; confirmar la categoría Ripley adecuada antes de crear ficha.

## 6. Imágenes y RGallery

1. En ERP buscar el SKU exacto y abrir su galería. Contar todas las imágenes y comprobar que corresponden a la variante; conservar las imágenes originales y su orden.
2. Abrir https://sellercenter.ripleylabs.com/rgallery/upload-images y entrar con la cuenta autorizada. Crear o abrir una carpeta cuyo nombre sea el SKU exacto.
3. Cargar todas las imágenes de origen ERP en esa carpeta. Esperar el mensaje de éxito, volver a abrir la carpeta y comprobar que el número y las imágenes coinciden con el ERP. No dar por terminada una carga solo por haber seleccionado archivos.
4. Descargar el archivo de URLs ofrecido por RGallery. Revisar correspondencia entre cada imagen y su URL; colocar la principal y las adicionales en los campos de la plantilla, conforme a las instrucciones de la categoría. Comprobar que abran correctamente.
5. Ejemplo histórico MXTC218NE: siete imágenes en ERP; siete cargadas y confirmadas en carpeta MXTC218NE; archivo de URLs Ripley_URL_MXTC218NE.xlsx. Existe candidata pública PMP20001315735: asociación pendiente, sin crear duplicado.

## 7. Oferta, precio y disponibilidad

1. Abrir **Precios y existencias > Ofertas** y buscar por ID de producto o SKU de oferta según el selector. Verificar que no exista ya una oferta de la tienda. Para una ficha propia publicada, abrir la acción de añadir oferta disponible desde la ficha o el flujo correspondiente de Seller Center.
2. Usar SKU de oferta igual al SKU ERP; condición Nuevo; cantidad igual al cupo calculado con el último stock válido; alerta de cantidad 1; seleccionar la clase logística mínima que corresponda al producto y despacho. Dejar vacías las condiciones adicionales cuando no apliquen.
3. Confirmar precio ERP, promoción y parámetro Rappi vigentes, así como costos/comisiones aplicables. En pilotos se observó un recargo de S/10 en ciertos productos: no asumir que sea universal. Registrar fórmula y fuente del precio por SKU. El precio promocional debe ser el final calculado para el canal; el regular debe estar sustentado y cumplir las reglas de Ripley. Si no hay base suficiente, no inventar precio.
4. Cuando proceda, configurar fecha inicial y final de disponibilidad y de descuento, zona horaria PET. Las fechas 05/12/2026–05/12/2030 y 11/12/2026–11/12/2030 fueron ejemplos de las ejecuciones, no fechas para copiar sin comprobar.
5. Guardar y confirmar SKU, PMP, ID oferta, condición, precio regular y promocional, vigencia, cantidad, clase y estado. Comprobar la visibilidad comercial cuando corresponda. Registrar discrepancias y resultado antes/después.

## 8. Ejecuciones y errores documentados

| Caso | Resultado histórico y siguiente control |
|---|---|
| CSV cables, expediente 1336288 | Dos filas rechazadas, error 1001 por categoría desconocida con acentos alterados. Incluso con UTF-8 BOM persistió. Usar la plantilla XLSX nativa de categoría y validar la codificación, no repetir ciegamente el mismo CSV. |
| Cables CBLIMUS35 y CUGDP118, importación 1336334 | XLSX oficial con descripciones ERP y cinco fotos por SKU; ambas fichas confirmadas y ofertas creadas: PMP20001976984-1 a S/25 y PMP20001976985-1 a S/59, 2 unidades por SKU. Son datos históricos. |
| Memoria MRGM16DD4, importación 1339865 | Rechazo 2006: GMOG no figuraba entre marcas permitidas. Se corrigió a GENÉRICO por indicación del usuario y se reenvió como 1339893. |
| Memoria MRGM16DD4, importación 1339893 | Completada y ficha publicada PMP20001988082-1. Oferta 10736110 activa al 11/12: 2 unidades, promoción S/599, regular S/799, clase Muy pequeño. ERP web S/549, sin promoción, observado entonces. Garantía usada: 3 meses confirmados por usuario; inventario indicaba 12. Mantener discrepancia documentada y revisar. |
| MXTC218NE | Ficha pública candidata PMP20001315735, misma denominación XTM-218 negro. Asociación no confirmada. Las medidas halladas eran del producto, no necesariamente empaque; ancho con discrepancia entre fuentes. |
| ANTBTDF1PC | El 11/12 se observó oferta activa PMP00003386346-1 con 3 unidades para antivirus. Software/licencias está en lista negra: cotejar regla e inventario y gestionar baja autorizada; no consta como ejecutada. |

## 9. Pendientes al 11/12/2026 y reanudación

- La matriz histórica agrupó 107 candidatos: 78 altas, 5 variantes y 24 posibles asociaciones; estos son estados de preparación, no publicaciones confirmadas. El cruce con stock del 10/12 dio 69 con cupo 2, 26 con cupo 1 y 12 con cupo 0. Rehacer con el corte actual.
- Confirmar categoría por SKU, completar descripciones e imágenes ERP, atributos y empaque; validar duplicados y asociaciones. Había 84 SKU sin descripción en las capturas examinadas y 23 sin propuesta específica de categoría en una versión anterior de la matriz; revisar la versión más reciente antes de contar.
- Investigar el procedimiento habilitado para asociar fichas públicas de otros vendedores. No se verificó desde el formulario de creación. Buscar con Seller Center o soporte oficial y documentar el resultado antes de usar un PMP.
- Resolver MTS1249BL / TE-1250AI, contrastar descripción vigente de MNF64NRJO, EAN del teclado y las incidencias de fichas observadas. Completar también los casos de surtido abierto.
- Revalidar precio, stock, fotos, dimensiones y garantía antes de cada lote. Tras publicar, registrar importación y conciliación de resultados, corregir rechazos y actualizar checklist.

## 10. Cierre y registro de cada lote

Para cada lote guardar fecha/hora PET, responsable, nombre y fecha del stock, versión de plantilla, SKU, categoría, fuente y fecha de precio, evidencia ERP/galería, PMP, ID de oferta, cantidad, precios, clase, archivo enviado, ID de importación, filas aceptadas/rechazadas, errores, corrección y verificación final. Marcar claramente “preparado”, “enviado”, “en curso”, “rechazado”, “publicado” y “oferta activa”; no convertir un borrador en resultado confirmado. Actualizar el checklist histórico con fecha y enlazar esta guía.
