## Elección de metodología de desarrollo
Para el desarrollo de nuestro proyecto hemos elegido la metodología ágil Scrum, adaptada a las necesidades y horarios del equipo. El proceso de desarrollo estará organizado en sprints semanales, con el objetivo de entregar avances continuos y mantener una comunicación constante entre los miembros del grupo y con los interesados en el proyecto.

## Adaptación de Scrum a nuestro proyecto
Cada sprint iniciará los miércoles durante la hora de laboratorio, donde se realizará una reunión de planificación para asignar los requisitos entre los miembros del grupo según su rol. En esta reunión se levantará un acta que incluirá: las tareas asignadas, el responsable de cada una, la fecha de entrega prevista, el esfuerzo estimado y el estado de la tarea (entregada, retrasada o pendiente). También se documentarán los puntos clave mencionados por el profesor y los acuerdos grupales alcanzados.

Durante el fin de semana, se llevará a cabo una reunión de seguimiento con todos los miembros del grupo para revisar los avances, exponer posibles problemas y coordinar soluciones. En caso de surgir inconvenientes específicos, se programarán reuniones adicionales con los miembros cuyo rol esté directamente relacionado con el requisito afectado. Todas las reuniones deberán quedar documentadas para mantener un historial claro del progreso y las decisiones tomadas.

## Nomenclatura de metodología Scrum seguida
Se emplea la nomenclatura oficial del marco Scrum para definir las actividades y artefactos:
| Evento Scrum | Descripción | ¿Se realiza? |
|--------------|-------------|--------------|
| Product Backlog Refinement | Priorización y declaración de requisitos | Sí |
| Sprint Planning | Planificación del sprint: Selección de historias de usuario a realizar y estimación de esfuerzo | Sí |
| Daily Scrum | Reunicón diaria de seguimiento (15 min) | 2 días a la semana |
| Sprint Execution | Implementación de historias de usuario asignadas | Sí |
| Sprint Review | Revisión del trabajo realizado en el sprint y presentación del mismo a los interesados | Sí |
| Sprint Restrospective | Revisión y reflexión interna del equipo para mejorar en el siguiente Sprint | Sí | 

### Secuencialidad entre las actividades definidas
```mermaid
flowchart TD
    A[Product Backlog Refinement] --> | Refinamiento | B(Sprint Planning)
    B --> | Asignación Trabajo | C(Sprint Execution)
    C --> D{Fin del Sprint}
    D --> | Sí | E(Sprint Review)
    E --> | Retroalimentación interna | F(Sprint Restrospective)
    D --> | No | C
    F --> | Comienzo de nuevo sprint | A 
```

## Definition of Ready (DoR)
La **Definición de Ready** establece los criterios mínimos por los que debe de pasar y cumplir cada historia de usuario registrada en el **Product Backlog**  antes de ser seleccionada para su desarrollo dentro de un Sprint.

### Criterios generales de __**Ready**__:
Una historia de usuario se considera **Ready** cuando cumple con los siguiente puntos:
1. **Descripción clara y comprensible**:
La historia está redactada de forma concisa, utilizando el formato estándar __Como [rol], quiero [funcionalidad] para [beneficion]__.
2. **Criterios de aceptación definidos y verificados**:
Se especifican los criterios propios de cada historia de usuario, que deben cumplirse para considerar que esa historia está completa.
3. **Priorización aprobada entre todo el equipo**:
Todo el equipo debe debatir, aplicando la técnica MoSCoW, la prioridad correspondiente de esa historia de usuario en el **backlog**.
4. **Estimación de esfuerzo realizado**:
El equipo de desarrollo debe estimar la complejidad o esfuerzo que conlleva la implementación de esa historia, por horas-esfuerzos y aplicando la técnica de Planning Pocker.
5. **Dependencias identificadas y resueltas**:
No existen impedimentos funcionales, técnicos o personales que bloqueen su desarrollo.

6. **Aprobación final por parte del Product Owner**:
El Product Owner confirma que la historia puede ser planificada para su ejecución.

## Definition of Done (DoD)
La **Definición of Done** establece criterios de finalización que garantizan que una historia de usuario está completamente terminada y cumple con los estándares de calidad del proyecto.

### Criterios generales de __**Done**__:
Una historia se considera **Done** cuando cumple con los siguientes requisitos:
1. **Código completado e integrado**:
La funcionalidad ha sido desarrollada, integrada en el repositorio principal y pasa la compilación sin errores.
2. **Pruebas unitarias superadas**:
Se han creado y ejecutado pruebas unitarias con resultados satisfactorios.
3. **Pruebas de integración y aceptación validadas**:
El funcionamiento se ha validad en conjunto con otras funcionalidades del sistema, cumpliendo los criterios de aceptación.
4. **Revisión del código realizada**:
El código ha sido revisado por los otros miembros del equipo
5. **Documentación actualizada**:
Se ha actualizado la documentación asociada a la funcionalidad, detallando su flujo de ejecución y objetivos cumplidos.
6. **Cumplimiento de estándares de codificación**:
El código respeta las normas establecidas para el proyecto (principio de responsabilidad única, legibilidad, documentación interna, etc)
7. **Aprobación del Product Owner**:
El Product Owner confirma que la funcionalidad cumple con los criterios de aceptación definidos en el **backlog**.

## Conclusiones de cada Sprint
Al finalizar cada sprint, el equipo llevará a cabo una revisión del sprint con los interesados en el proyecto. En esta sesión se presentará el incremento del producto desarrollado, se recogerán comentarios y observaciones, y se identificarán los ajustes o mejoras a incorporar en el siguiente sprint. A lo largo de la elaboración del proyecto se realizará una gráfica en la que se vaya marcando como completado cada uno de los requisitos.

[<- Volver al índice](https://github.com/UniExtremadura/proyecto-gps-25-26-gc01/wiki/%C3%8Dndice-Primera-Entrega-GPS)
