# KitchenManager Home — Diseño de base de datos

## 1. Objetivo

Diseñar una base de datos para gestionar los alimentos de casa, su almacenamiento, compras, preparaciones, consumos, caducidades y planificación de comidas.

## 2. Principios del sistema

- MySQL será la fuente principal de información.
- Los productos alimentarios se gestionarán independientemente de sus existencias.
- Un producto puede estar almacenado en diferentes ubicaciones.
- Las existencias de alimentos crudos y las preparaciones cocinadas se controlarán por separado.
- Cada lote tendrá su propio seguimiento.
- Cada preparación tendrá un identificador y fechas propias.
- Los consumos quedarán registrados en un historial.
- La información de la comida del usuario y de Luna tendrá historiales independientes.
- La IA propondrá operaciones, pero la lógica del sistema validará los cambios antes de ejecutarlos.

## 3. Entidades principales previstas

Pendientes de diseñar y validar:

- Productos
- Categorías
- Ubicaciones
- Lotes
- Existencias
- Movimientos de inventario
- Proveedores
- Compras
- Recetas
- Detalles de recetas
- Preparaciones
- Detalles de preparación
- Raciones
- Destinatarios
- Consumos
- Planificación de comidas
- Historial de comidas
- Alertas

## 4. Gestión del inventario

### 4.1. Productos

La entidad `productos` almacenará la información general de cada alimento.

**Campos previstos:**

- `id_producto`: identificador único del producto.
- `nombre`: nombre del producto.
- `id_categoria`: categoría asociada al producto.
- `unidad_base`: unidad utilizada para controlar las existencias.
- `marca`: marca comercial del producto (opcional).
- `codigo_barras`: código de barras del producto (opcional).
- `activo`: indica si el producto sigue disponible en el sistema.

#### Regla de clasificación de productos

- Todo producto debe estar asociado a una categoría.
- Existirá una categoría predeterminada llamada `Sin clasificar`.
- Al registrar un producto sin categoría seleccionada, se asignará automáticamente esta categoría.
- El sistema mostrará una advertencia cuando existan productos pendientes de clasificación.
- Los productos podrán cambiar de categoría posteriormente sin perder su historial.

#### Reglas de unidades de medida

- Cada producto tendrá una unidad base de almacenamiento.
- Las cantidades del inventario se convertirán automáticamente a esa unidad.
- Se podrán registrar diferentes presentaciones de compra, como paquetes, cajas o botellas.
- El sistema utilizará la equivalencia de cada presentación para calcular la cantidad que entra en el inventario.
- Se distinguirá entre la cantidad solicitada y la cantidad realmente recibida cuando corresponda.

**Ejemplos:**

- Pollo: gramos.
- Leche: mililitros.
- Huevos: unidades.

#### Reglas de costes

- El precio de compra se registrará en cada compra, no como un precio fijo del producto.
- Se conservará el precio de cada lote.
- El sistema podrá calcular el coste de los ingredientes utilizados en recetas y preparaciones.
- Se podrá calcular un coste aproximado por ración.
- El cálculo de costes será sencillo inicialmente.

### 4.2. Lotes

Los lotes permitirán controlar las partidas concretas de productos que entran en el inventario, manteniendo su procedencia, cantidades, fechas y condiciones de conservación.

#### Reglas de agrupación de lotes

- Un lote representará una partida de compra de un producto.
- Se podrán agrupar varios envases cuando coincidan el producto, la compra de origen, la fecha de caducidad y las condiciones de conservación.
- Si existe un código de lote del fabricante, también deberá coincidir para agruparlos.
- El código de lote del fabricante será opcional.
- Si no se puede demostrar que dos partidas pertenecen al mismo lote, no se agruparán automáticamente.
- Los lotes con fechas de caducidad diferentes permanecerán separados.

#### Reglas de envases y recipientes

- Los envases se controlarán individualmente, aunque pertenezcan a un mismo lote.
- Cada envase podrá encontrarse cerrado, abierto, agotado o descartado.
- Al consumir parte de un envase, se actualizará su cantidad restante sin crear un envase nuevo.
- Un lote podrá distribuirse entre diferentes recipientes o ubicaciones.
- Cada recipiente de inventario crudo contendrá un único producto.
- Un recipiente podrá contener aportaciones de varios lotes del mismo producto.
- Se conservará la procedencia y la cantidad correspondiente a cada aportación, incluso cuando se mezclen contenidos.
- No se permitirá mezclar productos con condiciones de conservación incompatibles.

#### Reglas de apertura y conservación

- Cuando un envase se abra, se registrarán la fecha y la hora de apertura.
- Cuando el fabricante establezca un plazo de consumo después de la apertura, se utilizará ese plazo para calcular la fecha límite correspondiente.
- El plazo de consumo posterior a la apertura seguirá contando desde la apertura original aunque el contenido se traslade a otro recipiente.
- Cambiar el recipiente no reiniciará el plazo de conservación.

#### Reglas de fechas y prioridad de consumo

- Se distinguirán las fechas de caducidad, consumo preferente y las fechas estimadas de revisión o consumo.
- Las fechas estimadas no se presentarán como fechas reales ni como garantías de seguridad.
- Los productos sin fecha conocida podrán registrarse sin inventar una fecha de caducidad.
- Se utilizará la antigüedad del producto para identificar alimentos que llevan demasiado tiempo almacenados.
- El sistema podrá generar avisos para revisar físicamente alimentos cuya antigüedad requiera atención.
- Las fechas de caducidad más próximas tendrán prioridad de consumo, seguidas de las fechas de consumo preferente.
- Para organizar el consumo de productos sin fecha conocida se utilizará la antigüedad y el criterio FIFO.
- Cuando varios contenidos tengan la misma fecha de prioridad, se utilizará FIFO como criterio secundario.
- La fecha estimada servirá como orientación y no sustituirá la revisión del estado real del alimento.

#### Reglas de consumo y trazabilidad

- Cuando un recipiente contenga aportaciones de varios lotes, se priorizará el consumo de la aportación con la fecha de caducidad más próxima (FEFO).
- Si las fechas de prioridad coinciden, se consumirá primero la aportación que haya entrado antes en el inventario (FIFO).
- Se conservará la trazabilidad de cada aportación para conocer su procedencia y cantidad.
- Al consumir una cantidad, se descontará de la aportación correspondiente.
- Los movimientos de consumo y traslado deberán mantener la trazabilidad de las cantidades afectadas.

#### Reglas de agotamiento

- Cuando un envase se quede sin contenido, pasará al estado agotado.
- Cuando un lote ya no tenga existencias disponibles, se conservará como agotado.
- Los lotes y envases agotados permanecerán consultables en el historial para conservar la trazabilidad de compras y movimientos.
- La fecha de compra y la fecha de entrada al inventario se registrarán por separado cuando corresponda.
- Para aplicar FIFO se utilizará la fecha de entrada al inventario.