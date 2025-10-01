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

# Definición de Requisitos

A continuación se realizará un mapeo de **requisitos épicos** con su respectiva **historia/s de usuario**:

| Necesidad (Requisito Épico) | Historias de usuario asociadas |
|-----------------------------|--------------------------------|
| RE1: El sistema debe permitir comprar un articulo de la tienda<br>| _- HU1: Como usuario, me gustaría poder visualizar el contenido a comprar<br>- HU2: Como usuario, quiero ver los métodos de pago<br>- HU3: Como usuario, quiero ver reseñas de otros usuarios<br>- HU4: Como usuario, quiero recibir notificaciones al completar una compra_ |
| RE2: El sistema debe permitir buscar contenido | _- HU5: Como usuario, quiero aplicar filtros por artista<br>- HU6: Como usuario quiero acceder a búsquedas más recientes<br>- HU7: Como usuario, me gustaría poder aplicar filtros por géneros musicales<br>- HU8: Como usuario, me gustaría acceder a búsquedas en base a ventas_ |
| RE3: El sistema debe ser seguro | _- HU9: Como usuario, me gustaría que mis credenciales no sean públicas<br>- HU10: Como usuario, me gustaría que no se filtrara información de mi método de pago aplicado_ |
| RE4: El sistema debe gestionar usuarios | _- HU11: Como usuario, quiero poder crear mi cuenta en la aplicación<br>- HU12: Como usuario, quiero poder editar mis datos personales<br>- HU13: Como usuario, quiero poder eliminar mi cuenta si lo deseo<br>- HU14: Como administrador, quiero asignar roles para controlar permisos<br>- HU15: Como usuario, quiero establecer mis géneros musicales favoritos al registrarme<br>- HU16: Como usuario, quiero visualizar mi perfil con mi información personalizada_ |
| RE5: El sistema debe gestionar notificaciones | _- HU17: Como usuario, quiero recibir notificaciones al completar una acción (comprar, amigos, novedades, etc.)<br>- HU18: Como usuario, quiero recibir notificaciones cuando se actualice el catálogo de productos<br>- HU19: Como usuario, quiero recibir notificaciones de promociones o descuentos a aplicar_ |
| RE6: El sistema debe permitir reproducir contenido musical | _- HU20: Como usuario, quiero reproducir canciones dentro de la aplicación<br>- HU21: Como usuario, quiero acceder al perfil del artista desde una canción o álbum<br>- HU22: Como usuario, quiero dejar comentarios dentro de una canción o álbum<br>- HU23: Como usuario, quiero interactuar con el contenido sin interrupciones_ |
| RE7: El sistema debe mostrar estadísticas | _- HU24: Como usuario, quiero ver estadísticas de mi uso de la aplicación<br>- HU25: Como administrador, quiero ver estadísticas relacionadas con el rendimiento de la aplicación<br>- HU26: Como administrador, quiero comparar estadísticas semanales para identificar anomalías en la aplicación<br>- HU27: Como administrador, quiero recibir recomendaciones sobre mejoras de rendimiento_ |
| RE8: El sistema debe gestionar merchandising | _- HU28: Como usuario, quiero visualizar el catálogo de productos disponibles<br>- HU29: Como usuario, quiero aplicar filtros de búsqueda en los productos<br>- HU30: Como usuario, quiero ver el stock del producto antes de comprarlo<br>- HU31: Como usuario, quiero seleccionar el número de unidades que deseo comprar_ |

