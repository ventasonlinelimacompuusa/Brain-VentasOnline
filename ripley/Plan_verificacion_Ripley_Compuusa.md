# Plan estratégico para verificar el catálogo Ripley | Compuusa

**Fecha de corte del stock:** 3 de diciembre de 2026.  
**Decisión para esta etapa:** procede preparar la conciliación. La aprobación de altas, llenado de fichas o cambios de stock queda pendiente del cruce con Ripley y de la revisión del lote propuesto.

## 1. Stock revisado

El archivo `STOCK GENERAL 03-12-2026.xls`, hoja **STOCK ALMACENES**, contiene 2.106 SKU únicos en la columna **CODIGO**. El cruce usará las cantidades de las columnas **LIMA** y **MALL DEL SUR**. La columna **TOTAL** incorpora existencias fuera del alcance y queda excluida del cálculo.

| Indicador preliminar | SKU |
| --- | ---: |
| Stock positivo en Lima | 395 |
| Stock positivo en Mall del Sur | 982 |
| Stock positivo en ambas sedes | 267 |
| Stock positivo en al menos una sede | 1.110 |
| Stock combinado de 0 a 2 unidades | 1.750 |
| Stock combinado de 3 a 4 unidades | 107 |
| Stock combinado de 5 unidades o más | 249 |
| SKU que alcanzan el umbral preliminar de Rappi | 356 |

Los conteos se calcularon antes de aplicar la lista negra y antes de cruzar el catálogo. Los 356 SKU son candidatos **por stock**. Se identificaron 33 códigos guardados como números en el Excel. Se contrastarán con el ERP cuando el formato del identificador genere dudas, incluidos posibles ceros iniciales.

## 2. Reglas de selección

- Calcular y conservar las cantidades por sede y su suma por SKU. Confirmar en el ERP si el saldo ya descuenta reservas. Aplicar la escala de referencia de Rappi al saldo combinado disponible, con **0–2 → 0 publicables**, **3–4 → 1** y **5 o más → 2**. Si la configuración de Ripley usa cantidades por almacén, distribuir el cupo dentro del disponible de cada sede y sin duplicarlo.
- Aplicar la lista negra heredada. Excluir ventosas, varas de luz, transmisores FM, tóneres, soportes para celular, skins para laptop, sets de espátulas, sets de limpieza de uso interno (IDs 1170–1178), cigarreras, accesorios GoPro, software, juegos de Nintendo, artículos identificados como «dedates», baterías para celulares y laptops, fundas, bombillas, bolsas, kits de alarma, sirenas Hagroy y parlantes Conceptrip.
- Excluir los SKU de uso interno **KITLIMAIRL**, **KITMANLIEJE** y **KILIMAC100**. El corte registra **0 Lima + 1 Mall del Sur**, **0 + 0** y **1 + 1**, respectivamente. **SUTX01NRG** queda fuera por disponibilidad de **0 + 0** en este corte. Los nombres o categorías ambiguos, como las baterías externas observadas en Rappi, requieren revisión antes de decidir su elegibilidad. Si aparece un SKU excluido ya publicado, registrar el hallazgo para revisión.
- Usar el ERP y documentación del fabricante para verificar atributos cuando el lote esté aprobado para preparación. La evidencia debe corresponder a la variante exacta.

## 3. Cruce con Ripley

| Paso | Trabajo y comprobación |
| --- | --- |
| Obtener los listados | Usar **Catalog Manager** de Ripley en la sesión abierta o trabajar con una exportación facilitada por el usuario. Obtener productos y ofertas de Compuusa con todos sus estados. Si el panel los ofrece por separado, conservar los dos listados y sus fechas. Campos preferidos: SKU vendedor, ID de producto u oferta, EAN/GTIN, marca, modelo, variante y estado. |
| Verificar cobertura | Confirmar la tienda, que los filtros incluyan los estados disponibles y que la cantidad exportada coincida con el alcance del listado. Conservar el archivo original de cada consulta como evidencia. Cuando falte cobertura, dejar las filas afectadas pendientes. |
| Buscar coincidencias | Cruzar primero por SKU vendedor exacto tras quitar espacios externos y comparar sin distinción de mayúsculas. Para códigos distintos o ausentes, cotejar EAN/GTIN y validar marca, modelo, color, versión y presentación. Usar el título para localizar candidatos y revisar manualmente los casos de varios resultados o variantes confusas. |
| Determinar la acción por SKU | Registrar **oferta existente** con su estado, **ficha existente sin oferta confirmada de Compuusa**, **sin ficha ni oferta encontradas** si la búsqueda tiene cobertura, o **pendiente de verificación**. Registrar exclusiones y stock insuficiente como motivos de inelegibilidad. |
| Entregar la conciliación | Preparar un Excel con SKU, producto, stock Lima, stock Mall del Sur, stock combinado, cupo propuesto, coincidencia, ID Ripley, estado, evidencia, motivo y acción recomendada. Resumir cantidades por resultado y los casos que necesitan decisión. |

## 4. Decisión de implementación

**Procede preparar un lote piloto** cuando el cruce confirme la acción por SKU, el producto tenga cupo y pase la lista negra. Priorizar referencias con mayor disponibilidad, identificación inequívoca y datos listos. Si Ripley ya tiene la ficha correcta, evaluar asociar la oferta. Si el cruce completo confirma la ausencia, evaluar un alta nueva. Las ofertas existentes pausadas, rechazadas o incompletas requieren diagnóstico antes de decidir la acción.

**Dejar en revisión** los casos con duplicados, coincidencia ambigua, cobertura parcial, disponibilidad insuficiente o datos obligatorios pendientes. Antes de cargar, validar en Ripley los campos requeridos de la categoría, las condiciones de oferta, el precio, las imágenes y la modalidad de stock. Refrescar el saldo antes del lote piloto. Tras una publicación autorizada, comprobar el resultado por SKU y atender los rechazos antes de ampliar el lote.

**Estado de esta revisión.** Se verificó el archivo local y se identificó la pestaña de Ripley en Brave. El navegador denegó el permiso para leer el catálogo, por lo que sigue pendiente confirmar qué SKU existen o faltan. Con una exportación de productos y ofertas de Compuusa se puede completar el cruce en modo de consulta. El llenado, la carga y la publicación quedan sujetos a la aprobación del plan y del lote correspondiente.
