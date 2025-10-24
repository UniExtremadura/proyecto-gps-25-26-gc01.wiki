# Estimación de los requisitos con __Planning Pocker__
## ¿Qué es __Planning Pocker__?
__Planning pocker__ es una técnica de estimación basada en el consenso del equipo.   
Se utiliza principalmente para estimar el esfuerzo o el tamaño relativo de las **tareas de desarrollo de software**.   

Es una variación del método [Wideband Delphi](https://dharmacon.net/2023/07/05/logrando-consenso-en-las-estimaciones-el-metodo-wideband-delphi-explicado/) y es común en el **desarrollo ágil de software**. 

## Adaptación del __Plannig Pocker__ al entorno de trabajo
Para aplicar esta técnica a nuestro entorno de trabajo, utilizamos la herramienta web [Planning Pocker](https://planningpokeronline.com/).   
* El **Scrum Master** (Joel Estrella Berrocal) fue el encargado de crear una nueva partidad.
* En conjunto, el equipo decidió qué tipo de votación emplear. Tras la recomendación del profesorado, se optó por un sistema sencillo y claro: **T-shirts: XS, S, M, L, XL, ?** [Más información en el anexo](#anexo-leyenda-del-metodo-de-votacion-t-shirts)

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
| HU1: Visualizar contenido de compra  | M - Perfeccionismo en el frontend. No es trivial     |  S     |  M    |  S     |  S     |  S     |
| HU2: Visualizar métodos de pago  | S     | M - Profundización con pasarela     |   S   |   S    |   M    | S     |
| HU3: Visualizar reseñas de producto  | L     | L      | M    | M     | L      | L     |
| HU4: Aplicar filtro por artista  | S     | M      | M    | S     | M      | M     |
| HU5: Búsquedas más recientes  | XS    | M      | L    | L     | L      | M     |
| HU6: Filtros por género musical   | S     | S      | S    | XS    | S      | S     |
| HU7: Filtrar por ventas   | L     | M      | M    | L     | M      | M     |
| HU8: Credenciales privadas   | XS    | S      | S    | XS    | L      | S     |
| HU9: Privacidad método de pago  | XL    | L      | L    | L     | XL     | L     |
| HU10: Crear cuenta  | S     | S      | S    | XS    | S      | S     |
| HU11: Editar datos personales  | M     | M      | M    | M     | M      | M     |
| HU12: Posibilidad de eliminar cuenta  | XS    | XS     | XS   | XS    | XS     | XS    |
| HU13: Asignar roles para controlar permisos  | XS    | XS     | S    | XS    | XS     | XS    |
| HU14: Géneros musicales al registrarte  | M     | M      | M    | M     | M      | M     |
| HU15: Visualizar perfil con información personalizada  | S     | S      | XS   | S     | S      | S     |
| HU16: Notificar al completar acción  | S     | S      | XS   | S     | S      | S     |
| HU17: Notificar al actualizar catálogo productos | **Descartado**      |  **Descartado**      | **Descartado**     | **Descartado**      | **Descartado**       |  **Descartado**     |
| HU18: Notificar promociones y descuentos  | S     | S      | XS    | M     | S      | S    |
| HU19: Notificar interacciones entre artistas y seguidores  | S     | L      | M    | M     | L      |  M     |
| HU20: Personalización de notificaciones  | M    | M     | S    | L    | M       |   M    |
| HU21: Historial y gestión de notificaciones  | S     | S      | M    | S     | S      |    S   |
| HU22: Reproducir canciones dentro de la aplicación  | M     | M      | M    | S     | L     |     M  |
| HU23: Acceder al perfil del artista desde canción/álbum  | M     | L      | L    | L     | L      |   L    |
| HU24: Añadir comentarios dentro de canción/álbum  | XS     | XS      | XS    | XS     | S      |   XS   |
| HU25: Interacción con el contenido sin interrupciones  | S      |  M      | S     | S      |  XS      | S      |
| HU26: Listar compras por filtros  | M      |  S     |  M    | M      |  L      | M     |
| HU27: Conocer estado de la compra  | S     | S      | S    | S     | S      |  S     |
| HU28: Visualizar información de la compra  | S     | S      | M    | S     | M      |  S     |
| HU29: Modificar información de compra  | M    | M     | L   | L    | S     |  M    |
| HU30: Borrar productos de la compra  | XS    | XS     | XS   | XS    | XS     |   XS  |


## Anexo: Leyenda del método de votación (T-shirts)
| Carta | Significado | Descripción |
|:-------:|:-------------:|:-------------:|
|**XS**| Muy baja complejidad | La tarea es sencilla, rápida de implementar y con poco riesgo. |
|**S**|Baja complejidad | La tarea requiere algo más de esfuerzo, pero sigue siendo manejable sin complicaciones. |
|**M**|Complejidad media | La tarea implica un esfuerzo notable, con cierta incertidumbre o dependencias. |
|**L**|Alta complejidad | La tarea requiere bastante trabajo, coordinación o puede tener riesgos importantes. |
|**XL**|Muy alta complejidad | La tarea es extensa, crítica o difícil de abordar sin dividirla en subtareas más pequeñas. |
|**?**|Incertidumbre|No se dispone de suficiente información para estimar la tarea. Es necesario aclarar requisitos o dependencias. |
 
 [<- Volver al índice](https://github.com/UniExtremadura/proyecto-gps-25-26-gc01/wiki/%C3%8Dndice-Primera-Entrega-GPS)