Seguidamente, se procede a mapear cada **historia de usuario** con su respectivo **criterio de aceptación** e **importacia**:
| Historia de Usuario | Criterio de Aceptación | Importancia |
|---------------------|------------------------|-------------|
| HU1: Visualizar contenido de compra | - CA00: Realizar un deploy en formato grid 4fr del contenido<br>- CA01: Schroll vertical para acceder a más contenido<br>- CA02: Botón para "ver menos contenido" | Media - Alta |
| HU2: Visualizar métodos de pago | - CA03: Definir los métodos de pago que van a existir en la aplicación<br>- CA04: Utilizar APIs de terceros para configurarlas en nuestra aplicación<br>- CA05: Realizar testing de las APIs para comprobar el flujo de pagos | Media - Alta |
| HU3: Visualizar reseñas de producto | - CA06: Insertar nuevo atributo a la tabla de productos con una lista de reseñas asociada a cada tupla<br>- CA07: Botón para añadir reseñas de un producto<br>- CA08: Mostrar las reseñas de un producto al clickarle para ver más detalles sobre él | Media - Baja |
| HU4: Notificar al comprar | - CA09: Notificar control de errores en los inputs<br>- CA10: Personalizar las notificaciones con librerías externas para que se muestren mejor las notificaciones | Media - Baja |
| HU5: Aplicar filtro por artista | - CA11: Elección en el apartado de **Buscar** para "filtrar por artista"<br>- CA12: Mostrar en el input de **Buscar** los nombres de todos los artistas registrados en la aplicación para mayor accesibilidad | Media - Baja |
| HU6: Búsquedas más recientes | - CA13: Botón cerca del apartado de **Buscar** que indique "Más recientes"<br>- CA14: Guardar en las tuplas de la tabla de Usuarios el atributo **recientes** donde almacenar las busquedas recientes y se haga reset al cerrar la aplicación | Baja |
| HU7: Filtros por género musical | - CA15: Elección en el apartado de **Buscar** para "filtrar por género"<br>- CA16: Mostrar en el input de **Buscar** los nombre de todos los géneros registrados en la aplicación<br>- CA17: Posibilidad de aplicar más de un filtro por género | Media - Baja |
| HU8: Filtrar por ventas | - CA18: Elección en el apartado de **Buscar** para "filtrar por ventas"<br>- CA19: Crear checkbox para filtrar por "mas vendidos", "menos vendidos", "rango de precios" | Media - Baja |
| HU9: Credenciales privadas | - CA20: Guardar la sesión creada de un usuario en Coockies o en JWT<br>- CA21: Almacenar en la tabla de usuarios las credenciales de cada usuario | Media - Alta |
| HU10: Privacidad método de pago | - CA22: Guardar información relacionada a método de pago en sesión Coockies | Media - Alta |
| HU11: Crear cuenta | - CA23: Vista dedicada a la creación de cuenta<br> - CA24: Introducir inputs habituales para crear una cuenta en cualquier aplicación | Bajo |
| HU12: Editar datos personales | - CA25: Botón en el perfil de usuario para poder editar los datos personales | Bajo |
| HU13: Posibilidad de eliminar cuenta | - CA26: Botón en el perfil de  usuario indicando la posibilidad de eliminar cuenta<br> - CA27: Eliminar usuario de la base de datos y toda su información | Media |
| HU14: Asignar roles para controlar permisos | - CA28: Definir roles que participan en la aplicación<br>- CA29: Restringir accesos a ciertas partes de la aplicación o acciones en base a tu rol<br> - CA30: Añadir reglas en las bases de datos según el rol que se tenga | Media - Alta |
| HU15: Géneros musicales al registrarte | - CA31: Desplegar todos los géneros que tiene la aplicación como modo de selección al registrarse un usuario | Media - Baja |
| HU16: Visualizar perfil con información personalizada | - CA32: Botón en el navbar relacionado con el usuario para acceder al perfil<br>- CA33: Posibilidad de a través de un botón dentro del perfil, editar información personalizada | Media - Baja |
| HU17: Notificar al completar acción | - CA34: Personalizar las notificaciones con librerías externas para que se muestren mejor las notificaciones | Media - Baja |
| HU18: Notificar al actualizar catálogo productos | - CA35: Personalizar este tipo de notificaciones para llamar la atención y enviar a través de correo electrónico asociado al usuario, además de notificarlo en la aplicación | Media |
| HU19: Notificar promociones y descuentos | - CA36: Personalizar este tipo de notificaciones para llamar la atención y enviar a través de correo electrónico asociado al usuario, además de notificarlo en la aplicación | Media |
| HU20: Reproducir canciones dentro de la aplicación | - CA37: Crear un reproductor musical dentro de la aplicación y al seleccionar una canción, se reproduce<br> - CA38: Añadir al reproductor los iconos de pausar-reproducir-repetir-siguiente-anterior si se escucha un álbum | Media |
| HU21: Acceder al perfil del artista desde canción/álbum | - CA39: Añadir enlace hacia artista debajo de cada título de las canciones mostradas al usuario<br>- CA40: Añadir enlace a artista en el reproductor de una canción | Media - Baja |
| HU22: Añadir comentarios dentro de canción/álbum | - CA41: Botón en el reproductor musical para poder añadir comentarios<br>- CA42: En la descripción de la canción/álbum añadir botón para añadir comentarios | Media - Baja |
| HU23: Interacción con el contenido sin interrupciones | - CA43: Formato sencillo de interacción con el contenido, incluyendo animaciones sencillas que se ejecuten en un instante de tiempo mínimo | Media - Baja |
| HU24: Estadísticas de uso de la aplicación | - CA44: Recoger datos proporcionados por las APIs de los microservicios implementados para construir las estadísticas<br> - CA45: Guardar en la tabla de usuario el atributo "tiempo de uso diario" y "tiempo de uso semanal" para cada tupla y así poder hacer balances de tiempo de uso | Media |
| HU25: Estadísticas de rendimiento de aplicación | - CA46: Aplicar software de terceros en monitorización para crear las estadísticas<br>- CA47 Usar Lansweeper API | Media - Alta |
| HU26: Comparar estadísticas semanales para identificar anomalías | - CA48: Guardar en la base de datos de estadísticas, las estadísticas semanales para mostrarlas al administrador y remarcar anomalías | Media - Baja |
| HU27: Recomendaciones sobre mejoras de rendimiento | - CA49: Entrenar modelo de machine learning con datos recogidos de Lansweeper y nos de recomendaciones automatizadas en base a esos datos | Media - Baja |
| HU28: Visualizar el catálogo de productos disponibles | - CA50: Realizar un deploy en formato grid 4fr del contenido<br>- CA51: Schroll vertical para acceder a más contenido<br>- CA52: Botón para "ver menos contenido" | Media - Alta |
| HU29: Filtros de búsquedas en los productos | - CA53: Elección en el apartado de **Buscar** de todos los filtros que puedes introducir | Media |
| HU30: Visualizar stock de producto antes de comprarlo | - CA54: Añadir información de disponibilidad de stock al lado del nombre del producto desplegado | Media - Baja |
| HU31: Seleccionar número de unidades que se desea comprar | - CA55: Añadir un proceso de pago por pasos en el que se pregunte al usuario mientras está realizando la compra, el número de unidades que desea comprar | Media |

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
|   ├── CA00: Desplegar información en formato GRID 4fr del contenido
|   ├── CA01: Schroll vertical para acceder a más contenido
|   └── CA02: Botón para "ver más contenido" o "ver menos contenido"
├── HU02: Visualizar métodos de pago
|   ├── CA03: Definición de métodos de pago
|   ├── CA04: Uso de APIs de terceros relacionadas con pasarelas de pago para configurarlas en nuestra aplicación
|   └── CA05: Realizar testing de APIs para comprobar flujo de pago
├── HU03: Visualizar reseñas de productos
|   ├── CA06: Inserción de nuevo atributo a tabla de Productos que esté formado por una lista de reseñas asociada a cada tupla de la tabla
|   ├── CA07: Botón para añadir reseñas de un producto
|   └── CA08: Al clickar en un producto, poder ver todas sus reseñas
└── HU04: Notificar al comprar
    ├── CA09: Notificar control de errores en los inputs
    └── CA10: Personalizar notificaciones con librerías externas para mostrar mejor las notificaciones


