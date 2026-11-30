# Web Compuusa — Productos existentes

Guía para preparar y actualizar fichas de productos que ya figuran en el catálogo de Compuusa. La entrada puede ser un part number (P/N o MPN), un modelo, un nombre registrado o un SKU interno. La entrega incluye una descripción comercial y, según los campos que se indiquen, la categoría y la ficha de especificaciones.

## Identificar y validar el producto

1. Consulta el ERP o la ficha actual de Web Compuusa cuando estén disponibles para identificar el artículo registrado. Si recibes un SKU interno, úsalo para encontrar el P/N, modelo o etiqueta correspondiente.
2. Busca el P/N o modelo exacto y verifica la variante antes de redactar. Revisa sufijos, región, revisión, capacidad, color, conectividad y contenido del empaque cuando distingan el artículo.
3. Verifica las especificaciones con la página, ficha técnica o manual oficial de la variante. Usa distribuidores autorizados o especializados como respaldo y marketplaces como referencia secundaria. Para computadoras armadas, toma la configuración registrada y verifica los componentes por su propio modelo cuando corresponda.
4. Si un dato del catálogo discrepa de la documentación oficial, comprueba que ambos correspondan a la misma variante. Registra la corrección y su fuente fuera de la descripción. Si la discrepancia sigue abierta, omite el dato del texto comercial y marca el campo técnico como pendiente cuando corresponda.
5. Si un nombre coincide con varias variantes, avanza con los datos comprobados. Indica qué código o dato de la etiqueta resolvería la diferencia cuando afecte a la entrega.

## Título

Si el usuario entrega un título definitivo y pide una descripción, copia el título tal como lo escribió. Si envía solo un código o un nombre de referencia, o pide corregir o estandarizar el nombre, genera un título claro en mayúsculas con tipo de producto, marca, modelo y atributos confirmados que identifiquen la variante.

| Producto | Nomenclatura |
|---|---|
| Laptop | Empieza con `LAPTOP` y separa los bloques de características con diagonales sin espacios. Ejemplo de estructura `LAPTOP MARCA MODELO/PROCESADOR/RAM/ALMACENAMIENTO/GPU`. Incluye los bloques que correspondan. |
| Computadora armada | Separa los bloques de configuración con diagonales sin espacios. Usa la configuración registrada para ese equipo. |
| Otros productos | Separa los bloques con espacios y conserva las diagonales propias de códigos oficiales o unidades como `MT/S`. |
| Memoria RAM | Usa `MEMORIA RAM SODIMM MARCA CAPACIDAD DDR VELOCIDAD` para laptop o `MEMORIA RAM PC MARCA CAPACIDAD DDR VELOCIDAD` para escritorio. Incluye el modelo en la ficha si se solicita. |

## Descripción comercial

Usa dos párrafos breves en español, listos para copiar. El primero presenta el producto y su utilidad. El segundo explica por qué elegirlo, con beneficios de rendimiento o uso cotidiano que se desprendan de características verificadas. Coloca las especificaciones detalladas en la ficha técnica cuando se soliciten.

Usa el nombre definitivo como título H2 y los dos subtítulos como H3, todos en negrita. Deja una línea en blanco entre cada encabezado y párrafo y entre los bloques. Escribe cada párrafo en una sola línea, sin saltos internos ni interlineado especial. Cuando el usuario envíe un nombre y características, entrega siempre la descripción comercial junto con los campos solicitados.

```markdown
## **[NOMBRE DEFINITIVO]**

### **[Titular comercial breve]**

[Párrafo que presenta el producto y su utilidad.]

### **¿Por qué elegir [producto o modelo]?**

[Párrafo centrado en ventajas verificables y el uso cotidiano.]
```

## Categoría y ficha técnica

- Devuelve la categoría o subcategoría con el nombre exacto de Web Compuusa cuando esté confirmada. Usa la estructura del catálogo o las opciones que entregue el usuario. Si falta validar la categoría interna, indícala como pendiente de confirmación.
- Entrega los campos solicitados en una tabla de dos columnas. Copia sus etiquetas y conserva su orden. Cuando el sistema tenga opciones cerradas, devuelve su valor literal. Para texto libre, escribe valores breves, con las unidades y calificadores necesarios.
- Usa `NO APLICA` cuando el atributo no corresponda, `NO ESPECIFICADO` cuando corresponda y falte en las fuentes consultadas, o `PENDIENTE DE CONFIRMACIÓN` cuando haya conflicto o falte identificar la variante. Si el sistema usa opciones cerradas y ninguna es válida, señala el campo en una nota.
- Mantén las fuentes y las notas de validación al final, fuera del texto comercial. Si el usuario pide solo la descripción, entrega ese bloque sin añadir una ficha técnica. Si comparte campos u opciones, completa exactamente los que indica.

| Campo | Valor |
|---|---|
| [Primer campo solicitado] | [Valor verificado u opción exacta] |
| [Siguiente campo solicitado] | [Valor verificado u opción exacta] |

Para empezar, basta con el P/N o el nombre registrado. Si quieres completar una ficha específica, envía los campos y las opciones tal como aparecen en Web Compuusa.


En la ficha técnica, escribe en mayúsculas los nombres y valores de las características. Si el sistema ofrece opciones cerradas, conserva el valor literal disponible.
