

<h3>INTRODUCCIÓN</h3>

Para realizar el análisis de calidad se conectaron GitHub y SonarCloud siguiendo los pasos ya citados en el tema 7 de la asignatura. Los análisis de SonarCloud consisten en análisis estático de código, por tanto, detectan una serie de incidencias a solventar sin necesidad de ejecutar el proyecto.


<h3>ANÁLISIS INICIAL</h3>
A continuación, se muestran el análisis inicial donde se detecta la cantidad de incidencias registradas en el repositorio de user-service, siendo la gran mayoría relacionada con el mantenimiento, pero no por ello importantes, las dos relacionadas con la seguridad.

<img width="543" height="246" alt="image" src="https://github.com/user-attachments/assets/76e97b69-a325-41ce-a9f4-b66363036a69" /> <img width="606" height="331" alt="image" src="https://github.com/user-attachments/assets/2d0e94b7-384e-47ff-943a-923136b3d26f" />


<h3>RESOLVIENDO INCIDENCIAS</h3>
Una vez realizado el análisis inicial se procede a solventar, en medida de lo posible, las incidencias que fueron detectadas. Para ello se han ido implementando los cambios de forma manual en GitHub. Dado que están conectados GitHub y SonarCloud, cada commit realizado será procedido por un nuevo análisis estático de calidad del código (es importante decir también que hay ciertos cambios que de hacerse pueden provocar que el análisis de SonarCloud falle, es importante tener también eso en cuenta).

<h4>Incidencias de seguridad</h4>

<img width="307" height="527" alt="image" src="https://github.com/user-attachments/assets/edd823ea-bf04-40bb-b3ff-1778fc2e1044" /> <img width="900" height="444" alt="image" src="https://github.com/user-attachments/assets/0f3ee2cc-5a76-4c4b-87d7-0d25c7418a9e" />

Son las más graves de todas las registradas, puesto que tienen una categoría bloqueante. De no haberse resuelto, dichas incidencias podrían dejar el código vulnerable a ataques tales como inyecciones SQL. Ambas incidencias de seguridad fueron resueltas modificando radicalmente la clase IdentityClient.kt de tal modo que la propiedad serviceToken utiliza el bloque 'lazy'. También la función getServiceToken() tuvo que ser renombrada para que el análisis de código funcionase (el primer commit falló).

<img width="332" height="134" alt="image" src="https://github.com/user-attachments/assets/e3686b9f-c544-454a-a095-9297d9007392" />
<img width="715" height="363" alt="image" src="https://github.com/user-attachments/assets/57ad4dd8-858b-494b-ba61-a38cc64fd78d" />

<h4>Incidencias de mantenimiento</h4>
Por lo general, estas incidencias no suponen grandes problemas, puesto que la gran mayoría están relacionadas con la legibilidad del código. Se verá como se irán resolviendo cada una:

En el build.gradle.kt se han detectado varias incidencias de categoría media, una relacionada por la forma en la que se presentan las dependencias y otra por los números de versiones de algunas en concreto.

<img width="701" height="650" alt="image" src="https://github.com/user-attachments/assets/062e2ee1-d256-49d5-9a54-9615c6eda1c9" />
<img width="1001" height="401" alt="image" src="https://github.com/user-attachments/assets/bc52d15d-f39a-406f-ab01-8b49f76d5cb6" />

Este tipo de incidencias han sido de las más persistentes y más difíciles de resolver. Para las relacionadas con el número de versión se han eliminado los números para algunas (las que son gestionadas desde SpringBoot) pero ha sido necesario crear variables relacionadas con las versiones. Para las incidencias relacionadas con la agrupación de dependencias, se ha modificado la sección entera hasta llegar a un punto donde dichas incidencias desaparecieron. Así quedo el build.gradle.kt luego de que todas esas incidencias hayan sido resueltas:

VARIABLES PARA LOS NÚMEROS DE VERSIÓN:

`val springdocVersion by extra("2.8.13")`

`val springCloudVersion by extra("2025.0.0")`

`val commonsIoVersion by extra("2.14.0")`


SECCIÓN DE DEPENDENCIAS:

dependencies {

    // ----------------------------------------------------
    // 1. DEPENDENCIAS DE IMPLEMENTACIÓN (COMPILACIÓN Y TIEMPO DE EJECUCIÓN)
    // ----------------------------------------------------
    
    // Spring Boot Starters (Funcionalidad principal)
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")
    implementation("org.springframework.boot:spring-boot-starter-oauth2-resource-server")
    implementation("org.springframework.boot:spring-boot-starter-security")
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-validation")
    implementation("org.springframework.boot:spring-boot-starter-webflux")
    
    // Spring Cloud (Descubrimiento de servicios)
    implementation("org.springframework.cloud:spring-cloud-starter-netflix-eureka-client")
    
    // Others (Kotlin, Documentación, Utilidades)
    implementation("com.fasterxml.jackson.module:jackson-module-kotlin")
    implementation("org.jetbrains.kotlin:kotlin-reflect")
    implementation("org.springdoc:springdoc-openapi-starter-webmvc-ui:$springdocVersion")
    implementation("org.slf4j:slf4j-api")
    implementation("commons-io:commons-io:$commonsIoVersion")

    // ----------------------------------------------------
    // 2. DEPENDENCIAS DE TIEMPO DE EJECUCIÓN (runtimeOnly)
    // ----------------------------------------------------

    // Database Driver
    runtimeOnly("com.mysql:mysql-connector-j")
    
    // Logging Implementation
    runtimeOnly("ch.qos.logback:logback-classic") 

    // ----------------------------------------------------
    // 3. DEPENDENCIAS DE DESARROLLO (developmentOnly)
    // ----------------------------------------------------
    
    developmentOnly("org.springframework.boot:spring-boot-devtools")
    
    // ----------------------------------------------------
    // 4. DEPENDENCIAS DE PRUEBAS (Testing)
    // ----------------------------------------------------

    testImplementation("org.springframework.boot:spring-boot-starter-test")
    testImplementation("org.jetbrains.kotlin:kotlin-test-junit5")
    testImplementation("org.springframework.security:spring-security-test")
    
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}















<h3>ENLACES</h3>

* Repositorio: https://github.com/UniExtremadura/FORK_undersounds_gps25-gc01_user-service/actions

* SonarCloud: https://sonarcloud.io/project/overview?id=UniExtremadura_FORK_undersounds_gps25-gc01_user-service