RE2: El sistema debe permitir buscar contenido
├── HU05: Aplicar filtro por artista
|    ├── CA11: Elección en el apartado de **Buscar** para "filtrar por artistas"
|    └── CA12: Mostrar en el input de **Buscar** los nombres de todos los artistas registrados en la aplicación para mayor accesibilidad
├── HU06: Búsquedas más recientes
|   ├── CA13: Botón cerca del apartado de Buscar que indique "Más recientes"
|   └── CA14: Guardar en las tuplas de la tabla Usuarios el atributo recientes que almacenar las búsquedas recientes 
├── HU07: Filtros por género musical
|   ├── CA15: Elección en el apartado de **Buscar** para "filtrar por género"
|   ├── CA16: Mostrar en el input de Buscar los nombre de todos los géneros registrados en la aplicación
|   └── CA17: Posibilidad de aplicar más de un filtro por género
└── HU08: Filtrar por ventas
    ├── CA18: Elección en el apartado de **Buscar** para "filtrar por ventas"
    └── CA19: Crear checkbox para filtrar por "mas vendidos", "menos vendidos", "rango de precios"

RE3: El sistema debe ser seguro
├── HU09: Credenciales privadas
|   ├── CA20: Guardar la sesión creada de un usuario en Coockies o en JWT
|   └── CA21: Almacenar en la tabla de usuarios las credenciales de cada usuario
└── HU10: Privacidad métodos de pago
    └── CA22: Guardar información relacionada a método de pago en sesión Coockies

