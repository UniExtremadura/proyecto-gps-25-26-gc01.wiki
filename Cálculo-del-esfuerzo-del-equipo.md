# Cálculo del esfuerzo del equipo
## ¿Qué es el esfuerzo de un equipo?
El esfuerzo de un equipo es la **acción coordinada y colaborativa de sus miembros para lograr un objetivo común**, donde cada integrante aporta sus habilidades, conocimientos y energía de manera simultánea, resultando en un rendimiento superior al de la suma de los esfuerzos individuales.

## ¿Qué es la capacidad de un equipo?
La capacidad de un equipo es la cantidad de trabajo que dicho equipo puede completar de forma realista en un periodo determinado, considerando factores como el número de miembros, sus habilidades, la duración del trabajo, el tiempo que dedican a otras tareas y el tiempo libre, entre otros factores.

# Planificación de la capacidad del equipo
La planificación debe recoger, por semana en nuestro caso, las horas que cada miembro dedica a actividades relacionadas con GPS y ASEE, separando reuniones (sesiones) del trabajo productivo (creación de requisitos, desarrollo, etc.). Con esos datos obtenemos las horas-esfuerzo del equipo.

## Tabla Horas-Esfuerzo Semanales
| Miembros | Horas Gestión/Trabajo | Otras tareas | Horas sesiones GPS+ASEE | Horas implementación | Total horas dedicadas |
|:----------:|:---------:|:-----------:|:---------:|:---------:|:---------:|
| Product Owner | 5 | 5 | 8 | 9 | 27 |
| Tech Leader | 3 | 4 | 8 | 10 | 25 |
| Scrum Master | 6 | 6 | 8 | 7 | 27 |
| DevOps | 5 | 6 | 8 | 9 | 28 |
| Developer | 1 | 3 | 8 | 11 | 23 |

### Significado de las columnas asociadas a la tabla
- **Horas Gestión/Trabajo**: Horas dedicadas cada semana a la documentación y gestión de cada una de los entregables de GPS y ASEE.
- **Otras tareas**: Horas dedicadas cada semana al aprendizaje tecnologías necesarias para completar las funcionalidades de las historias de usuario.
- **Horas sesiones GPS+ASEE**: Horas dedicada cada semana a las clases de teoría y práctica de las asignaturas ASEE + GPS.
- **Horas implementación**: Horas dedicadas cada semana a la implementación de las funcionalidades requeridas para completar las historias de usuario.
- **Total horas dedicadas**: Total de horas semanales dedicadas por cada miembro del equipo al conjunto de asignaturas de ASEE-GPS. 

## Fórmulas utilizadas
* **Horas totales por miembro**: Horas Gestión/Trabajo + Otras tareas + Horas sesiones GPS+ASEE + Horas implementación.
* **Capacidad equipo** = ∑(Horas totales por miembroᵢ) = 130h/semana 
* **Capacidad efectiva del equipo** = Capacidad equipo * (1 - buffer) -> 130 * 0.8 = 104h/semana
* **Capacidad efectiva Product Owner** = Horas totales por miembro * (1 - buffer) -> 27 * 0.8 = 21,6 h/semana
* **Capacidad efectiva Tech Leader** = Horas totales por miembro * (1 - buffer) -> 25 * 0.8 = 20 h/semana
* **Capacidad efectiva Scrum Master** = Horas totales por miembro * (1- buffer) -> 27 * 0,8 = 21,6 h/semana
* **Capacidad efectiva DevOps** = Horas totales por miembro * (1 - buffer) -> 28 * 0,8 = 22,4 h/semana
* **Capacidad efectiva Developer** = Horas totales por miembro * (1 - buffer) -> 23 * 0,8 = 18,4 h/semana

El buffer hace referencia a horas relacionadas a imprevistos, ausencias y retrasos. De esta manera, no se utiliza el 100% de capacidad efectiva para planificar tareas. Sería lo ideal, pero no se puede conseguir.

