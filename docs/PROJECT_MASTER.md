# KITCHEN MANAGER — PROJECT MASTER

**Proyecto:** KitchenManager  
**Versión del documento:** 1.0  
**Estado:** En desarrollo  
**Objetivo:** Crear un sistema de gestión de inventario para cocinas profesionales.

---

# 1. Visión del proyecto

KitchenManager será un sistema de gestión de inventario diseñado para cocinas de restaurantes, hoteles y otros negocios de restauración.

El objetivo es facilitar el control de ingredientes, proveedores, existencias y movimientos de stock, reduciendo errores y mejorando la organización.

El proyecto también servirá como entorno de aprendizaje práctico para desarrollar competencias del ciclo de Desarrollo de Aplicaciones Multiplataforma (DAM).

No se trata únicamente de conseguir que funcione: queremos aprender a diseñar, desarrollar, probar, documentar y mantener software.

# 2. Objetivos de aprendizaje

Durante el desarrollo se trabajarán estas áreas:

## 2.1. Bases de datos

- Diseño de bases de datos relacionales.
- Modelado entidad-relación.
- Claves primarias y foráneas.
- Relaciones y cardinalidades.
- Normalización.
- SQL: DDL, DML y consultas.
- JOIN, subconsultas y funciones de agregación.
- Transacciones.
- Vistas y procedimientos.
- Triggers.
- Copias de seguridad y restauración.
- Integridad y consistencia de los datos.

## 2.2. Sistemas informáticos

- Administración básica de Debian Linux.
- Gestión de usuarios y grupos.
- Permisos y propietarios.
- Estructura de directorios.
- Gestión de procesos y servicios.
- Administración de MySQL.
- Conexiones de red y SSH.
- Automatización mediante scripts.
- Copias de seguridad.
- Diagnóstico de problemas.

## 2.3. Entornos de desarrollo

- Visual Studio Code.
- Git y GitHub.
- Control de versiones.
- Ramas y fusiones.
- Resolución de conflictos.
- Organización del código.
- Depuración.
- Documentación técnica.
- Pruebas y control de cambios.

## 2.4. Desarrollo de software

En fases posteriores se incorporarán:

- Programación orientada a objetos.
- Java o Python.
- Arquitectura de aplicaciones.
- Validación de datos.
- Interfaces de usuario.
- APIs y comunicación entre componentes.
- Pruebas automatizadas.

# 3. Alcance funcional

La primera versión funcional tendrá las siguientes características.

## 3.1. Gestión de ingredientes

- Registrar ingredientes.
- Consultar ingredientes.
- Modificar información.
- Eliminar o desactivar ingredientes.
- Asignar categorías.
- Definir unidades de medida.
- Consultar existencias.
- Establecer stock mínimo.

## 3.2. Gestión de categorías

- Crear categorías.
- Modificar categorías.
- Consultar categorías.
- Relacionar ingredientes con categorías.

## 3.3. Gestión de proveedores

- Registrar proveedores.
- Consultar información.
- Modificar datos.
- Relacionar proveedores con ingredientes.

## 3.4. Gestión de inventario

- Registrar entradas de mercancía.
- Registrar salidas de mercancía.
- Consultar existencias actuales.
- Consultar historial de movimientos.
- Detectar ingredientes con stock bajo.
- Evitar operaciones que generen existencias inválidas.

## 3.5. Informes

- Listado de ingredientes.
- Existencias actuales.
- Ingredientes por debajo del stock mínimo.
- Historial de movimientos.
- Valoración económica del inventario, cuando se incorpore el control de costes.

# 4. Tecnologías y herramientas

Entorno de trabajo inicial:

| Tecnología | Utilización |
|---|---|
| Debian Linux | Sistema de desarrollo y laboratorio |
| VirtualBox | Máquina virtual |
| MySQL 8 | Sistema gestor de bases de datos |
| Visual Studio Code | Editor y entorno de desarrollo |
| Git | Control de versiones |
| GitHub | Repositorio remoto |
| SSH | Conexión segura |