RE4: El sistema debe gestionar usuarios
├── HU11: Crear cuenta
|   ├── CA23: Vista dedicada a la creación de cuenta
|   └── CA24: Introducir inputs habituales para crear una cuenta en cualquier aplicación
├── HU12: Editar datos personales
|   └── CA25: Botón en el perfil de usuario para poder editar los datos personales
├── HU13: Posibilidad de eliminar cuenta
|   ├── CA26: Botón en el perfil de usuario indicando la posibilidad de eliminar cuenta
|   └── CA27: Eliminar usuario de la base de datos y toda su información
├── HU14: Asignar roles para controlar permisos
|   ├── CA28: Definir roles que participan en la aplicación
|   ├── CA29: Restringir accesos a ciertas partes de la aplicación o acciones en base a tu rol
|   └── CA30: Añadir reglas en las bases de datos según el rol que se tenga
├── HU15: Géneros musicales al registrarse 
|   └── CA31: Desplegar todos los géneros que tiene la aplicación como modo de selección al registrarse un usuario
└── HU16: Visualizar perfil con información personalizada
    ├── CA32: Botón en el navbar relacionado con el usuario para acceder al perfil
    └── CA33: Posibilidad de a través de un botón dentro del perfil, editar información personalizada

RE5: El sistema debe gestionar notificaciones
├── HU17: Notificar al completar acción
|   └── CA34: Personalizar las notificaciones con librerías externas para que se muestren mejor las notificaciones
├── HU18: Notificar al actualizar catálogo de productos
|   └── CA35: Personalizar notificaciones y enviar a través de correo electrónico asociado al usuario, además de notificarlo en la aplicación
└── HU19: Notificar promociones y descuentos
    └── CA36: Personalizar notificaciones y enviar a través de correo electrónico asociado al usuario, además de notificarlo en la aplicación

