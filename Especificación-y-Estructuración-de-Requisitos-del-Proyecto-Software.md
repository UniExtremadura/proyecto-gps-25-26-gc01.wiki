# Introducción a los Requisitos

### ¿Qué se entiende por requisitos en este proyecto? 
Los requisitos de este proyecto se conciben como las condiciones o capacidades necesarias que debe cumplir el producto desarrollado al cliente y las partes interesadas.

Cabe destacar la distinción entre necesidades del usuario (que se deben cumplir en la mayoría de los casos, sino en todos) y los requisitos funcionales y no funcionales.
Estos últimos están más ligados al funcionamiento general del producto, las acciones correctas que se realizan sobre el mismo y aspectos relacionados con necesidades que el cliente no solicita directamente, pero que el ingeniero debe prever para cumplir necesidades de calidad de producto (tolerancia a errores, seguridad, escalabilidad, etc.).

Se debe medir el grado abstracción que tiene cada uno de los requisitos obtenidos por el cliente y los interesados, a esto se le llama **granularidad**.
Podemos pensar en tres categorías en las que medir la abstracción de los requisitos y que tomaremos como punto clave en la definición de requisitos:
* **Requisitos épicos**: Alto nivel, amplios, poco detallados.
* **Historias de usuario / casos de uso**: Más concretos, derivan de los épicos.
* **Tareas / criterios de aceptación**: Nivel más bajo, fácilmente verificables.


