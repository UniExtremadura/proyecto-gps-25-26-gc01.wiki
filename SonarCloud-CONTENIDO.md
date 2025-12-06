# Análisis de calidad del **Servicio de Contenidos**
Una vez finalizada la fase inicial de desarrollo se procede a analizar con SonarCloud la calidad general del servicio de contenidos. Para ello una vez cargado el repositorio se ejecuta un análisis desde la rama principal. 
## Análisis inicial
<img width="1138" height="213" alt="image" src="https://github.com/user-attachments/assets/6a099a0b-5aa2-4764-aa27-afac5efa9df9" />

***

Las incidencias encontradas tienen que ver con problemas de **Mantenibilida**, ordenados de más grave a menos son concretamente los siguientes: 

**1. Completar tarea TODO**

<img width="1126" height="144" alt="image" src="https://github.com/user-attachments/assets/0a2ff5b0-eef7-45fa-8a5b-41af28d115cb" />
<img width="1126" height="395" alt="image" src="https://github.com/user-attachments/assets/55e4e7c3-8344-4f8f-b3cf-17408e9a10bd" />


Este método en la comunicación con el servicio de usuarios **no se ha implementado** y es URGENTE resolver el problema. 

**2. Comprobaciones en servicio de canciones**

<img width="1121" height="165" alt="image" src="https://github.com/user-attachments/assets/b5c24f0b-dac4-4a33-bf6a-8a4eca553fec" />
 
<img width="991" height="378" alt="image" src="https://github.com/user-attachments/assets/b69be34d-17f7-428b-a24a-30e4a17bacbd" />

Esta comprobación debería ser simplificada de una manera más idiomatica. Kotlin ofrece funciones como require() que pueden ser más apropiadas para este tipo de comprobaciones pre ejecución.

**3. Comprobación duplicada**

<img width="1128" height="148" alt="image" src="https://github.com/user-attachments/assets/fa54d17f-996a-4b12-b21e-fe19dae152b0" />

<img width="1111" height="339" alt="image" src="https://github.com/user-attachments/assets/1c4f99d6-4211-4c3c-ae47-42fff8f90e5c" />

En el servicio de canciones la comprobación del precio está duplicada. El método de actualización elimina la preview si la canción se vuelve gratuita, la segunda comprobación debe ser **if(song.price == 0f)**, además se debe añadir una excepción para cuando el precio sea negativo (Aunque el servicio sea inyectado con objetos previamente validados con Spring Validate y anotaciones de DTOs)

**4. Líneas sin uso**

<img width="1127" height="430" alt="image" src="https://github.com/user-attachments/assets/95737d91-a32b-433f-a1a2-6308cec29dd7" />

Estas últimas incidencias tienen que ver con importanciones sin uso. Se trata de un problema menor. 

***
# Resoluciones

Primero se van a resolver los problemas 2, 3 y 4 puesto que son incidencias fácilmente solventables. Para ello 