RE6: El sistema debe permitir reproducir contenido musical
├── HU20: Reproducir canciones dentro de la aplicación
|   ├── CA37: Crear un reproductor musical dentro de la aplicación y al seleccionar una canción, se reproduce
|   └── CA38: Añadir al reproductor los iconos de pausar-reproducir-repetir-siguiente-anterior si se escucha un álbum
├── HU21: Acceder a perfil del artista desde canción/álbum
|   ├── CA39: Añadir enlace hacia artista debajo de cada título de las canciones mostradas al usuario
|   └── CA40: Añadir enlace a artista en el reproductor de una canción
├── HU22: Añadir comentarios dentro de canción/álbum
|   ├── CA41: Botón en el reproductor musical para poder añadir comentarios
|   └── CA42: En la descripción de la canción/álbum añadir botón para añadir comentarios
└── HU23: Interacción con el contenido sin interrupciones
    └── CA43: Formato sencillo de interacción con el contenido, incluyendo animaciones sencillas que se ejecuten en un instante de tiempo mínimo

RE7: El sistema debe mostrar estadísticas
├── HU24: Estadísticas de uso de la aplicación
|   ├── CA44: Recoger datos proporcionados por las APIs de los microservicios implementados para construir las estadísticas
|   └── CA45: Guardar en la tabla de usuario atributo "tiempo de uso diario" y "tiempo de uso semanal" para cada tupla y poder hacer balances de tiempo de uso
├── HU25: Estadísticas de rendimiento de aplicación
|   ├── CA46: Aplicar software de terceros en monitorización para crear las estadísticas
|   └── CA47: Usar Lansweeper API
├── HU26: Comparar estadísticas semanales para identificar anomalías
|   └── CA48: Guardar en la base de datos de estadísticas, las estadísticas semanales para mostrarlas al administrador y remarcar anomalías
└── HU27: Recomendaciones sobre mejoras de rendimiento
    └── CA49: Entrenar modelo de machine learning con datos recogidos de Lansweeper y nos de recomendaciones automatizadas en base a esos datos

RE8: El sistema debe gestionar el merchandising
├── HU28: Visualizar el catálogo de productos disponibles
|   ├── CA50: Realizar un deploy en formato grid 4fr del contenido
|   ├── CA51: Schroll vertical para acceder a más contenido
|   └── CA52: Botón para "ver más contenido" o "ver menos contenido"
├── HU29: Filtros de búsqueda en los productos
|   └── CA53: Elección en el apartado de Buscar de todos los filtros que puedes introducir
├── HU30: Visualizar stock del producto antes de comprarlo
|   └── CA54: Añadir información de disponibilidad de stock al lado del nombre del producto desplegado
└── HU31: Seleccionar número de unidades que se desea comprar
    └── CA55: Añadir un proceso de pago por pasos en el que se pregunte al usuario mientras está realizando la compra, el número de unidades que desea comprar
```

# Importancia de la granularidad

La granularidad en los requisitos define el nivel de detalle con el que se describen y permite evaluar qué está listo para diseño e implementación. Su adecuada aplicación facilita la gestión de la complejidad, mejora la comunicación entre el equipo, orienta la priorización y ayuda a identificar el nivel de criticidad de cada requisito. De este modo, se obtienen especificaciones más claras, consistentes y verificables, lo que repercute en una mejor calidad del proyecto, reducción de redundancias y soporte a la toma de decisiones.

En este proyecto se identificaron tres niveles de granularidad: Alta, Media y Baja.

* La granularidad alta corresponde a los requisitos épicos, obtenidos principalmente de entrevistas con el cliente y demás interesados.

* A partir de ellos, se desciende al nivel de granularidad media, donde se definen las historias de usuario, que permiten concretar qué se espera de la aplicación.

* Finalmente, en el nivel de granularidad baja, se identifican los criterios de aceptación, que recogen los aspectos técnicos y funcionales necesarios para verificar el cumplimiento de cada historia.

Este proceso asegura trazabilidad desde la necesidad inicial hasta su validación en la implementación.

## Interdependencias

Dentro del proyecto cabe destacar que para llevar acabo ciertas acciones es necesario implementar otras antes; ya sean requisitos épicos, historias de usuarios o casos de aceptación.

### **1. Interdependencias entre Requisitos Épicos**
- **RE1 (Comprar) ↔ RE2 (Buscar)**: La búsqueda (RE2) es prerrequisito para encontrar productos para comprar (RE1)
- **RE1 (Comprar) ↔ RE3 (Seguro)**: Las compras requieren seguridad en datos y pagos
- **RE1 (Comprar) ↔ RE4 (Usuarios)**: Necesita usuarios registrados para completar compras
- **RE4 (Usuarios) ↔ RE6 (Reproducir)**: Los usuarios personalizan su experiencia musical
- **RE7 (Estadísticas) ↔ RE8 (Merchandising)**: Las estadísticas mejoran la gestión del catálogo

### **2. Interdependencias Funcionales Críticas**

#### **FLUJO DE COMPRA (RE1)**
```
HU01 (Visualizar) → HU02 (Pagos) → HU04 (Notificar)
     ↓
