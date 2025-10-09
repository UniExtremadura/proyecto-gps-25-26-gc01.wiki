# Cálculo del esfuerzo del equipo
## ¿Qué es el esfuerzo de un equipo?
El esfuerzo de un equipo es la **acción coordinada y colaborativa de sus miembros para lograr un objetivo común**, donde cada integrante aporta sus habilidades, conocimientos y energía de manera simultánea, resultando en un rendimiento superior al de la suma de los esfuerzos individuales.

## ¿Qué es la capacidad de un equipo?
La capacidad de un equipo es la cantidad de trabajo que dicho equipo puede completar de forma realista en un periodo determinado, considerando factores como el número de miembros, sus habilidades, la duración del trabajo, el tiempo que dedican a otras tareas y el tiempo libre, entre otros factores.

# Planificación de la capacidad del equipo
La planificación debe recoger, por semana en nuestro caso, las horas que cada miembro dedica a actividades relacionadas con GPS y ASEE, separando reuniones (sesiones) del trabajo productivo (creación de requisitos, desarrollo, etc.). Con esos datos obtenemos las horas-esfuerzo del equipo.

Tabla Horas-Esfuerzo Semanales
| Miembros | Media horas/semana GPS | Horas ASEE (no requisitos) | Horas sesiones GPS+ASEE | Horas implementación ASEE | Horas totales proyecto ASEE + GPS |
|:----------:|:---------:|:-----------:|:---------:|:---------:|:---------:|
| Álvaro | 6 | 7 | 4 | 9 | 26 |
| Abdel | 3 | 7 | 4 | 10 | 24 |
| Joel | 7 | 8 | 4 | 6 | 25 |
| Javier | 5 | 6 | 4 | 7 | 22 |
| Alberto | 3 | 8 | 4 | 11 | 26 |

## Fórmulas utilizadas
* **Horas totales por miembro**: Media GPS + Horas ASEE (no reqs) + Horas sesiones + Horas creación requisitos.
* **Capacidad equipo** = ∑(Horas totales por miembroᵢ) = 100h/semana 
* **Capacidad efectiva** = Capacidad equipo * (1 - buffer) -> 100 * 0.8 = 80h/semana

El buffer hace referencia a horas relacionadas a imprevistos, ausencias y retrasos. De esta manera, no se utiliza el 100% de capacidad efectiva para planificar tareas. Sería lo ideal, pero no se puede conseguir.


## Esfuerzo de requisitos
Teniendo en cuenta la prioridad asignada a los requisitos [MoSCow](https://github.com/UniExtremadura/proyecto-gps-25-26-gc01/wiki/Priorizaci%C3%B3n-de-los-requisitos) y la complejidad de realización de los mismos [Planning Poker](https://github.com/UniExtremadura/proyecto-gps-25-26-gc01/wiki/Estimaci%C3%B3n-de-los-requisitos-con-Planning-Pocker), se ha estimado el tiempo aproximado de implementación, así como el sprint en el que se llevarán a cabo.

Historia Usuario | Prioridad | Horas estimadas | Sprint de desarrollo
-- | -- | -- | --
H1 - Visualizar contenido de compra| Must | 3 | 1
H2 - Visualizar métodos de pago| Must | 3 | 1
H4 - Notificar al comprar| Must | 3 | 1
H7 - Filtros por género musical| Must | 3 | 1
H9 - Credenciales privadas| Must | 4 | 1
H11 - Crear cuenta| Must | 3 | 1
H13 - Posibilidad de eliminar cuenta| Must | 1 | 1
H14 - Asignar roles para controlar permisos| Must | 1 | 1
H23 - Interacción con el contenido sin interrupciones| Must | 3 | 1
H28 - Visualizar el catálogo de productos disponibles| Must | 3 | 1
H29 - Filtros de búsquedas en los productos| Must | 3 | 1
H31 - Seleccionar número de unidades que se desea comprar| Must | 1 | 1
H10 - Privacidad método de pago| Must | 7 | 2
H20 - Reproducir canciones dentro de la aplicación| Must | 5 | 2
H25 - Estadísticas de rendimiento de aplicación| Must | 7 | 2
H3 - Visualizar reseñas de producto | Should | 7 | 2
H5 - Aplicar filtro por artista | Should | 5 | 2
H12 - Editar datos personales| Should | 5 | 2
H16 - Visualizar perfil con información personalizada| Should | 3 | 3
H24 - Estadísticas de uso de la aplicación| Should | 7 | 3
H21 - Acceder al perfil del artista desde canción/álbum| Should | 2 | 3
H22 - Añadir comentarios dentro de canción/álbum| Should | 5 | 3
H6 - Búsquedas más recientes | Could | 4 | 3
H8 - Filtrar por ventas| Could | 4 | 3
H15 - Géneros musicales al registrarte| Could | 4 | 3
H17 - Notificar al completar acción| Could | 3 | 3
H19 - Notificar promociones y descuentos| Could | 4 | 3
H30 - Visualizar stock de producto antes de comprarlo| Could | 1 | 3
H18 - Notificar al actualizar catálogo productos| Won’t | 0 | —
H26 - Comparar estadísticas semanales para identificar anomalías| Won’t | 0 | —
H27 - Recomendaciones sobre mejoras de rendimiento| Won’t | 0 | —

Sumando el esfuerzo de todos los requisitos, nos da un total de 104 horas dedicadas a la implementación de lo mismo. Esto nos da un margen de 25 horas para corregir imprevistos o implementar requisitos menos prioritarios.


[<- Volver al índice](https://github.com/UniExtremadura/proyecto-gps-25-26-gc01/wiki/%C3%8Dndice-Primera-Entrega-GPS)