Las tecnologías de programación y la arquitectura de la aplicación se decidirán cuando lleguemos a las fases correspondientes.

# 5. Arquitectura y estructura del proyecto

La estructura objetivo será:

```text
KitchenManager/
│
├── database/
│   ├── schema/
│   ├── queries/
│   ├── test_data/
│   └── backups/
│
├── linux/
│   ├── scripts/
│   └── documentation/
│
├── src/
│
├── tests/
│   ├── database_tests.md
│   └── test_cases.md
│
├── docs/
│   ├── PROJECT_MASTER.md
│   ├── database_design.md
│   ├── installation.md
│   ├── user_manual.md
│   └── changelog.md
│
├── README.md
└── .gitignore
```

Esta es la estructura objetivo, no una lista de carpetas que debamos crear todas ahora. Se ampliará según las necesidades reales del proyecto.

# 6. Plan de desarrollo por fases

## Fase 1 — Entorno y control de versiones

Objetivo: disponer de un entorno organizado y reproducible.

Tareas:

- [x] Configurar Debian en VirtualBox.
- [x] Configurar conexión SSH desde Windows.
- [x] Conectar VS Code con Debian.
- [x] Crear el directorio KitchenManager.
- [x] Crear README.md.
- [x] Configurar Git.
- [x] Realizar el primer commit.
- [x] Practicar ramas y fusiones.
- [x] Resolver un conflicto de merge.
- [x] Crear repositorio en GitHub.
- [x] Configurar autenticación SSH con GitHub.
- [x] Subir el proyecto a GitHub.
- [ ] Crear y completar PROJECT_MASTER.md.
- [ ] Configurar .gitignore.
- [ ] Revisar estructura y estado inicial del repositorio.

Criterio de finalización: proyecto versionado, publicado y con documentación inicial.

## Fase 2 — Revisión y documentación de la base de datos

Objetivo: comprender y documentar la estructura de datos.

Tareas:

- Revisar las tablas existentes.
- Identificar relaciones entre entidades.
- Revisar claves primarias y foráneas.
- Comprobar restricciones.
- Revisar tipos de datos.
- Detectar posibles errores de diseño.
- Elaborar el modelo entidad-relación.
- Documentar el esquema de la base de datos.
- Crear consultas de comprobación.

Criterio de finalización: comprender el diseño de la base de datos y poder justificar sus decisiones.

## Fase 3 — Gestión de ingredientes y proveedores

Objetivo: consolidar las operaciones básicas del sistema.

Tareas:

- Consultar ingredientes.
- Insertar ingredientes.
- Modificar ingredientes.
- Eliminar o desactivar ingredientes.
- Gestionar categorías.
- Gestionar proveedores.
- Relacionar ingredientes y proveedores.
- Validar datos y restricciones.
- Probar operaciones SQL.

Criterio de finalización: operaciones básicas funcionales y correctamente probadas.

## Fase 4 — Control de inventario

Objetivo: implementar el núcleo del sistema.

Tareas:

- Registrar entradas de stock.
- Registrar salidas de stock.
- Actualizar existencias.
- Controlar stock mínimo.
- Consultar movimientos.
- Evitar existencias negativas.
- Implementar transacciones cuando corresponda.
- Probar situaciones normales y errores.

Criterio de finalización: movimientos de inventario consistentes y trazables.

## Fase 5 — Administración Linux

Objetivo: administrar el entorno de ejecución.

Tareas:

- Organizar directorios.
- Gestionar usuarios y permisos.
- Revisar servicios.
- Administrar MySQL desde Debian.
- Crear scripts de mantenimiento.
- Automatizar copias de seguridad.
- Probar restauraciones.
- Documentar procedimientos.

Criterio de finalización: poder mantener y recuperar el entorno sin depender de instrucciones externas.

## Fase 6 — Desarrollo de la aplicación

Objetivo: transformar la base de datos en una aplicación utilizable.

Tareas:

