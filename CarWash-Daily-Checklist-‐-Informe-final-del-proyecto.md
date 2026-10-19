# CarWash Daily Checklist

## Informe final del proyecto

**Autor:** Michael Ramirez
**Plataforma:** Android
**Lenguaje:** Kotlin
**Estado:** Versión funcional 1.0.0

## 1. Descripción del proyecto

CarWash Daily Checklist es una aplicación móvil desarrollada para organizar y supervisar las tareas diarias de un lava autos. El proyecto surge de una necesidad observada en mi lugar de trabajo, donde actividades como revisar los productos de limpieza, organizar las herramientas, verificar los equipos y acondicionar las áreas deben completarse de manera constante.

La aplicación convierte este procedimiento en una lista digital desde la cual se pueden crear, consultar, editar, completar y eliminar tareas.

## 2. Problema identificado

En el lava autos, varias actividades operativas se recordaban informalmente o se comunicaban de manera verbal. Este método podía generar olvidos, retrasos o inconsistencias, especialmente en la revisión de productos, herramientas y equipos.

CarWash Daily Checklist busca reducir este problema mediante una herramienta sencilla que permite registrar las tareas y comprobar cuáles están pendientes o terminadas.

## 3. Objetivo del proyecto

Desarrollar una aplicación Android funcional que facilite la organización de las tareas operativas de un lava autos y conserve la información localmente para que continúe disponible después de cerrar la aplicación.

## 4. Funciones implementadas

La versión actual permite:

* Crear tareas con título y descripción opcional.
* Validar que cada tarea tenga un título.
* Visualizar las tareas guardadas.
* Editar el título y la descripción.
* Eliminar tareas mediante una confirmación.
* Marcar tareas como completadas o pendientes.
* Mostrar un contador de tareas pendientes.
* Filtrar por todas, pendientes o completadas.
* Mostrar mensajes cuando un filtro no tiene resultados.
* Conservar los datos después de cerrar la aplicación.
* Desplazar la pantalla cuando existen muchas tareas.

## 5. Tecnologías utilizadas

* Android Studio.
* Kotlin.
* XML.
* Android SDK.
* Android Jetpack.
* Room.
* SQLite.
* Kotlin Coroutines.
* Flow.
* Gradle.
* KSP.
* Git.
* GitHub.
* GitHub Desktop.

## 6. Arquitectura y almacenamiento

La aplicación utiliza Room como capa de acceso a una base de datos SQLite local. Cada tarea almacena la siguiente información:

* Identificador.
* Título.
* Descripción.
* Estado pendiente o completado.
* Fecha de creación.

Los componentes principales de la base de datos son:

* Task.kt: representa una tarea.
* TaskDao.kt: contiene las operaciones para consultar, insertar, actualizar y eliminar.
* AppDatabase.kt: crea y administra la base de datos.
* MainActivity.kt: conecta la interfaz con la información almacenada.

## 7. Flujo general de la aplicación

Usuario
   ↓
Interfaz de la aplicación
   ↓
MainActivity
   ↓
TaskDao
   ↓
Room
   ↓
Base de datos SQLite

Cuando el usuario crea, edita, completa o elimina una tarea, Room guarda el cambio. La interfaz observa las modificaciones y actualiza automáticamente la lista y el contador.

## 8. Pruebas realizadas

Se verificaron las siguientes operaciones:

* Inicio de la aplicación sin cierres inesperados.
* Validación del título obligatorio.
* Creación de tareas.
* Edición sin duplicados.
* Cancelación de edición.
* Eliminación con confirmación.
* Cancelación de eliminación.
* Marcado y desmarcado de tareas.
* Actualización correcta del contador.
* Filtros de todas, pendientes y completadas.
* Mensajes en filtros sin resultados.
* Desplazamiento con listas largas.
* Persistencia después de cerrar y volver a abrir la aplicación.

La aplicación fue probada en un dispositivo virtual Pixel 6 con API 35.

## 9. Resultado final

CarWash Daily Checklist alcanzó el objetivo previsto para su primera versión. La aplicación permite gestionar las tareas principales del lava autos y conserva los cambios en el dispositivo mediante Room y SQLite.

Las pruebas confirmaron que las funciones de creación, consulta, edición y eliminación trabajan correctamente. Los filtros también permiten separar las tareas pendientes de las completadas.

## 10. Reflexión

El desarrollo de CarWash Daily Checklist me permitió convertir una necesidad real de mi entorno laboral en una aplicación Android funcional. Durante el proyecto aprendí a organizar una interfaz con XML, programar la lógica con Kotlin y utilizar Room para conservar la información localmente.

Uno de los principales retos fue conectar las operaciones de creación, edición, eliminación y cambio de estado con la base de datos sin afectar la experiencia del usuario. Las pruebas finales confirmaron que las tareas permanecen guardadas después de cerrar la aplicación y que los filtros funcionan correctamente.

El proyecto también fortaleció mi comprensión de Git y GitHub, ya que cada avance importante fue documentado mediante commits, README y changelog.

## 11. Posibles mejoras futuras

* Incorporar prioridades y categorías.
* Agregar fechas límite.
* Generar recordatorios mediante WorkManager.
* Añadir búsqueda de tareas.
* Crear reportes de tareas completadas.
* Incorporar sincronización opcional en la nube.
* Agregar diferentes cuentas o roles.
* Implementar más pruebas automatizadas.

## 12. Enlaces del proyecto

Repositorio de CarWash Daily Checklist: [CarWash Daily Checklist](https://github.com/Michael3848/CarWash-Daily-Checklist)

README del proyecto: https://github.com/Michael3848/CarWash-Daily-Checklist/blob/main/README.md

Registro de cambios: [Registro de cambios](https://github.com/Michael3848/CarWash-Daily-Checklist/blob/main/CHANGELOG.md)

Autor
Michael Ramirez