## Estructura GitFlow
Para llevar a cabo el proceso de desarrollo software se ha llevado a cabo la estructura GitFlow. Siguiendo directrices previamente establecidas por el equipo, han sido creados seis repositorios distintos, uno por cada microservicio existente, dentro de los cuales se componen principalmente de las siguientes ramas:
* Main: es la rama principal de los repositorios.
* Develop: es la rama sobre la que se desarrolla el código principal del microservicio. Debe ser estable.
* Ramas de historias de usuario: con el fin de no dañar la rama Develop, para cada historia de usuario existente asignada a cada microservicio se ha creado una rama a partir de la Develop. En estas ramas se han implementado los cambios concretos para cumplir con las historias requeridas. Una vez se compruebe que el funcionamiento de la rama es correcto, se llevan a cabo los procesos necesarios para trasladar los cambios de esa rama con la rama Develop (mediante Merge).
<img width="480" height="320" alt="image" src="https://github.com/user-attachments/assets/bc61c072-5a73-4c49-b603-a32fc59ed6de" />

Es importante mencionar que para que la vinculación de GitHub a JIRA sea efectiva, las ramas de historias de usuario deben ser creadas a través de JIRA. De este modo se garantizará la integración automática.

> Cabe mencionar el problema que se ha detectado en el primer sprint con **las ramas dedicadas a las historias de usuario**. En ellas, se registró una confirmación directa con GitHub, sin antes confirmar sus subtareas pertinentes. A la hora de poner en situación el problema que se arrastró durante todo el primer sprint a los profesores de la asignatura, el equipó entendió como realizar confirmaciones en Jira de forma correcta, propagando su correcta utilización en los siguientes spirnts.  
**No se ha subsadano** el problema del primer sprint para que quede registrado los fallos cometidos.

## Informes Sprints:
Los informes de Sprints se encuentran documentados en las siguientes páginas:
* [Informes Sprint 1](Informes-Sprint-1)
* [Informes Sprint 2](Informes-Sprint-2)
* [Informes Sprint 3](Informes-Sprint-3)

## Estructuras de commits
Vease la sección [Estructura de Commits](Estructuras-de-commits) 
## Árboles de commits (1 por proyecto)
[Diagramas de Árboles de Commits](Diagramas-de-Árboles-de-Commits) 
## Incidencias
A lo largo del desarrollo de la práctica se han detectado diversas incidencias y conflictos. Algunos por malentendidos dentro del equipo, otros por falta de una planificación ideal adecuada (lo cual ha llevado a retrasos de tareas). No obstante, el equipo se ha comprometido en medida de lo posible para subsanar las incidencias, de tal modo que, si bien la planificación no ha sido exactamente como iba a ser inicialmente, el desarrollo del proceso de software se podría considerar relativamente favorable.
En la sección [Incidencias registradas](Incidencias-registradas) se habla de ello con más detalle.