- Elegir lenguaje y arquitectura.
- Diseñar las clases y componentes.
- Conectar la aplicación con MySQL.
- Implementar operaciones CRUD.
- Incorporar validaciones.
- Gestionar errores.
- Separar responsabilidades.
- Implementar una interfaz de usuario.
- Documentar la instalación y ejecución.

Criterio de finalización: disponer de una aplicación funcional que utilice la base de datos.

## Fase 7 — Pruebas y calidad

Objetivo: comprobar que el sistema es fiable.

Tareas:

- Diseñar casos de prueba.
- Probar entradas válidas e inválidas.
- Comprobar restricciones.
- Probar movimientos de inventario.
- Comprobar situaciones límite.
- Detectar y corregir errores.
- Incorporar pruebas automatizadas cuando corresponda.

Criterio de finalización: funcionalidades verificadas y errores importantes corregidos.

## Fase 8 — Profesionalización y portfolio

Objetivo: convertir el proyecto en una demostración de competencias profesionales.

Tareas:

- Mejorar la arquitectura.
- Revisar la calidad del código.
- Completar la documentación.
- Preparar instrucciones de instalación.
- Añadir capturas y demostraciones.
- Mantener un historial Git ordenado.
- Describir decisiones técnicas.
- Preparar una demostración del proyecto.
- Publicar una versión estable.

Criterio de finalización: proyecto comprensible, reproducible y presentable a una empresa.

# 7. Normas de trabajo

Estas reglas se aplicarán durante todo el desarrollo.

1. No copiar código sin comprender qué hace.
2. Intentar resolver los problemas antes de solicitar una solución.
3. No ejecutar comandos Linux sin entender su finalidad.
4. Probar los cambios antes de considerarlos terminados.
5. Utilizar Git desde el principio.
6. Realizar commits pequeños y descriptivos.
7. Documentar las decisiones técnicas importantes.
8. No introducir funcionalidades innecesarias.
9. Corregir los errores antes de acumular nuevas funcionalidades.
10. Priorizar la comprensión sobre la velocidad.

# 8. Método de aprendizaje

El proyecto se desarrollará mediante ciclos de trabajo:

1. **Objetivo:** comprender qué necesitamos conseguir.
2. **Investigación:** estudiar los conceptos necesarios.
3. **Planificación:** definir los pasos y requisitos.
4. **Implementación:** realizar el trabajo.
5. **Pruebas:** comprobar que funciona.
6. **Explicación:** justificar lo realizado.
7. **Documentación:** registrar el resultado.
8. **Git:** guardar los cambios en el historial.

No se considerará aprendida una tecnología únicamente por haber seguido instrucciones. Será necesario poder explicar y reproducir el procedimiento de forma autónoma.

# 9. Criterios generales de finalización

KitchenManager se considerará terminado cuando:

- Disponga de una base de datos bien diseñada.
- Permita gestionar ingredientes, categorías y proveedores.
- Controle entradas, salidas y existencias.
- Detecte niveles de stock insuficientes.
- Disponga de una aplicación funcional.
- Incluya validaciones y gestión de errores.
- Haya sido probado.
- Disponga de copias de seguridad y procedimientos de recuperación.
- Esté documentado.
- Pueda instalarse y ejecutarse siguiendo sus instrucciones.
- Tenga un repositorio GitHub organizado.

# 10. Registro de progreso

Este apartado se actualizará conforme avance el proyecto.

| Fase | Estado |
|---|---|
| Fase 1 — Entorno y Git | En progreso |
| Fase 2 — Base de datos | Pendiente |
| Fase 3 — Ingredientes y proveedores | Pendiente |
| Fase 4 — Inventario | Pendiente |
| Fase 5 — Linux | Pendiente |
| Fase 6 — Aplicación | Pendiente |
| Fase 7 — Pruebas | Pendiente |
| Fase 8 — Portfolio | Pendiente |

---

**Principio del proyecto:** construir un sistema real, entender cada decisión técnica y desarrollar las habilidades necesarias para trabajar profesionalmente como desarrollador.