## Esfuerzo de requisitos
Teniendo en cuenta la prioridad asignada a los requisitos [MoSCow](https://github.com/UniExtremadura/proyecto-gps-25-26-gc01/wiki/Priorizaci%C3%B3n-de-los-requisitos) y la complejidad de realización de los mismos [Planning Poker](https://github.com/UniExtremadura/proyecto-gps-25-26-gc01/wiki/Estimaci%C3%B3n-de-los-requisitos-con-Planning-Pocker), se ha estimado el tiempo aproximado de implementación, así como el sprint en el que se llevarán a cabo.

Historia Usuario | Prioridad | Horas estimadas | Sprint de desarrollo
-- | -- | -- | --
H01 - Visualizar contenido de compra| Must | 6 | 1
H02 - Visualizar métodos de pago| Must | 4 | 1
H06 - Filtros por género musical| Must | 3 | 1
H25 - Interacción con el contenido sin interrupciones| Must | 3 | 1
H29 - Modificar información de compra| Must | 4 | 1
H26 - Listar compras por filtros | Must | 4 | 1
H22 - Reproducir canciones dentro de la aplicación| Must | 4 | 1
H21 - Historial y gestión de notificaciones| Must | 5 | 1
H13 - Asignar roles para controlar permisos| Must | 3 | 1
H10 - Crear cuenta| Must | 3 | 1
H08 - Credenciales privadas| Must | 3 | 1
H03 - Visualizar reseñas de productos| Should| 3 | 2
H09 - Privacidad métodos de pago| Must | 7 | 2
H04 - Aplicar filtros por artista| Should| 3 | 2
H23 - Acceder al perfil del artista desde canción/álbum| Should| 3 | 2
H24 - Añadir comentarios dentro de canción/álbum | Should | 3 | 2
H28 - Visualizar información de compra | Should | 4 | 2
H30 - Borrar productos de la compra | Should | 3 | 2
H19 - Notificar interacciones entre artistas y seguidores| Should | 3 | 2
H20 - Personalización de notificaciones | Should | 3 | 2
H12 - Posibilidad de eliminar cuenta| Must | 3 | 2
H15 - Visualizar perfil con información personalizada| Should | 3 | 3
H05 - Búsquedas más recientes | Could | 3 | 3
H07 - Filtrar por ventas| Could | 4 | 3
H27 - Conocer estado de la compra| Could | 4 | 3
H16 - Notificar al completar acción| Could | 3 | 3
H18 - Notificar promociones y descuentos| Could | 3 | 3
H14 - Géneros musicales al registrarse| Could | 3 | 3
H11 - Editar datos personales| Could| 3 | 3
H31 - Testing y pruebas| Could| 17 | 3
H17 - Notificar al actualizar catálogos de productos| Won't| 0 | —

Sumando el esfuerzo de todos los requisitos, y teniendo en cuenta el buffer de imprevistos, mencionado anteriormente nos da una estimación total de 96 horas dedicadas a la implementación de lo mismo. Esto nos da un margen de 8 horas **efectivas** para corregir imprevistos o implementar requisitos menos prioritarios.

> ¡IMPORTANTE! -> La capacidad efectiva que tiene un miembro del equipo a la semana, para ASEE+GPS, no tiene por qué completarse al 100%, pueden existir variaciones que luego se compensarán en la tarea de **TESTING**, dedicada para ser realizada en el tercer sprint.
Además, para definir las horas estimadas a cada historia de usuario, se hace uso de las horas representadas en la columna **Horas implementación** en la **Tabla Horas-Esfuerzo Semanales**. Esto se debe a que para completar y cumplir con cada historia de usuario, solo se usarán horas de implementación.

[<- Volver al índice](https://github.com/UniExtremadura/proyecto-gps-25-26-gc01/wiki/%C3%8Dndice-Primera-Entrega-GPS)
