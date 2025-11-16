## Estructura GitFlow
Para llevar a cabo el proceso de desarrollo software se ha llevado a cabo la estructura GitFlow. Para ello, inicialmente han sido creados cinco repositorios distintos, uno por cada microservicio existente, dentro de los cuales se componen principalmente de las siguientes ramas:
* Main: es la rama principal de los repositorios.
* Develop: es la rama sobre la que se desarrolla el código principal del microservicio. Debe ser estable.
* Ramas de historias de usuario: con el fin de no dañar la rama Develop, para cada historia de usuario existente asignada a cada microservicio se ha creado una rama a partir de la Develop. En estas ramas se han implementado los cambios concretos para cumplir con las historias requeridas. Una vez se compruebe que el funcionamiento de la rama es correcto, se llevan a cabo los procesos necesarios para trasladar los cambios de esa rama con la rama Develop (mediante Merge).
<img width="480" height="320" alt="image" src="https://github.com/user-attachments/assets/bc61c072-5a73-4c49-b603-a32fc59ed6de" />

Es importante mencionar que para que la vinculación de GitHub a JIRA sea efectiva, las ramas de historias de usuario deben ser creadas a través de JIRA. De este modo se garantizará la integración automática.


# Realización de tareas

# Estructura de commits
# Incidencias
# Árboles de commits
# Informes de JIRA por cada sprint



------
 CALIDAD DEL INFORME
 Trabajo, longitud
 Redacción
 Inclusión y análisis de informes de Jira
 Configuración de la conexión con GH
 USO DE SMARTCOMMITS Y MERGE
 Creación de ramas para cada feature/HU
 Uso de ids de las issues de Jira para identificar las ramas
 Uso de ids de las issues de Jira para identificar los commits
 Uso de un único commit por tarea
 Árbol de commits y merge correcto (uso de merge non fast forward)
 Uso de la imputación de tiempo en cada tarea
 Inclusión de comentarios en los commits
 Cambios de estados en las tareas
 Opcional (uso de pull request y ramas protegidas)
 TRABAJO DEL GRUPO
 Se han entregado las acta