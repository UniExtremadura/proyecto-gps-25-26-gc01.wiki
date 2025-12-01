

<h3>INTRODUCCIÓN</h3>

Para realizar el análisis de calidad se conectaron GitHub y SonarCloud siguiendo los pasos ya citados en el tema 7 de la asignatura. Los análisis de SonarCloud consisten en análisis estático de código, por tanto, detectan una serie de incidencias a solventar sin necesidad de ejecutar el proyecto.


<h3>ANÁLISIS INICIAL</h3>
A continuación, se muestran el análisis inicial donde se detecta la cantidad de incidencias registradas en el repositorio de user-service, siendo la gran mayoría relacionada con el mantenimiento, pero no por ello importantes, las dos relacionadas con la seguridad.
<img width="724" height="327" alt="image" src="https://github.com/user-attachments/assets/76e97b69-a325-41ce-a9f4-b66363036a69" />
<img width="808" height="422" alt="image" src="https://github.com/user-attachments/assets/2d0e94b7-384e-47ff-943a-923136b3d26f" />


<h3>RESOLVIENDO INCIDENCIAS</h3>
Una vez realizado el análisis inicial se procede a solventar, en medida de lo posible, las incidencias que fueron detectadas. Para ello se han ido implementando los cambios de forma manual en GitHub. Dado que están conectados GitHub y SonarCloud, cada commit realizado será procedido por un nuevo análisis estático de calidad del código (es importante decir también que hay ciertos cambios que de hacerse pueden provocar que el análisis de SonarCloud falle, es importante tener también eso en cuenta).

<h4>Incidencias de seguridad</h4>

<img width="307" height="527" alt="image" src="https://github.com/user-attachments/assets/edd823ea-bf04-40bb-b3ff-1778fc2e1044" />
<img width="1215" height="592" alt="image" src="https://github.com/user-attachments/assets/0f3ee2cc-5a76-4c4b-87d7-0d25c7418a9e" />

Son las más graves de todas las registradas, puesto que tienen una categoría bloqueante. De no haberse resuelto, dichas incidencias podrían dejar el código vulnerable a ataques tales como inyecciones SQL. Ambas incidencias de seguridad fueron resueltas modificando radicalmente la clase IdentityClient.kt de tal modo que la propiedad serviceToken utiliza el bloque 'lazy'. También la función getServiceToken() tuvo que ser renombrada para que el análisis de código funcionase (el primer commit falló).

<img width="332" height="134" alt="image" src="https://github.com/user-attachments/assets/e3686b9f-c544-454a-a095-9297d9007392" />
<img width="715" height="363" alt="image" src="https://github.com/user-attachments/assets/57ad4dd8-858b-494b-ba61-a38cc64fd78d" />


<h3>ENLACES</h3>

* Repositorio: https://github.com/UniExtremadura/FORK_undersounds_gps25-gc01_user-service/actions

* SonarCloud: https://sonarcloud.io/project/overview?id=UniExtremadura_FORK_undersounds_gps25-gc01_user-service