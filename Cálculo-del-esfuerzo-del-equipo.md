# Cálculo del esfuerzo del equipo
## ¿Qué es el esfuerzo de un equipo?
El esfuerzo de un equipo es la **acción coordinada y colaborativa de sus miembros para lograr un objetivo común**, donde cada integrante aporta sus habilidades, conocimientos y energía de manera simultánea, resultando en un rendimiento superior al de la suma de los esfuerzos individuales.

## ¿Qué es la capacidad de un equipo?
La capacidad de un equipo es la cantidad de trabajo que dicho equipo puede completar de forma realista en un periodo determinado, considerando factores como el número de miembros, sus habilidades, la duración del trabajo, el tiempo que dedican a otras tareas y el tiempo libre, entre otros factores.

# Planificación de la capacidad del equipo
La planificación debe recoger, por semana en nuestro caso, las horas que cada miembro dedica a actividades relacionadas con GPS y ASEE, separando reuniones (sesiones) del trabajo productivo (creación de requisitos, desarrollo, etc.). Con esos datos obtenemos las horas-esfuerzo del equipo.

Tabla Horas-Esfuerzo Semanales
| Miembros | Media horas/semana GPS | Horas ASEE (no requisitos) | Horas sesiones GPS+ASEE | Horas creación requisitos ASEE | Horas totales proyecto ASEE + GPS |
|:----------:|:---------:|:-----------:|:---------:|:---------:|:---------:|
| Álvaro | 4 | 7 | 4 | 4 | 19 |
| Abdel | 3 | 7 | 4 | 5 | 19 |
| Alberto | 3 | 8 | 4 | 6 | 21 |
| Javier | 3 | 6 | 4 | 6 | 19 |
| Joel | 4 | 6 | 4 | 6 | 20 |

## Fórmulas utilizadas
* **Horas totales por miembro**: Media GPS + Horas ASEE (no reqs) + Horas sesiones + Horas creación requisitos.
* **Capacidad equipo** = ∑(Horas totales por miembroᵢ) = 100h/semana 
* **Capacidad efectiva** = Capacidad equipo * (1 - buffer) -> 100 * 0.8 = 80h/semana

El buffer hace referencia a horas relacionadas a imprevistos, ausencias y retrasos. De esta manera, no se utiliza el 100% de capacidad efectiva para planificar tareas. Sería lo ideal, pero no se puede conseguir.