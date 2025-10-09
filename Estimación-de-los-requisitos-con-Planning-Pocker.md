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
| 1   | M - Perfeccionismo en el frontend. No es trivial     |  S     |  M    |  S     |  S     |  S     |
| 2   | S     | M - Profundización con pasarela     |   S   |   S    |   M    | S     |
| 3   | L     | L      | M    | M     | L      | L     |
| 4   | S     | S      | S    | S     | S      | S     |
| 5   | S     | M      | M    | S     | M      | M     |
| 6   | XS    | M      | L    | L     | L      | M     |
| 7   | S     | S      | S    | XS    | S      | S     |
| 8   | L     | M      | M    | L     | M      | M     |
| 9   | XS    | S      | S    | XS    | L      | S     |
| 10  | XL    | L      | L    | L     | XL     | L     |
| 11  | S     | S      | S    | XS    | S      | S     |
| 12  | M     | M      | M    | M     | M      | M     |
| 13  | XS    | XS     | XS   | XS    | XS     | XS    |
| 14  | XS    | XS     | S    | XS    | XS     | XS    |
| 15  | M     | M      | M    | M     | M      | M     |
| 16  | S     | S      | XS   | S     | S      | S     |
| 17  | S     | S      | XS   | S     | S      | S     |
| 18  | **Descartado**      |  **Descartado**      | **Descartado**     | **Descartado**      | **Descartado**       |  **Descartado**     |
| 19  | M     | M      | L    | M     | M      | M     |
| 20  | L     | L      | L    | L     | L      |  L     |
| 21  | XS    | XS     | S    | XS    | XS       |   XS    |
| 22  | S     | S      | M    | S     | S      |    S   |
| 23  | S     | S      | M    | S     | XS     |     S  |
| 24  | M     | L      | L    | L     | L      |   L    |
| 25  | M     | L      | L    | L     | L      |   L   |
| 26  | **Descartado**      |  **Descartado**      | **Descartado**     | **Descartado**      |  **Descartado**      | **Descartado**      |
| 27  | **Descartado**      |  **Descartado**      |  **Descartado**    | **Descartado**      |  **Descartado**      | **Descartado**      |
| 28  | S     | S      | S    | S     | S      |  S     |
| 29  | S     | S      | M    | S     | M      |  S     |
| 30  | XS    | XS     | XS   | XS    | XS     |  XS    |
| 31  | XS    | XS     | XS   | XS    | XS     |   XS  |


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
