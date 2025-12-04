## INTRODUCCIÓN
Para realizar el análisis de calidad sobre el código implementado en el repositorio orders-service del grupo GC01, se ha contado con el uso de la herramienta SonarCloud. Un servicio en la nube que proporciona **análisis automatizado** de código para detectar errores, vulnerabilidades de seguridad y problemas de calidad.  
Para la automatización del mismo en el repositorio de orders-service, se han seguido los pasos indicados en el tema 7. De esta manera, queda vinculado Sonar con el repositorio al que realizar el análisis de calidad de código.

### Comprobante de vinculación correcta
Dentro de SonarCloud, debe aparecer el repositorio que se ha elegido para el análisis, como se muestra en la siguiente foto:
<img width="968" height="78" alt="Captura de pantalla 2025-12-04 083543" src="https://github.com/user-attachments/assets/3c9671d9-025e-4b7e-a9d0-e05a2603a3dc" />  
En el repositorio donde se realizará el análisis, debe existir una **Build** exitosa en sus respectivas GitHub Actions, indicando la vinculación a la herramienta de forma exitosa:
<img width="1347" height="103" alt="Captura de pantalla 2025-12-04 083631" src="https://github.com/user-attachments/assets/382c98d7-674e-4dbe-a6c7-c9c21b7437d5" />

## ANÁLISIS INICIAL

A continuación, se muestra el análisis inicial donde se detecta la cantidad de incidencias registradas en el repositorio orders-service, divididas en dos catogorías:
* **Mantenibilidad**
* **Fiabilidad**  

| Fiabilidad | Mantenibilidad | Duplicaciones |
|:------------:|:----------------:|:---------------:|
| 8 | 67 | 7.7% |

<img width="1526" height="557" alt="Captura de pantalla 2025-12-04 084454" src="https://github.com/user-attachments/assets/6f43b6f4-f5c9-427a-a577-0c4b9a7f74d7" />

## RESOLUCIÓN DE INCIDENCIAS
El proceso que se ha utilizado para la resolución de incidencias ha sido el siguiente:
1. Elección de incidencias a resolver y que pertenecieran a una de las dos categorías mencionadas
2. Creación en el repositorio las ramas Develop | Mantainability | Reliability.
3. Resolución de incidencias en sus respectivas ramas.
4. Aplicar el proceso seguido en GPS para el correcto uso de GIT-FLOW.
5. Volcar todos los cambios de la rama Develop a la rama principal del repositorio, para que Sonar realice el análisis final.

### Configuración de IDE
Al trabajar en **Visual Studio Code** como principal editor de código, se ha configurado un **Plugin** en el mismo, relacionado con SonarCloud. Esta extensión ha sido muy útil para identificar las incidencias que Sonar detectó, de forma rápida y eficiente en los ficheros del proyecto. Además, te evitaba tener que tener abierta la página web de Sonar en el navegador, esto llegaba a ser un poco tedioso.

Se puede encontrar la extensión utilizada en la siguiente web: [SonarCloud Plugin](https://marketplace.visualstudio.com/items?itemName=SonarSource.sonarcloud)

### Primera incidencia a resolver
**Categoría de incidencia**: `Reliability` | `Medium`   
**Título de la incidencia**: Números en coma flotante no deben ser testeados por igualdad.  
**Descripción de la incidencia**:  
<img width="1483" height="687" alt="Captura de pantalla 2025-12-03 180730" src="https://github.com/user-attachments/assets/634bb829-9257-4287-b4a4-2b0842301fb4" />
**Resolución de la incidencia**:  
<img width="761" height="40" alt="Captura de pantalla 2025-12-03 181048" src="https://github.com/user-attachments/assets/7f468db2-4feb-489a-8485-dfd22a7b42b1" />

### Segunda incidencia a resolver
**Categoría de la incidencia**: `Maintainability` | `Medium`  
**Título de la incidencia**: Secciones de código no pueden estar comentadas  
**Descripción de la incidencia**:  
<img width="1461" height="617" alt="Captura de pantalla 2025-12-04 080016" src="https://github.com/user-attachments/assets/be15146d-a04e-4c47-8e55-c985a1d25ecf" />
**Resolución de la incidencia**:    
Se realizó la acción de eliminar el trozo de código comentado.

### Tercera incidencia a resolver
**Categoría de la incidencia**: `Maintainability` | `High`
**Título de la incidencia**: Cadenas no deben estar duplicadas  
**Descripción de la incidencia**:  
<img width="1429" height="499" alt="Captura de pantalla 2025-12-04 080148" src="https://github.com/user-attachments/assets/0797e3ed-4ebd-4560-aaad-64376291f13c" />
**Resolución de la incidencia**:  
Creación de variables globales que sustituirán las cadenas duplicadas.  
<img width="560" height="99" alt="Captura de pantalla 2025-12-04 081042" src="https://github.com/user-attachments/assets/8b2438fb-9eda-4417-803d-0933f41ebe51" />

### Cuarta incidencia a resolver  
**Categoría de la incidencia**: `Maintainability` | `Medium`  
**Título de la incidencia**: Preferencia al uso de objetos datetime  
**Descripción de la incidencia**:  
<img width="1394" height="474" alt="Captura de pantalla 2025-12-04 081255" src="https://github.com/user-attachments/assets/5b135504-b4ae-4afc-96eb-902a86e57422" />
**Resolución de la incidencia**:  
`created_at_str = datetime.now(timezone.utc)`

### Gráfico de registro de commits usando GIT-FLOW
<img width="1469" height="343" alt="Captura de pantalla 2025-12-04 091609" src="https://github.com/user-attachments/assets/55c0a877-dc64-4371-89a2-50f78371dcd6" />


## SALUD DEL PROYECTO 
Inicialmente, partíamos de una salud del proyecto bastante elevada y lineal, debido a que existían muchas incidencias y no se estaban solventando.  
Una vez se realizó el volcado de resolución de incidencias sobre la rama principal del repositorio, se lanzó nuevamente el análisis de Sonar, a través de la GitHub Action configurada:  
<img width="1358" height="190" alt="Captura de pantalla 2025-12-04 092001" src="https://github.com/user-attachments/assets/3ca85e6d-d9c6-4da6-bc45-5e654d9008f4" />

De esta manera, se sincronizaron los cambios que se realizaron en el proyecto con Sonar y mejoró la salud del proyecto:  
<img width="1436" height="670" alt="Captura de pantalla 2025-12-04 082257" src="https://github.com/user-attachments/assets/8061b318-40bd-451c-8bdf-cfc837013dc2" />

## ENLACES

* **Repositorio**: [FORK_undersounds_gps25-gc01_orders-service_SQ](https://github.com/Mendorr/FORK_undersounds_gps25-gc01_orders-service_SQ)
* **SonarCloud**: [Proyecto en Sonar](https://sonarcloud.io/project/overview?id=Mendorr_FORK_undersounds_gps25-gc01_orders-service_SQ)