HU03 (Reseñas) → Influencia en decisión de compra
```

#### **FLUJO DE USUARIO (RE4)**
```
HU11 (Crear cuenta) → HU12 (Editar) → HU16 (Perfil)
     ↓
HU15 (Géneros) → Personaliza RE2 (Búsquedas) y RE6 (Reproducción)
```

### **3. Dependencias Técnicas Específicas**

#### **BASES DE DATOS**
- **CA06** (Reseñas) depende de **CA31** (Géneros musicales) - estructura de productos
- **CA14** (Búsquedas recientes) depende de **CA21** (Credenciales usuarios)
- **CA45** (Estadísticas uso) depende de **CA21** (Tabla usuarios)

#### **APIs Y SERVICIOS EXTERNOS**
- **CA04** (APIs pagos) → **CA05** (Testing APIs) → **CA22** (Seguridad pagos)
- **CA46** (Monitorización) → **CA47** (Lansweeper) → **CA49** (Machine Learning)

#### **INTERFAZ DE USUARIO**
- **CA00** (Grid compra) ↔ **CA50** (Grid merchandising) - Componente reutilizable
- **CA34** (Notificaciones) ↔ **CA09** (Control errores) - Sistema de notificaciones unificado

### **4. Dependencias de Implementación**

#### **PRIORIDADES DE DESARROLLO**
1. **CORE**: RE4 (Usuarios) + RE3 (Seguridad) → Fundamentales para otros RE
2. **BÚSQUEDA**: RE2 (Buscar) → Requerido para RE1 (Comprar) y RE8 (Merchandising)
3. **COMPRA**: RE1 (Comprar) → Depende de RE2, RE3, RE4
4. **EXPERIENCIA**: RE6 (Reproducir) + RE5 (Notificaciones) → Mejoran engagement

### **5. Dependencias de Datos**
```
Tabla Usuarios (CA21) 
    → Búsquedas recientes (CA14)
    → Estadísticas (CA45)
    → Personalización (CA31, CA33)

Tabla Productos (CA06) 
    → Reseñas (CA07, CA08)
    → Stock (CA54)
    → Ventas (CA19)
```

### **6. Posibles Conflictos/Cruces**

#### **NOTIFICACIONES DUPLICADAS**
- **CA10** (Personalizar notificaciones) vs **CA34** (Personalizar notificaciones) - Misma funcionalidad en diferentes HUs

#### **GESTIÓN DE FILTROS**
- **CA53** (Filtros productos) podría consolidar: CA11, CA12, CA15, CA16, CA17, CA18, CA19

## 🎯 RECOMENDACIONES DE IMPLEMENTACIÓN

1. **Comenzar con RE4 + RE3** (Usuarios y Seguridad) - Base fundamental
2. **Desarrollar componentes reutilizables**:
   - Sistema de grid (CA00/CA50)
   - Motor de búsqueda (RE2)
   - Sistema de notificaciones (CA10/CA34)
3. **Gestionar dependencias APIs** externas temprano (pagos, monitorización)
4. **Consolidar funcionalidades duplicadas** antes de implementación

¿Te gustaría que profundice en alguna de estas interdependencias o que analice las dependencias técnicas específicas de algún requisito en particular?


