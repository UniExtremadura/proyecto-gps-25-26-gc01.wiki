Este documento recoge las prácticas impuestas por el grupo C-01 para el desarrollo del proyecto asociado.
Crear un buen conjunto de especificaciones ayuda a mantener un orden y sentido en el ciclo de vida del proyecto.

### 1. Se usará la plataforma de GitHub para mantener cada uno de los repositorios y ejecutar el control de versiones.
### 2. Se creará un repositorio por cada servicio del proyecto. 
- El nombre de los repositorios deberá respetar la estructura: *[nombre-proyecto]\_gc01-gps25\_[nombre-servicio]*. Por ejemplo: undersounds\_gc01-gps25\_content-service
### 3. Se hará uso del workflow típico para proyectos en GitHub. Se cuenta con las siguientes ramas:
* **master**: Rama principal para producción. Protegida de base. Solo se actualiza mediante *pull requests* revisados y aprobados.
* **develop**: Rama de desarrollo. De esta surgen todas las ramas para implementación de *features* y se unen a ella una vez terminadas. Además podrá usar:
* **feature/**: Ramas destinadas al desarrollo de nuevas funcionalidades o mejoras. Se crean a partir de `develop` y se nombran con el identificador del ticket correspondiente, por ejemplo: `feature/PROJ-123-nueva-funcionalidad`.
* **release/**: Rama destinada a la preparación de versiones estables antes del despliegue en producción. Se crea desde `develop` cuando el conjunto de funcionalidades está completo. Permite realizar pruebas finales, correcciones menores y ajustes de documentación. Tras su validación, se fusiona en `master` y en `develop`.
* **hotfix/**: Ramas destinadas a aplicar correcciones urgentes directamente sobre producción. Se crean desde `master` y, una vez resuelto el problema, se fusionan tanto en `master` como en `develop` para mantener la coherencia del código.
* **bugfix/**: Ramas orientadas a la corrección de errores detectados durante el desarrollo o las pruebas, sin afectar directamente a producción. Se crean desde `develop` y se integran de nuevo en ella una vez corregidos.
### 4. Se usará SmartCommits con Jira:
- Un SmartCommit no puede ser superior a una línea
- <texto> <ISSUE_ID> <texto> #<comando> <opcional – parámetros del comando>
- Cualquier texto entre el ID de la Issue y el comando es ignorado 
- comando puede ser:
    - feat: nueva funcionalidad
    - fix: corrección de bug
    - docs: documentación
    - style: formato, espacios, puntos y comas, sin cambios de lógica
    - refactor: cambios internos sin afectar comportamiento
    - test: añadir o modificar tests
    - chore: tareas de mantenimiento (build, dependencias, CI/CD)
    - Incluir ID de Jira. Ejemplo: PROY-123 feat: implementar login de usuario

