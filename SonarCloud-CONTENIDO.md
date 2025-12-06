# Análisis de calidad del **Servicio de Contenidos**
Una vez finalizada la fase inicial de desarrollo se procede a analizar con SonarCloud la calidad general del servicio de contenidos. Para ello una vez cargado el repositorio se ejecuta un análisis desde la rama principal. 
## Análisis inicial
<img width="1138" height="213" alt="image" src="https://github.com/user-attachments/assets/6a099a0b-5aa2-4764-aa27-afac5efa9df9" />

En el primer análisis no resaltan muchas incidencias, para mejorar la comprobación se realiza un segundo análisis desde el propio IDE de Intellij y se muestran las siguientes: 

<img width="907" height="326" alt="image" src="https://github.com/user-attachments/assets/b9c00eb2-4644-4cf6-911e-d90f8ab5a0a5" />

***

Las incidencias encontradas tienen que ver con problemas de **Mantenibilida**, haciendo un total de 18 incidencias. Ordenadass de más grave a menos son concretamente los siguientes: 

**1. Comprobación duplicada**

<img width="1128" height="148" alt="image" src="https://github.com/user-attachments/assets/fa54d17f-996a-4b12-b21e-fe19dae152b0" />

<img width="1111" height="339" alt="image" src="https://github.com/user-attachments/assets/1c4f99d6-4211-4c3c-ae47-42fff8f90e5c" />

En el servicio de canciones la comprobación del precio está duplicada. El método de actualización elimina la preview si la canción se vuelve gratuita, la segunda comprobación debe ser **if(song.price == 0f)**, además se debe añadir una excepción para cuando el precio sea negativo (Aunque el servicio sea inyectado con objetos previamente validados con Spring Validate y anotaciones de DTOs)

**2. Comprobaciones en servicio de canciones**

<img width="1121" height="165" alt="image" src="https://github.com/user-attachments/assets/b5c24f0b-dac4-4a33-bf6a-8a4eca553fec" />
 
<img width="991" height="378" alt="image" src="https://github.com/user-attachments/assets/b69be34d-17f7-428b-a24a-30e4a17bacbd" />

Esta comprobación debería ser simplificada de una manera más idiomatica. Kotlin ofrece funciones como require() que pueden ser más apropiadas para este tipo de comprobaciones pre ejecución.

**3. Líneas sin uso**

<img width="1127" height="430" alt="image" src="https://github.com/user-attachments/assets/95737d91-a32b-433f-a1a2-6308cec29dd7" />

Estas últimas incidencias tienen que ver con importanciones sin uso. Se trata de un problema menor. 

**4. Indexación con Kotlin**

El servicio de canciones utiliza filtros programáticos con la API de org.springframework.data.jpa.domain.Specification. SonarCloud recomineda utilizar el método de indexación con estructuras de datos.<br>

Se pide pasar de esto: 

<img width="892" height="170" alt="image" src="https://github.com/user-attachments/assets/56d37e7f-c68b-42b9-bcbf-087f763a1c6f" />

A esto: 

<img width="895" height="220" alt="image" src="https://github.com/user-attachments/assets/a3db3aa7-1f8e-4ee5-b78d-f1f492b3313b" />

Este problema afecta a **12 incidencias en total**. 

**5. Dependencias desorganizadas**

Problemas con el orden y jerarquía de las dependencias. Problema menor fácilmente solucionable. 

**6. Completar tarea TODO**

<img width="1126" height="144" alt="image" src="https://github.com/user-attachments/assets/0a2ff5b0-eef7-45fa-8a5b-41af28d115cb" />
<img width="1126" height="395" alt="image" src="https://github.com/user-attachments/assets/55e4e7c3-8344-4f8f-b3cf-17408e9a10bd" />

**ESTA INCIDENCIA NO SE PUEDE RESOLVER.** La lógica subyacente de comunicación no se puede implementar todavía. El servicio de compras no dispone de endpoints apropiados para esta consulta en la versión actual debido a limitaciones de tiempo.

***
# Resoluciones

Para continuar con las soluciones primero se va a instalar la extensión **SonarQube for IDE en IntelliJ**: 

<img width="953" height="225" alt="image" src="https://github.com/user-attachments/assets/158ed908-9722-46fc-9cd4-9ee94b473886" />

A continuación se procede a enlazar el proyecto con el IDE haciendo uso del token privado. 

## Solución problema 1
En la misma rama se procede a solucionar el problema 1 con el servicio de canciones

<img width="1090" height="406" alt="image" src="https://github.com/user-attachments/assets/fa2b9375-656e-4062-9744-955064ad408b" />

Seguidamente se hace commit del fix. 

<img width="1001" height="143" alt="image" src="https://github.com/user-attachments/assets/4b80e92e-7afa-481a-a5ef-76c7782e2089" />

## Solución problema 2

De la misma forma se soluciona la incidencia con la comprobación compleja de la entidad Song.

<img width="1108" height="189" alt="image" src="https://github.com/user-attachments/assets/2142a2b4-243e-46b5-a546-51b1680cc1ce" />

Ahora la comprobación es más idiomatica. Seguidamente se hace commit: 

<img width="1002" height="132" alt="image" src="https://github.com/user-attachments/assets/0a1cdd40-5811-4ae3-84b6-528321b49a74" />

## Solución problema 3
<img width="1275" height="753" alt="image" src="https://github.com/user-attachments/assets/88d3be43-4173-4924-a1d5-58ca8a4060e7" />

En la imágen se pueden apreciar los imports inútiles, se eliminan y se hace un commit desde la rama /develop/maintanability

<img width="997" height="161" alt="image" src="https://github.com/user-attachments/assets/0b36b85f-7c7b-4433-82ca-176688c95485" />

## Solución problema 4 

Se cambia el método get() por indexación en todos los métodos y se hace commit. En total afectará a 3 archivos.

## Solución problema 5

Se cambia el orden de las dependencias y se hace commit. 

<img width="1000" height="101" alt="image" src="https://github.com/user-attachments/assets/44808ed0-efc2-4db6-bbdf-7c76052440bc" />
 

***
# Último análisis

Antes de aplicar los cambios a la rama **master** se realiza un tercer análisis sobre el repositorio.

<img width="930" height="282" alt="image" src="https://github.com/user-attachments/assets/b582d643-a504-4e47-aab4-0cc45ad30952" />

Con los cambios ejecutados solo queda implementar la función del cliente de compras.

## Merge de los cambios

Primero a la rama /develop

<img width="1798" height="375" alt="image" src="https://github.com/user-attachments/assets/70b8a7c4-15bb-4802-baed-18d877a5e6e4" />

A continuación /develop a /master

<img width="1436" height="269" alt="image" src="https://github.com/user-attachments/assets/d0a76dcd-b73f-4dac-8e7f-b23c3e10c178" />

<img width="993" height="214" alt="image" src="https://github.com/user-attachments/assets/b22db678-ab1e-406d-a985-3f69d4a5662c" />

## Análisis final de la rama master

<img width="1017" height="752" alt="image" src="https://github.com/user-attachments/assets/589d108d-e156-4672-8579-017297a12d9f" />

Finalmente solo queda 1 issue que aún no se puede resolver: 

<img width="1644" height="569" alt="image" src="https://github.com/user-attachments/assets/c5e095c9-37ae-4287-b6d3-3fbe65688b60" />
