# Breve introducción
En esta sección de la documentación se muestra, de forma visual y mediante grafos de acciones, la forma de trabajo que ha seguido cada integrante del equipo.
En estos grafos pueden observarse los distintos __commits__ en ramas, las bifurcaciones, confirmaciones y __merges__ que se han realizado en cada uno de los repositorios definidos por el grupo.  

Existe una diferencia notable entre el grafo correspondiente al **servicio de usuarios** y los demás, especialmente por su mayor anchura. Esto se debe a una interpretación incorrecta del flujo de trabajo por parte de la mayoría del equipo.  
Inicialmente se decidió que, al comenzar un nuevo sprint, cada rama asociada a una historia de usuario se crearía el mismo día en que fuese a desarrollarse. Antes de pasar a la siguiente historia, se realizaría un __merge__ **no fast-forward** hacia la rama **develop**, con el fin de que la siguiente rama partiera del contenido actualizado. Sin embargo, esta práctica evitaba el merge en dos pasos, que era el procedimiento esperado.  

La persona encargada del microservicio de usuarios sí aplicó correctamente el flujo de trabajo según las indicaciones del profesorado, motivo por el cual su grafo difiere del resto.  

Aun así, puede verificarse que todos los microservicios cumplen con el requisito obligatorio de realizar __merges__ **no fast-forward**.  

> No se incluye en los grafos el __merge__ **no fast-forward** de la rama **develop** con la rama **main** puesto que al disponer de más tiempo para la implementación de ASEE, este proceso se realizará pasada la fecha límite de la entrega de **GPS**.  
Asimismo, no se incluye el grafo resultante del repositorio de **Frontend**, puesto que se va a realizar una vez se complete la entrega de GPS

## Servicio de compras(órdenes)
Servicio encargado de la gestión de compras.
<img width="1454" height="898" alt="image" src="https://github.com/user-attachments/assets/4b0e878e-8f12-4294-b6c3-f7e4e17146e9" />

<h3>Servicio de pagos</h3>
Servicio encargado de la gestión de pagos
<img width="1468" height="602" alt="image" src="https://github.com/user-attachments/assets/396ebeeb-46fa-4cb5-9d33-49b0a828fee2" />

## Servicio de usuarios
Encargado de la gestión de usuarios
<img width="911" height="892" alt="image" src="https://github.com/user-attachments/assets/58d72f8b-7f4f-4d90-85c1-1bf0f2564635" />

## Servicio de notificaciones
<img width="988" height="298" alt="image" src="https://github.com/user-attachments/assets/9feea078-a259-49e1-8944-6f0952bbf0de" />

## Servicio de contenido
<img width="712" height="910" alt="image" src="https://github.com/user-attachments/assets/0ecdac55-3c6e-4d7d-9b34-76536008604a" />

[Volver al proceso de desarrollo](https://github.com/UniExtremadura/proyecto-gps-25-26-gc01/wiki/Proceso-de-desarrollo)