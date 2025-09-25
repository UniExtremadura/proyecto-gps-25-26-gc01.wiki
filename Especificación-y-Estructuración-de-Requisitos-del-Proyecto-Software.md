# Introducción a los Requisitos

### ¿Qué se entiende por requisitos en este proyecto? 
Los requisitos de este proyecto se conciben como las condiciones o capacidades necesarias que debe cumplir el producto desarrollado al cliente y las partes interesadas.

Cabe destacar la distinción entre necesidades del usuario (que se deben cumplir en la mayoría de los casos, sino en todos) y los requisitos funcionales y no funcionales.
Estos últimos están más ligados al funcionamiento general del producto, las acciones correctas que se realizan sobre el mismo y aspectos relacionados con necesidades que el cliente no solicita directamente, pero que el ingeniero debe prever (tolerancia a errores, seguridad, escalabilidad, etc.).

Se debe medir el grado abstracción que tiene cada uno de los requisitos obtenidos por el cliente y los interesados, a esto se le llama **granularidad**.
Podemos pensar en tres categorías en las que medir la abstracción de los requisitos y que tomaremos como punto clave en la definición de requisitos:
* **Requisitos épicos**: Alto nivel, amplios, poco detallados.
* **Historias de usuario / casos de uso**: Más concretos, derivan de los épicos.
* **Tareas / criterios de aceptación**: Nivel más bajo, fácilmente verificables.

# Definición de Requisitos

A continuación se realizará un mapeo de **requisitos épicos** con su respectiva **historia/s de usuario**:

| Necesidad (Requisito Épico) | Historias de usuario asociadas |
|-----------------------------|--------------------------------|
| El sistema debe permitir comprar un articulo de la tienda<br>| _- Como usuario, me gustaría poder visualizar el contenido a comprar<br>- Como usuario, quiero ver los métodos de pago<br>- Como usuario, quiero ver reseñas de otros usuarios<br>- Como usuario, quiero recibir notificaciones al completar una compra_ |
| El sistema debe permitir buscar contenido | _- Como usuario, quiero aplicar filtros por artista<br>- Como usuario quiero acceder a búsquedas más recientes<br>- Como usuario, me gustaría poder aplicar filtros por géneros musicales<br>- Como usuario, me gustaría acceder a búsquedas en base a ventas_ |
| El sistema debe ser seguro | _- Como usuario, me gustaría que mis credenciales no sean públicas<br>- Como usuario, me gustaría que no se filtrara información de mi método de pago aplicado_ |
| El sistema debe gestionar usuarios | _- Como usuario, quiero poder crear mi cuenta en la aplicación<br>- Como usuario, quiero poder editar mis datos personales<br>- Como usuario, quiero poder eliminar mi cuenta si lo deseo<br>- Como administrador, quiero asignar roles para controlar permisos<br>- Como usuario, quiero establecer mis géneros musicales favoritos al registrarme<br>- Como usuario, quiero visualizar mi perfil con mi información personalizada_ |
| El sistema debe gestionar notificaciones | _- Como usuario, quiero recibir notificaciones al completar una acción (comprar, amigos, novedades, etc.)<br>- Como usuario, quiero recibir notificaciones cuando se actualice el catálogo de productos<br>- Como usuario, quiero recibir notificaciones de promociones o descuentos a aplicar_ |
| El sistema debe permitir reproducir contenido musical | _- Como usuario, quiero reproducir canciones dentro de la aplicación<br>- Como usuario, quiero acceder al perfil del artista desde una canción o álbum<br>- Como usuario, quiero dejar comentarios dentro de una canción o álbum<br>- Como usuario, quiero interactuar con el contenido sin interrupciones_ |
| El sistema debe mostrar estadísticas | _-Como usuario, quiero ver estadísticas de mi uso de la aplicación<br>- Como administrador, quiero ver estadísticas relacionadas con el rendimiento de la aplicación<br>- Como administrador, quiero comparar estadísticas semanales para identificar anomalías en la aplicación<br>- Como administrador, quiero recibir recomendaciones sobre mejoras de rendimiento_ |
| El sistema debe gestionar merchandising | _- Como usuario, quiero visualizar el catálogo de productos disponibles<br>- Como usuario, quiero aplicar filtros de búsqueda en los productos<br>- Como usuario, quiero ver el stock del producto antes de comprarlo<br>- Como usuario, quiero seleccionar el número de unidades que deseo comprar_ |
                              