[<- Volver al índice](https://github.com/UniExtremadura/proyecto-gps-25-26-gc01/wiki/%C3%8Dndice-Primera-Entrega-GPS)


# Definición de Requisitos

A continuación se realizará un mapeo de **requisitos épicos** con su respectiva **historia/s de usuario**:

| Necesidad (Requisito Épico) | Historias de usuario asociadas |
|-----------------------------|--------------------------------|
| RE1: El sistema debe permitir pagar en la tienda<br>| - HU1: Como usuario, me gustaría poder visualizar el contenido a comprar<br>- HU2: Como usuario, quiero ver los métodos de pago<br>- HU3: Como usuario, quiero ver reseñas de otros usuarios |
| RE2: El sistema debe permitir buscar contenido | _- HU4: Como usuario, quiero aplicar filtros por artista<br>- HU5: Como usuario quiero acceder a búsquedas más recientes<br>- HU6: Como usuario, me gustaría poder aplicar filtros por géneros musicales<br>- HU7: Como usuario, me gustaría acceder a búsquedas en base a ventas_ |
| RE3: El sistema debe ser seguro | _- HU8: Como usuario, me gustaría que mis credenciales no sean públicas<br>- HU9: Como usuario, me gustaría que no se filtrara información de mi método de pago aplicado<br>- HU31: Como usuario, me gustaría experimentar una experiencia fluida sin errores y fiable_ |
| RE4: El sistema debe gestionar usuarios | _- HU10: Como usuario, quiero poder crear mi cuenta en la aplicación<br>- HU11: Como usuario, quiero poder editar mis datos personales<br>- HU12: Como usuario, quiero poder eliminar mi cuenta si lo deseo<br>- HU13: Como administrador, quiero asignar roles para controlar permisos<br>- HU14: Como usuario, quiero establecer mis géneros musicales favoritos al registrarme<br>- HU15: Como usuario, quiero visualizar mi perfil con mi información personalizada_ |
| RE5: El sistema debe gestionar notificaciones | _- HU16: Como usuario, quiero recibir notificaciones al completar una acción (comprar, amigos, novedades, etc.)<br>- HU17: Como usuario, quiero recibir notificaciones cuando se actualice el catálogo de productos<br>- HU18: Como usuario, quiero recibir notificaciones de promociones o descuentos a aplicar<br>- HU19: Como usuario, quiero que se notifique la interacción entre artistas y seguidores<br>- HU20: Como usuario, quiero poder personalizar qué tipos de notificaciones recibir y por qué canal<br>- HU21: Como usuario, quiero poder visualizar el historial de mis notificaciones dentro de la aplicación_ |
| RE6: El sistema debe permitir reproducir contenido musical | _- HU22: Como usuario, quiero reproducir canciones dentro de la aplicación<br>- HU23: Como usuario, quiero acceder al perfil del artista desde una canción o álbum<br>- HU24: Como usuario, quiero dejar comentarios dentro de una canción o álbum<br>- HU25: Como usuario, quiero interactuar con el contenido sin interrupciones_ |
| RE7: El sistema debe gestionar compras y consultar pagos | _- HU26: Como usuario, quiero listar las compras realizadas aplicando filtros<br>- HU27: Como usuario, quiero conocer el estado en el que se encuentra mi compra<br>- HU28: Como usuario, quiero obtener información de la compra realizada<br>- HU29: Como usuario, quiero poder modificar información de una compra pendiente<br>- HU30: Como usuario, quiero poder añadir o borrar uno o varios productos a la compra<br>- HU31: Como artista (o administrador), quiero poder consultar un listado de todos los pagos asociados a un artista específico.<br>- HU32: Como artista (o administrador), quiero poder consultar un listado ordenado de los pagos asociados a un artista específico._ |

Seguidamente, se procede a mapear cada **historia de usuario** con su respectivo **criterio de aceptación** e **importacia**:
| Historia de Usuario | Criterio de Aceptación | Importancia |
|---------------------|------------------------|-------------|
| HU1: Visualizar contenido de compra | - CA01: El catálogo se muestra como una cuafrícula de tarjetas, con al menos una imagen, título y género.<br>- CA02:La cuadrícula es responsive y se adapta automáticamente al tamaño de la pantalla (1 columna en móvil, 4 en portátil)<br>- CA03: Al hacer schroll vertical, se carga más contenido de forma automática o paginada<br>- CA04: Si hay mucho contenido, se muestra un botón "Ver menos" para simplificar la vista<br>- CA05: Si no hay conexión a internet o falla la carga, se muestra un mensaje de error claro<br>- CA06: Si no hay contenido disponible (busqueda sin resultados), se muestra un mensaje amigable y una sugerencia para volver al catálogo general.| Media - Alta |
| HU2: Visualizar métodos de pago | - CA01: En el proceso de confirmación de compra, se muestran los métodos de pago disponibles (Crédito, Paypal)<br>- CA02: La integración con las APIs de pago (PayPal) es funcional y segura<br>- CA03: El flujo de pago se completa sin errores<br>- CA04: Se realizan pruebas con tarjetas de prueba de las APIs para simular pagos exitosos, fallidos y seguros.| Media - Alta |
| HU3: Visualizar reseñas de producto | - CA01: Insertar nuevo atributo a la tabla de productos con una lista de reseñas asociada a cada tupla<br>- CA02: Botón para añadir reseñas de un producto<br>- CA03: Mostrar las reseñas de un producto al clickarle para ver más detalles sobre él | Media - Baja |
| HU4: Aplicar filtro por artista | - CA01: Elección en el apartado de **Buscar** para "filtrar por artista"<br>- CA02: Mostrar en el input de **Buscar** los nombres de todos los artistas registrados en la aplicación para mayor accesibilidad | Media - Baja |
| HU5: Búsquedas más recientes | - CA01: Botón cerca del apartado de **Buscar** que indique "Más recientes"<br>- CA02: Guardar en las tuplas de la tabla de Usuarios el atributo **recientes** donde almacenar las busquedas recientes y se haga reset al cerrar la aplicación | Baja |
| HU6: Filtros por género musical | - CA01: Elección en el apartado de **Buscar** para "filtrar por género"<br>- CA02: Mostrar en el input de **Buscar** los nombre de todos los géneros registrados en la aplicación<br>- CA03: Posibilidad de aplicar más de un filtro por género | Media - Baja |
| HU7: Filtrar por ventas | - CA01: Elección en el apartado de **Buscar** para "filtrar por ventas"<br>- CA02: Crear checkbox para filtrar por "mas vendidos", "menos vendidos", "rango de precios" | Media - Baja |
| HU8: Credenciales privadas | - CA01: Guardar la sesión creada de un usuario en Coockies o en JWT<br>- CA02: Almacenar en la tabla de usuarios las credenciales de cada usuario | Media - Alta |
| HU9: Privacidad método de pago | - CA01: Guardar información relacionada a método de pago en sesión Coockies | Media - Alta |
| HU10: Crear cuenta | - CA01: Vista dedicada a la creación de cuenta<br> - CA02: Introducir inputs habituales para crear una cuenta en cualquier aplicación | Bajo |
| HU11: Editar datos personales | - CA01: Botón en el perfil de usuario para poder editar los datos personales | Bajo |
| HU12: Posibilidad de eliminar cuenta | - CA01: Botón en el perfil de  usuario indicando la posibilidad de eliminar cuenta<br> - CA02: Eliminar usuario de la base de datos y toda su información | Media |
| HU13: Asignar roles para controlar permisos | - CA01: Definir roles que participan en la aplicación<br>- CA02: Restringir accesos a ciertas partes de la aplicación o acciones en base a tu rol<br> - CA03: Añadir reglas en las bases de datos según el rol que se tenga | Media - Alta |
| HU14: Géneros musicales al registrarte | - CA01: Desplegar todos los géneros que tiene la aplicación como modo de selección al registrarse un usuario | Media - Baja |
| HU15: Visualizar perfil con información personalizada | - CA01: Botón en el navbar relacionado con el usuario para acceder al perfil<br>- CA02: Posibilidad de a través de un botón dentro del perfil, editar información personalizada | Media - Baja |
| HU16: Notificar al completar acción | - CA01: Personalizar las notificaciones con librerías externas para que se muestren mejor las notificaciones | Media - Baja |
| HU17: Notificar al actualizar catálogo productos | - CA01: Personalizar este tipo de notificaciones para llamar la atención y enviar a través de correo electrónico asociado al usuario, además de notificarlo en la aplicación | Media |
| HU18: Notificar promociones y descuentos | - CA01: Personalizar este tipo de notificaciones para llamar la atención y enviar a través de correo electrónico asociado al usuario, además de notificarlo en la aplicación | Media |
| HU19: Notificar interacciones entre artistas y seguidores | - CA01: Cuando un usuario comienza a seguir a un artista se genera una notificación tipo “nuevo seguidor” para el artista.<br>- CA02: Cuando un artista publica un nuevo álbum o canción se envía una notificación a todos los seguidores del artista indicando el nombre del lanzamiento. | Media |
| HU20: Personalización de notificaciones | - CA01: El usuario puede activar o desactivar tipos específicos de notificaciones (por ejemplo: lanzamientos, compras, seguidores, promociones).<br>- CA02: El usuario puede seleccionar el canal de recepción (correo electrónico, notificación en la app o ambos). | Media |
| HU21: Historial y gestión de notificaciones | - CA01: El sistema debe almacenar todas las notificaciones generadas, con su tipo, fecha, hora y estado (leída/no leída).<br>- CA02: El usuario puede consultar su historial de notificaciones a través de la interfaz web.<br>- CA03: El usuario puede marcar notificaciones como leídas o no leídas manualmente. | Media |
| HU22: Reproducir canciones dentro de la aplicación | - CA01: Crear un reproductor musical dentro de la aplicación y al seleccionar una canción, se reproduce<br> - CA02: Añadir al reproductor los iconos de pausar-reproducir-repetir-siguiente-anterior si se escucha un álbum | Media |
| HU23: Acceder al perfil del artista desde canción/álbum | - CA01: Añadir enlace hacia artista debajo de cada título de las canciones mostradas al usuario<br>- CA02: Añadir enlace a artista en el reproductor de una canción | Media - Baja |
| HU24: Añadir comentarios dentro de canción/álbum | - CA01: Botón en el reproductor musical para poder añadir comentarios<br>- CA02: En la descripción de la canción/álbum añadir botón para añadir comentarios | Media - Baja |
| HU25: Interacción con el contenido sin interrupciones | - CA01: El usuario puede reproducir, pausar, avanzar o retroceder el contenido sin que la página se recargue o interrumpa la reproducción.<br>- CA02: Si el usuario cambia de vista dentro del área de contenido (por ejemplo, pasa a otra pestaña o sección relacionada), el estado actual de la reproducción o interacción se conserva.<br>- CA03: Las animaciones, botones y controles de reproducción responden de forma inmediata (sin retardos perceptibles). | Media - Baja |
| HU26: Listar compras por filtros | - CA01: Filtrar compras por fecha de realización, vendedor o estado.<br>- CA02: Definición de los campos asociados a cada compra. Mostrar ID del producto, fecha, lista de productos, estado, precio total.<br>- CA03: Si no se aplican filtros en el listado, mostrar todas las compras realizadas por el usuario.<br> -CA04: Aislamiento de datos. Usuario A solo puede ver sus compras, no las del usuario B.<br>- CA05: Ordenar la información por fecha. Mostrar compras más recientes primero. | Media - Alta |
| HU27: Conocer estado de la compra | - CA01: Definir estados: Implementar el flujo de Confirmado -> En preparación -> Enviado -> Entregado/Cancelado.<br>- CA02: Mostrar estado: Mostrar estado de la compra en el despliegue de su información y en la información de compra.<br>- CA03: Mostrar progreso del estado: Si el estado es "Enviado", mostrar ubicación de recogida. | Media - Baja |
| HU28: Visualizar información de la compra |- CA01: Visualizar precio total de la compra.<br>- CA02: Mostrar secciones completas: - Pedido: Id, Fecha, Estado, Total. - Envío: Dirección completa. Productos: Nombre, imagen, precio, total | Media |
| HU29: Modificar información de compra |- CA01: El usuario puede acceder a la lista de compras realizadas que aún no han sido entregadas.<br>- CA02: El usuario puede seleccionar una compra específica para modificarla.<br>- CA03: Solo se puede modificar información de compras que tengan estado “pendiente” o equivalente; compras entregadas no deben permitir modificaciones.<br>- CA04: El usuario puede cambiar atributos como dirección de entrega, cantidad de productos o fecha estimada de entrega (según los datos que se consideren editables).<br>- CA05: Una vez realizadas las modificaciones, el sistema valida que los datos sean correctos (por ejemplo, cantidades mayores a cero, dirección completa, productos existentes).<br>- CA06: El sistema confirma al usuario que la modificación ha sido realizada correctamente mediante mensaje visible o notificación.<br>- CA07: Las modificaciones quedan registradas en el historial de la compra para futuras referencias. | Media |
| HU30: Borrar productos de la compra |- CA01: El usuario puede acceder a la compra pendiente y ver todos los productos actualmente añadidos.<br>- CA02: El usuario puede añadir uno o varios productos nuevos a la compra, seleccionando producto y cantidad.<br>- CA03: El usuario puede eliminar uno o varios productos existentes de la compra.<br>- CA04: El sistema valida que los productos añadidos existan en inventario y que la cantidad sea válida.<br>- CA05: El sistema impide que la compra quede vacía tras eliminar productos; debe mostrar advertencia si esto sucede.<br>- CA06: El precio total y el resumen de la compra se actualizan automáticamente tras añadir o eliminar productos.<br>- CA07: El sistema confirma al usuario mediante mensaje que los cambios se han guardado correctamente. | Media |
| HU31: Consultar pagos por artista |- CA01: El sistema debe proveer un endpoint (`/artist/{artistId}`) que acepte un ID de artista como parámetro (PathVariable).<br>- CA02: Si el artista existe y tiene pagos asociados, el sistema debe devolver un código 200 (OK) y la lista de `PaymentDTO` correspondiente.<br>- CA03: Si el artista existe pero no tiene ningún pago asociado, el sistema debe devolver un 200 (OK) y una lista vacía.<br>- CA04: Si el ID del artista no existe (el servicio lanza `EntityNotFoundException`), el sistema debe devolver un código 404 (Not Found). | Media |
| HU32: Consultar pagos ordenados por artista |- CA01: El sistema debe proveer un endpoint (`/artist/{artistId}/ordered`) que acepte un ID de artista.<br>- CA02: Si el artista existe, el sistema debe devolver un 200 (OK) y la lista de `PaymentDTO` ordenada según el criterio definido en el servicio (`getPaymentsByArtistOrdered`).<br>- CA03: Si el artista existe pero no tiene pagos, el sistema debe devolver un 200 (OK) y una lista vacía.<br>- CA04: Si el ID del artista no existe (el servicio lanza `EntityNotFoundException`), el sistema debe devolver un 404 (Not Found).<br>- CA05: La ordenación de los pagos debe ser consistente y verificable (p.ej., por fecha, cantidad, etc.). | Media |
| HU33: Testing y pruebas |- CA01: El servicio de usuarios debe pasar un set de pruebas unitarias<br>- CA02: El servicio de contenido debe pasar un set de pruebas unitarias<br>- CA03: El servicio de compras debe pasar un set de pruebas unitarias<br>- CA04: El servicio de pagos debe pasar un set de pruebas unitarias<br>- CA05: El servicio de notificaciones debe pasar un set de pruebas unitarias | Alta |

# Requisitos Fuera de Alcance

Los requisitos **fuera de alcance** son aquellos que, por limitaciones técnicas, falta de conocimiento o causas externas, se descartan de la fase de planificación y **no se desarrollarán inicialmente**.

Todos los requisitos identificados anteriormente pueden ser desarrollados por el equipo, ya que cada miembro tiene experiencia en proyectos previos con funcionalidades a implementar muy parecidas.
Sin embargo, se catalogan como fuera de alcance los siguientes requisitos debido a su complejidad y a la falta de experiencia específica del equipo para su desarrollo futuro:
* Comparar estadísticas semanales para identificar anomalías.
* Estadísticas de rendimiento de la aplicación.   

# Relación entre Requisitos y Granularidad

A continuación se presentará un diagrama simple en árbol para que de forma visual se identifique claramente las relaciones entre requisitos según su granularidad:
```text
RE1: El sistema debe permitir comprar un artículo en la tienda
├── HU01: Visualizar contenido de compra
|   ├── CA01: Desplegar información en formato GRID 4fr del contenido
|   ├── CA02: Schroll vertical para acceder a más contenido
|   └── CA03: Botón para "ver más contenido" o "ver menos contenido"
├── HU02: Visualizar métodos de pago
|   ├── CA01: Definición de métodos de pago
|   ├── CA02: Uso de APIs de terceros relacionadas con pasarelas de pago para configurarlas en nuestra aplicación
|   └── CA03: Realizar testing de APIs para comprobar flujo de pago
└── HU03: Visualizar reseñas de productos
    ├── CA01: Inserción de nuevo atributo a tabla de Productos que esté formado por una lista de reseñas asociada a cada tupla de la tabla
    ├── CA02: Botón para añadir reseñas de un producto
    └── CA03: Al clickar en un producto, poder ver todas sus reseñas

RE2: El sistema debe permitir buscar contenido
├── HU04: Aplicar filtro por artista
|    ├── CA01: Elección en el apartado de **Buscar** para "filtrar por artistas"
|    └── CA02: Mostrar en el input de **Buscar** los nombres de todos los artistas registrados en la aplicación para mayor accesibilidad
├── HU05: Búsquedas más recientes
|   ├── CA01: Botón cerca del apartado de Buscar que indique "Más recientes"
|   └── CA02: Guardar en las tuplas de la tabla Usuarios el atributo recientes que almacenar las búsquedas recientes 
├── HU06: Filtros por género musical
|   ├── CA01: Elección en el apartado de **Buscar** para "filtrar por género"
|   ├── CA02: Mostrar en el input de Buscar los nombre de todos los géneros registrados en la aplicación
|   └── CA03: Posibilidad de aplicar más de un filtro por género
└── HU07: Filtrar por ventas
    ├── CA01: Elección en el apartado de **Buscar** para "filtrar por ventas"
    └── CA02: Crear checkbox para filtrar por "mas vendidos", "menos vendidos", "rango de precios"

RE3: El sistema debe ser seguro
├── HU08: Credenciales privadas
|   ├── CA01: Guardar la sesión creada de un usuario en Coockies o en JWT
|   └── CA02: Almacenar en la tabla de usuarios las credenciales de cada usuario
├── HU09: Privacidad métodos de pago
|   └── CA01: Guardar información relacionada a método de pago en sesión Coockies
└── HU31: Pruebas y testing
    ├── CA01: El servicio de usuarios debe pasar un set de pruebas unitarias
    ├── CA02: El servicio de contenido debe pasar un set de pruebas unitarias
    ├── CA03: El servicio de compras debe pasar un set de pruebas unitarias
    ├── CA04: El servicio de pagos debe pasar un set de pruebas unitarias
    └── CA05: El servicio de notificaciones debe pasar un set de pruebas unitarias

RE4: El sistema debe gestionar usuarios
├── HU10: Crear cuenta
|   ├── CA01: Vista dedicada a la creación de cuenta
|   └── CA02: Introducir inputs habituales para crear una cuenta en cualquier aplicación
├── HU11: Editar datos personales
|   └── CA01: Botón en el perfil de usuario para poder editar los datos personales
├── HU12: Posibilidad de eliminar cuenta
|   ├── CA01: Botón en el perfil de usuario indicando la posibilidad de eliminar cuenta
|   └── CA02: Eliminar usuario de la base de datos y toda su información
├── HU13: Asignar roles para controlar permisos
|   ├── CA01: Definir roles que participan en la aplicación
|   ├── CA02: Restringir accesos a ciertas partes de la aplicación o acciones en base a tu rol
|   └── CA03: Añadir reglas en las bases de datos según el rol que se tenga
├── HU14: Géneros musicales al registrarse 
|   └── CA01: Desplegar todos los géneros que tiene la aplicación como modo de selección al registrarse un usuario
└── HU15: Visualizar perfil con información personalizada
    ├── CA01: Botón en el navbar relacionado con el usuario para acceder al perfil
    └── CA02: Posibilidad de a través de un botón dentro del perfil, editar información personalizada

RE5: El sistema debe gestionar notificaciones
├── HU16: Notificar al completar acción
|   └── CA01: Personalizar las notificaciones con librerías externas para que se muestren mejor las notificaciones
├── HU17: Notificar al actualizar catálogo de productos
|   └── CA01: Personalizar notificaciones y enviar a través de correo electrónico asociado al usuario, además de notificarlo en la aplicación
├── HU18: Notificar promociones y descuentos
|   └── CA01: Personalizar notificaciones y enviar a través de correo electrónico asociado al usuario, además de notificarlo en la aplicación
├── HU19: Notificar interacciones entre artistas y seguidores 
|   ├──CA01: Cuando un usuario comienza a seguir a un artista se genera una notificación tipo “nuevo seguidor” para el artista.
|   └──CA02: Cuando un artista publica un nuevo álbum o canción se envía una notificación a todos los seguidores del artista indicando el nombre del |lanzamiento. 
├── HU20: Personalización de notificaciones 
|   ├── CA01: El usuario puede activar o desactivar tipos específicos de notificaciones (por ejemplo: lanzamientos, compras, seguidores, promociones).
|   ├── CA02: El usuario puede seleccionar el canal de recepción (correo electrónico, notificación en la app o ambos). 
└── HU21: Historial y gestión de notificaciones 
    ├── CA01: El sistema debe almacenar todas las notificaciones generadas, con su tipo, fecha, hora y estado (leída/no leída).
    ├── CA02: El usuario puede consultar su historial de notificaciones a través de la interfaz web.
    └── CA03: El usuario puede marcar notificaciones como leídas o no leídas manualmente. 

RE6: El sistema debe permitir reproducir contenido musical
├── HU22: Reproducir canciones dentro de la aplicación
|   ├── CA01: Crear un reproductor musical dentro de la aplicación y al seleccionar una canción, se reproduce
|   └── CA02: Añadir al reproductor los iconos de pausar-reproducir-repetir-siguiente-anterior si se escucha un álbum
├── HU23: Acceder a perfil del artista desde canción/álbum
|   ├── CA01: Añadir enlace hacia artista debajo de cada título de las canciones mostradas al usuario
|   └── CA02: Añadir enlace a artista en el reproductor de una canción
├── HU24: Añadir comentarios dentro de canción/álbum
|   ├── CA01: Botón en el reproductor musical para poder añadir comentarios
|   └── CA02: En la descripción de la canción/álbum añadir botón para añadir comentarios
└── HU25: Interacción con el contenido sin interrupciones
    └── CA01: Formato sencillo de interacción con el contenido, incluyendo animaciones sencillas que se ejecuten en un instante de tiempo mínimo



RE7: El sistema debe gestionar compras
├── HU26: Listar compras por filtros
|   ├── CA01: Filtrar compras por campos
|   ├── CA02: Definición de campos asociados a cada compra
|   ├── CA03: Mostrar todas las compras si no existen filtrados
|   ├── CA04: Aislamiento de datos
|   └── CA05: Ordenar por fecha
├── HU27: Conocer estado de la compra
|   ├── CA01: Definir estados
|   ├── CA02: Mostrar estados
|   └── CA03: Mostrar progreso de estado
├── HU28: Visualizar información de la compra
|   ├── CA01: Visualizar precio total de compra
|   └── CA02: Visualizar secciones completas
├── HU29: Modificar información de compra
|   ├── CA01: Acceso a compras realizadas no entregadas
|   ├── CA02: Selección de compra a modificar
|   ├── CA03: Modificar información compras con estado pendiente
|   ├── CA04: Modificar campos
|   ├── CA05: Validación de datos correctos
|   ├── CA06: Confirmación de modificación correcta
|   └── CA07: Registro de modificación
└── HU30: Borrar productos de la compra
|   ├── CA01: Acceso a compras pendientes, no realizadas
|   ├── CA02: Añadir nuevos productos a la compra
|   ├── CA03: Eliminar productos de la compra
|   ├── CA04: Validación de productos existentes en compra
|   ├── CA05: Advertencia de compra vacía al eliminar producto
|   ├── CA06: Actualización constante de precio total y resumen de compra
|   └── CA07: Mensaje de confirmación indicando los cambios
└── HU31: Consultar pagos por artista
|   ├── CA01: El sistema debe proveer un endpoint (`/artist/{artistId}`) que acepte un ID de artista como parámetro (PathVariable)
|   ├── CA02: Si el artista existe y tiene pagos asociados, el sistema debe devolver un código 200 (OK) y la lista de `PaymentDTO` correspondiente.
|   ├── CA03: Si el artista existe pero no tiene ningún pago asociado, el sistema debe devolver un 200 (OK) y una lista vacía
|   └── CA04: Si el ID del artista no existe (el servicio lanza `EntityNotFoundException`), el sistema debe devolver un código 404 (Not Found) 
└── HU32: Consultar pagos ordenados por artista
    ├── CA01: El sistema debe proveer un endpoint (`/artist/{artistId}/ordered`) que acepte un ID de artista.
    ├── CA02: Si el artista existe, el sistema debe devolver un 200 (OK) y la lista de `PaymentDTO` ordenada según el criterio definido en el servicio    (`getPaymentsByArtistOrdered`).
    ├── CA03: Si el artista existe pero no tiene pagos, el sistema debe devolver un 200 (OK) y una lista vacía.
    ├── CA04: Si el ID del artista no existe (el servicio lanza `EntityNotFoundException`), el sistema debe devolver un código 404 (Not Found)
    └── CA05: La ordenación de los pagos debe ser consistente y verificable (p.ej., por fecha, cantidad, etc.).

```

# Importancia de la granularidad

La granularidad en los requisitos define el nivel de detalle con el que se describen y permite evaluar qué está listo para diseño e implementación. Su adecuada aplicación facilita la gestión de la complejidad, mejora la comunicación entre el equipo, orienta la priorización y ayuda a identificar el nivel de criticidad de cada requisito. De este modo, se obtienen especificaciones más claras, consistentes y verificables, lo que repercute en una mejor calidad del proyecto, reducción de redundancias y soporte a la toma de decisiones.

En este proyecto se identificaron tres niveles de granularidad: Alta, Media y Baja.

* La granularidad alta corresponde a los requisitos épicos, obtenidos principalmente de entrevistas con el cliente y demás interesados.

* A partir de ellos, se desciende al nivel de granularidad media, donde se definen las historias de usuario, que permiten concretar qué se espera de la aplicación.

* Finalmente, en el nivel de granularidad baja, se identifican los criterios de aceptación, que recogen los aspectos técnicos y funcionales necesarios para verificar el cumplimiento de cada historia.

Este proceso asegura trazabilidad desde la necesidad inicial hasta su validación en la implementación.

# Dependencias entre Historias de Usuario por Sprint

En este apartado se identifican las **dependencias internas** entre las historias de usuario de cada *sprint*.  
Se han considerado únicamente las relaciones **dentro del mismo sprint**, sin incluir dependencias hacia requisitos de otros sprints.

## Criterio de análisis
- **Predecesor:** historia que debe completarse primero.  
- **Sucesor:** historia que depende del predecesor.  
- **Dependencias externas** (entre sprints) se omiten para centrarse en la planificación interna.

### Dependencias en Sprint 1

**Historias incluidas:**  
H01, H02, H06, H08, H10, H13, H21, H22, H25, H26, H29

| **Historia** | **Depende de (mismo sprint)** | **Justificación** |
|---------------|-------------------------------|--------------------|
| **H01 – Visualizar contenido de compra** | - | No depende de otras historias del sprint. |
| **H02 – Visualizar métodos de pago** | H08 | Necesita credenciales privadas activas. |
| **H06 – Filtros por género musical** | — | No depende de otras historias del sprint. |
| **H08 – Credenciales privadas** | — | Base de autenticación del sistema. |
| **H10 – Crear cuenta** | H08 | Requiere la gestión de credenciales. |
| **H13 – Asignar roles para controlar permisos** | H10 | Solo posible una vez existe una cuenta. |
| **H21 – Historial y gestión de notificaciones** | — | No depende de otras historias del mismo sprint. |
| **H22 – Reproducir canciones dentro de la aplicación** | H10 | Necesita usuario autenticado. |
| **H25 – Interacción con el contenido sin interrupciones** | H26 | Depende de la funcionalidad de reproducción. |
| **H26 – Listar compras por filtros** | — | Independiente dentro del sprint. |
| **H29 – Modificar información de compra** | H01, H26 | Solo puede modificarse una compra ya visualizada y listada. |

**Diagrama de dependencias internas Sprint 1**
```mermaid
graph TD;  
     H01-->H29;
     H26-->H29;
     H08-->H02;
     H10-->H13;
     H10-->H22;
     H26-->H25;
```

## Dependencias en Sprint 2

**Historias incluidas:**  
HU03, HU04, HU09, HU12, HU15, HU19, HU20, HU23, HU24, HU28, HU30

| **Historia** | **Depende de (mismo sprint)** | **Justificación** |
|---------------|-------------------------------|--------------------|
| **HU03 – Visualizar reseñas de producto** | HU23 | Requiere acceso al producto/canción/álbum desde el cual se muestran las reseñas. |
| **HU04 – Aplicar filtro por artista** | — | Independiente dentro del sprint (se apoya en navegación hacia artista, pero esa navegación está representada por HU23). |
| **HU09 – Privacidad método de pago** | — | Conceptualmente depende de gestión de cuentas, pero no tiene dependencias internas en este sprint. |
| **HU12 – Posibilidad de eliminar cuenta** | — | Depende de HU10 (otro sprint), por tanto no tiene dependencias internas en Sprint 2. |
| **HU15 – Visualizar perfil con información personalizada** | — | Requiere datos de usuario (externos), no depende de otras HU del sprint. |
| **HU19 – Notificar interacciones entre artistas y seguidores** | HU23, HU24 | Necesita acceso al perfil del artista y las acciones/comentarios que generan la interacción. |
| **HU20 – Personalización de notificaciones** | HU19 | La personalización se hace sobre notificaciones que ya existan (p. ej. interacciones). |
| **HU23 – Acceder al perfil del artista desde canción/álbum** | — | Funcionalidad base que habilita varias acciones dentro del sprint. |
| **HU24 – Añadir comentarios dentro de canción/álbum** | HU23 | Requiere acceso al contenido (canción/álbum) desde el cual comentar. |
| **HU28 – Visualizar información de la compra** | — | Dentro del sprint no depende de otras HU; depende de datos de compras (posible dependencia externa). |
| **HU30 – Borrar productos de la compra** | — | Operación independiente dentro del sprint (gestión de la compra). |

**Diagrama de dependencias internas Sprint 2**

```mermaid
graph TD;  
     H23-->H03;
     H23-->H19;
     H24-->H19;
     H19-->H24;
     H23-->H24;
     H26-->H25;
```
## Dependencias en Sprint 3

**Historias incluidas:**  
HU05, HU07, HU11, HU14, HU16, HU18, HU27

| **Historia** | **Depende de (mismo sprint)** | **Justificación** |
|--------------------------|--------------------------------|--------------------|
| **HU05 – Búsquedas más recientes** | **HU07** | Las búsquedas recientes se apoyan en el sistema de filtrado por ventas para registrar las búsquedas realizadas. |
| **HU07 – Filtrar por ventas** | — | Funcionalidad base que alimenta los filtros usados en las búsquedas. |
| **HU11 – Editar datos personales** | — | Independiente dentro del sprint (depende de HU10 de otro sprint). |
| **HU14 – Géneros musicales al registrarte** | — | No depende de ninguna otra historia del sprint. |
| **HU16 – Notificar al completar acción** | — | Implementa la base del sistema de notificaciones. |
| **HU18 – Notificar promociones y descuentos** | **HU16** | Se apoya en el sistema de notificaciones para enviar promociones y descuentos. |
| **HU27 – Conocer estado de la compra** | — | No tiene dependencias internas en el sprint (depende de HU26 y HU28 de sprints anteriores). |
| **HU31: Consultar pagos por artista** | — | No tiene dependencias internas en el sprint (depende de HU1 de sprints anteriores). |
| **HU32: Consultar pagos ordenados por artista** | — | No tiene dependencias internas en el sprint (depende de HU1 de sprints anteriores). |
| **HU33 - Test de pruebas** | HU07,HU11,HU14,HU16,HU18,HU27 | Se deben completar todas las tareas del sprint 3 antes de hacer los tests. |

**Diagrama de dependencias internas Sprint 3**

```mermaid
graph TD;  
     H07-->H05;
     H16-->H18;
     H07-->H31;
     H11-->H31;
     H14-->H31;
     H16-->H31;
     H18-->H31;
     H27-->H31;
```