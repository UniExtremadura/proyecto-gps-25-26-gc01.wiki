

## INTRODUCCIÓN

Para evaluar la calidad del código desarrollado en el repositorio notifications-service del grupo GC01, se ha utilizado la plataforma SonarCloud. Este servicio en la nube ofrece revisiones automáticas del código con el objetivo de identificar fallos, riesgos de seguridad y aspectos que puedan afectar a la calidad del proyecto.
Para integrar este análisis continuo en el repositorio de notifications-service, se siguieron las indicaciones del tema 7, lo que permitió conectar SonarCloud con el proyecto y habilitar la ejecución automática de los controles de calidad.

## ANÁLISIS INICIAL
Tras el análisis inicial, se detectan la cantidad de incidencias registradas en el repositorio de notifications-service. La mayoría de las issues están relacionadas con el mantenimiento:

<img width="1382" height="222" alt="Captura de pantalla 2025-12-05 164849" src="https://github.com/user-attachments/assets/13a73cde-3ed5-4ae9-b57f-c0ded7fd2b3d" />


## RESOLVIENDO INCIDENCIAS
Tras el análisis inicial se empiezan a resolver las distintas incidencias encontradas en el código

<img width="1600" height="844" alt="Captura de pantalla 2025-12-05 165029" src="https://github.com/user-attachments/assets/3e665dc3-6b9b-4a4b-ac53-bd91963560cd" />

# Incidencias del controller
<img width="389" height="745" alt="Captura de pantalla 2025-12-05 165728" src="https://github.com/user-attachments/assets/c4447b3f-d4b4-4a68-a9fd-7ef1ce8bce5d" /><img width="1128" height="444" alt="Captura de pantalla 2025-12-05 165749" src="https://github.com/user-attachments/assets/56f96327-ead3-4b76-aba5-42f4339b8644" />

Hay dos incidencias principales relacionadas con el controller Notifications.js. En este caso, tenemos variables declaradas como var cuando estas nunca más van a ser cambiadas, además los errores captados con catch tienen el nombre de response cuando por convenio suele ser error_.
<img width="940" height="268" alt="Captura de pantalla 2025-12-05 165803" src="https://github.com/user-attachments/assets/8699704a-ae90-498c-9f72-40092131fd61" />


# Incidencias de imports
Pasa múltiples veces a lo largo del proyecto que se usan imports al principio de archivos que después no son utilizados. Se han eliminado varios de estos para reducir el número de issues:

<img width="1184" height="651" alt="Captura de pantalla 2025-12-05 171422" src="https://github.com/user-attachments/assets/9adf64b7-89ae-4bda-b281-e00cc311e824" />
<img width="1154" height="287" alt="Captura de pantalla 2025-12-05 171450" src="https://github.com/user-attachments/assets/62baaf3c-552b-40ae-b518-d43d0abfa740" />


# Incidencias de readonly
<img width="976" height="336" alt="Captura de pantalla 2025-12-05 172031" src="https://github.com/user-attachments/assets/a21b0dfc-e9dd-4831-aa7d-c454fb82bea0" />

Ocurre numerosamente durante el proyecto, especialmente en los métodos relacionados con la autentificación de keycloak, que algunas variables privadas son declaradas como tal, pero después no se les reasigna ningún valor. Por lo que lo mejor sería que estas estuviesen marcadas como readonly
<img width="352" height="99" alt="Captura de pantalla 2025-12-05 172249" src="https://github.com/user-attachments/assets/85583cce-17fc-4c10-8873-b6c91a26daf6" />

# Incidencias de IFs
Ocurre en el writer.js que hay una sucesión de IFs y elses pero hay una anidación excesiva e innecesaria. Por ejemplo, se comprueban si dos condiciones son correctas para cambiar una variable (if (A & B) atributo=true) y seguidamente, hay otro if que comprueba únicamente una de las condiciones para cambiar la misma variable al mismo valor (if (A) atributo=true).

<img width="1024" height="306" alt="Captura de pantalla 2025-12-05 173334" src="https://github.com/user-attachments/assets/b2c3c1b4-5dcb-4cbb-be25-6487c7143473" />
<img width="433" height="101" alt="Captura de pantalla 2025-12-05 173347" src="https://github.com/user-attachments/assets/f95e19e9-8689-459f-aaba-fc8c8aeb3764" />

## SALUD DEL PROYECTO

Por último, un registro de los distintos commits hechos tras la resolución de cada una de las incidencias.
<img width="1109" height="485" alt="Captura de pantalla 2025-12-05 181502" src="https://github.com/user-attachments/assets/a0f7a563-98b2-481e-8230-7d6a4343a966" />

Y un gráfico que nos muestra como el número de incidencias desciende desde 25 inicialmente, hasta 16:
<img width="1140" height="663" alt="Captura de pantalla 2025-12-05 174034" src="https://github.com/user-attachments/assets/f45f20ab-c8d1-47d8-83dd-b38abfe6b096" />



<h3>ENLACES</h3>

* Repositorio: https://github.com/Joel-Estrella/undersounds_gps25-gc01_Fork_notifications-service.git

* SonarCloud: https://sonarcloud.io/project/overview?id=Joel-Estrella_undersounds_gps25-gc01_Fork_notifications-service