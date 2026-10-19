# CarWash Daily Checklist 
## Descripción
Aplicación Android para organizar las tareas diarias de un lava autos.

## Problema identificado
Las tareas operativas se comunicaban verbalmente o dependían de la memoria, lo que podía generar olvidos y retrasos.

## Objetivo

Proporcionar una lista digital para crear, editar, completar, eliminar y consultar tareas.

## Funciones implementadas

* Creación de tareas.
* Edición y eliminación.
* Marcado de tareas completadas.
* Filtros por estado.
* Persistencia mediante Room.
* Desplazamiento para listas extensas.

## Tecnologías

* Android Studio.
* Kotlin.
* XML.
* Room.
* SQLite.
* Coroutines y Flow.
* Git y GitHub.

## Resultado
La aplicación fue compilada y probada en un emulador Pixel 6 con API 35. Las operaciones CRUD, los filtros y la persistencia funcionaron correctamente.

# Reflexión

El desarrollo de CarWash Daily Checklist me permitió convertir una necesidad real de mi entorno laboral en una aplicación Android funcional. Durante el proyecto aprendí a organizar una interfaz con XML, programar la lógica con Kotlin y utilizar Room para conservar la información localmente. Uno de los principales retos fue conectar las operaciones de creación, edición, eliminación y cambio de estado con la base de datos sin afectar la experiencia del usuario. Las pruebas finales confirmaron que las tareas permanecen guardadas después de cerrar la aplicación y que los filtros funcionan correctamente. Este proyecto también fortaleció mi comprensión de Git y GitHub, ya que cada avance importante quedó documentado mediante commits, README y changelog. Como mejora futura, incorporaría recordatorios con WorkManager, prioridades y reportes que ayuden a supervisar la operación diaria del lava autos.

## Enlaces

README: https://github.com/Michael3848/CarWash-Daily-Checklist/blob/main/README.md
Changelog: Registro de cambios
Repositorio: CarWash Daily Checklist