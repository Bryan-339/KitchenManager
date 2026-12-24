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