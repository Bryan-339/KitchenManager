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