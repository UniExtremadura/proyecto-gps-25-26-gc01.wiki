# Estimación de los requisitos con __Planning Pocker__
## ¿Qué es __Planning Pocker__?
__Planning pocker__ es una técnica de estimación basada en el consenso del equipo.   
Se utiliza principalmente para estimar el esfuerzo o el tamaño relativo de las **tareas de desarrollo de software**.   

Es una variación del método [Wideband Delphi](https://dharmacon.net/2023/07/05/logrando-consenso-en-las-estimaciones-el-metodo-wideband-delphi-explicado/) y es común en el **desarrollo ágil de software**. 

## Adaptación del __Plannig Pocker__ al entorno de trabajo
Para aplicar esta técnica a nuestro entorno de trabajo, utilizamos la herramienta web [Planning Pocker](https://planningpokeronline.com/).   
* El **Scrum Master** (Joel Estrella Berrocal) fue el encargado de crear una nueva partidad.
* En conjunto, el equipo decidió qué tipo de votación emplear. Tras la recomendación del profesorado, se optó por un sistema sencillo y claro: **T-shirts: XS, S, M, L, XL, ?** [Más información en estimación del esfuerzo y planificación de recursos](#estimación-del-esfuerzo-y-planificación-de-recursos)

## Desarrollo de la dinámica
1. **Creación de la partida**: el **Scrum Master** convoca a todo el equipo mediante una invitación a la partida creada en la herramienta.
2. **Definición de __issues__**: antes de comenzar la sesión de juego, el **Scrum Master** define las __issues__, que corresponden a las **historias de usuario** que serán estimadas.
3. **Estimación individual**:
* Cada integrante selecciona una carta que representa el nivel de complejidad que percibe para resolver esa __issue__.
* La escala sigue la lógica: **baja complejidad** -> **cartas de la mitad izquierda**, **alta complejidad** -> **cartas de la mitad derecha**.
4. **Revelación de resultados**: al terminar la votación, las cartas de todos los integrantes se muestran de manera simultánea.
5. **Debate**: si existen diferencias notables, se abre una discusión para que cada miembro exponga los motivos de su elección y se compartan distintos puntos de vista.
6. **Iteración**: el proceso se repite hasta consensuar la estimación de cada __issue__ que el Scrum Master tenía preparado.

## Resultado Final
El proceso concluye con una **tabla resumen de estimaciones**, que refleja el esfuerzo o la complejidad asociada a cada historia de usuario definidas en el proyecto. Esta tabla sirve como base para la planificación del proyecto.  


<div align="center">
 <h3>TABLA RESULTANTE</h3>
</div>

| HU  | Abdel | Alvaro | Joel | Alberto | Javier | Media |
|:-----:|:-------:|:--------:|:------:|:---------:|:--------:|:-------:|
| HU1: Visualizar contenido de compra  | M  |  M     |  M    |  S     |  S     |  M     |
| HU2: Visualizar métodos de pago  | S   | M   |   M   |   S    |   M    | M   |
| HU3: Visualizar reseñas de producto  | M     | S  | S  | S     | L      | S     |
| HU4: Aplicar filtro por artista  | S  | M      | S    | S     | M      | S     |
| HU5: Búsquedas más recientes  | XS    | M      | S    | S     | L      | S     |
| HU6: Filtros por género musical   | S     | S      | S    | XS    | S      | S     |
| HU7: Filtrar por ventas   | L     | M      | M    | L     | M      | M     |
| HU8: Credenciales privadas   | XS    | S      | S    | XS    | L      | S     |
| HU9: Privacidad método de pago  | XL    | L      | L    | L     | XL     | L     |
| HU10: Crear cuenta  | S     | S      | S    | XS    | S      | S     |
| HU11: Editar datos personales  | S     | S      | S   | S    | M      | S     |
| HU12: Posibilidad de eliminar cuenta  | XS    | XS     | S   | XS    | S     | S    |
| HU13: Asignar roles para controlar permisos  | XS    | XS     | S    | XS    | XS     | XS    |
| HU14: Géneros musicales al registrarte  | M     | S      | S    | S     | M      | S     |
| HU15: Visualizar perfil con información personalizada  | S     | S      | XS   | S     | S      | S     |
| HU16: Notificar al completar acción  | S     | S      | XS   | S     | S      | S     |
| HU17: Notificar al actualizar catálogo productos | **Descartado**      |  **Descartado**      | **Descartado**     | **Descartado**      | **Descartado**       |  **Descartado**     |
| HU18: Notificar promociones y descuentos  | S     | S      | XS    | M     | S      | S    |
| HU19: Notificar interacciones entre artistas y seguidores  | S     | L      | S    | S     | L      |  S     |
| HU20: Personalización de notificaciones  | M    | S     | S    | L    | M       |   S    |
| HU21: Historial y gestión de notificaciones  | S     | M      | M    | M     | S      |    M   |
| HU22: Reproducir canciones dentro de la aplicación  | M     | M      | M    | S     | L     |     M  |
| HU23: Acceder al perfil del artista desde canción/álbum  | S     | S      | S    | S     | S      |   S    |
| HU24: Añadir comentarios dentro de canción/álbum  | S     | S      | M    | XS     | S      |   S   |
| HU25: Interacción con el contenido sin interrupciones  | S      |  M      | S     | S      |  XS      | S      |
| HU26: Listar compras por filtros  | M      |  S     |  M    | M      |  L      | M     |
| HU27: Conocer estado de la compra  | S     | M      | M    | M     | S      |  M    |
| HU28: Visualizar información de la compra  | S     | M      | M    | S     | M      |  M |
| HU29: Modificar información de compra  | M    | M     | L   | L    | S     |  M    |
| HU30: Borrar productos de la compra  | XS    | XS     | XS   | XS    | XS     |   XS  |


## Estimación del esfuerzo y planificación de recursos
Tras la estimación de requisitos mediante **Planning Pocker**, las tallas se convirtieron a horas de trabajo según la tabla acordada.
Esto permitió distribuir las historias de usuario entre los distintos sprints respetando la capacidad efectiva del equipo y garantizando un uso equilibrado de los recursos.

### Conversión de tallas a horas
| Carta | Significado | Descripción | Horas Estimadas |
|:-------:|:-------------:|:-------------:|:------------:|
|**XS**| Muy baja complejidad | La tarea es sencilla, rápida de implementar y con poco riesgo. | 3 horas |
|**S**|Baja complejidad | La tarea requiere algo más de esfuerzo, pero sigue siendo manejable sin complicaciones. | 3 horas |
|**M**|Complejidad media | La tarea implica un esfuerzo notable, con cierta incertidumbre o dependencias. | 4 a 6 horas |
|**L**|Alta complejidad | La tarea requiere bastante trabajo, coordinación o puede tener riesgos importantes. | 7 a 9 horas |
|**XL**|Muy alta complejidad | La tarea es extensa, crítica o difícil de abordar sin dividirla en subtareas más pequeñas. | 10+ horas |
|**?**|Incertidumbre|No se dispone de suficiente información para estimar la tarea. Es necesario aclarar requisitos o dependencias. | ? |

### Asignación de esfuerzo por sprint
| Sprint | Historias incluidas | Total horas | Capacidad disponible | % utilización |
|:--------|:------------------|:------------:|:--------------------:|:-----------:|
| Sprint 1 | HU1,HU2,HU6,HU25,HU29,HU26,HU22,HU21,HU13,HU10,HU8 | 126 horas | 130 horas | 96% |
| Sprint 2 | HU3,HU9,HU4,HU23,HU24,HU28,HU30,HU19,HU20,HU12,HU15 | 122 horas | 130 horas | 92% |
| Sprint 3 | HU5,HU7,HU27,HU16,HU18,HU14,HU11,HU31| 126 horas | 130 horas | 96% |

Para consultar información relacionada con **Capacidad disponible** visita [aquí](https://github.com/UniExtremadura/proyecto-gps-25-26-gc01/wiki/C%C3%A1lculo-del-esfuerzo-del-equipo)
 
 [<- Volver al índice](https://github.com/UniExtremadura/proyecto-gps-25-26-gc01/wiki/%C3%8Dndice-Primera-Entrega-GPS)
