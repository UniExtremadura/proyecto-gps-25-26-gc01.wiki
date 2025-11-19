
<img width="1670" height="186" alt="image" src="https://github.com/user-attachments/assets/e69a23bb-8c0b-4c1b-b50f-e1f37700d703" />

Para cada caso de aceptación, de los que se componen las historias de usuario, se ha realizado un commit.
En medida de lo posible, la estructura seguida (de forma general) para nombrarlo ha sido la misma que el texto que se copia de JIRA al darle al botón de crear confirmación. Para mayor especificación, a cada commit se le añadió un comentario para describir su funcionalidad. 
Cuando se ejecuta el comando `git log`, la información de cada commit se presenta con la siguiente estructura básica:

#### 1. Hash (Identificador Único)

* **Formato:** Una cadena alfanumérica larga (ej: `0a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t`).
* **Descripción:** Es el **ID único** del commit. Es lo que se usa para referenciar el commit, moverse a él (`checkout`), o aplicar sus cambios en otro lugar.

#### 2. Autor

* **Formato:** `Author: Nombre del Autor <email@ejemplo.com>`
* **Descripción:** Indica quién realizó el cambio.

#### 3. Fecha

* **Formato:** `Date: Tue Oct 24 10:30:00 2023 +0100`
* **Descripción:** El momento en el que el commit fue creado y registrado.

#### 4. Mensaje (Subject y Body)

* **Formato:** Una o más líneas de texto, comenzando con una línea de asunto.
* **Descripción:**
    * **Línea de Asunto:** Es un resumen **conciso** del cambio (a menudo la primera línea).
    * **Cuerpo del Mensaje (Opcional):** Proporciona una explicación más detallada del **por qué** del cambio.

<h2>Registro de tiempo</h2>

<img width="1322" height="140" alt="image" src="https://github.com/user-attachments/assets/90d850e4-aa9b-4342-afaa-0400f6d110d6" />
Para facilitar la gestión y el seguimiento del tiempo dedicado a cada tarea, se registra el tiempo consumido directamente en la línea de asunto o en el cuerpo del mensaje del commit cuando este se realiza desde la terminal. El formato utilizado para el registro de tiempo es: #time <horas><unidad>. Este método permite tener un registro granular del esfuerzo empleado, directamente asociado a la confirmación de código.
Se intentó también hacer #close para tratar de registrar del commit que la tarea se finalizó, pero no fue posible hacerlo manualmente.


<h2>Árboles de commits por proyecto</h2>
Dichas ramas definen el orden y la rama en el que los commits de los proyectos han sido ejecutadas, así como las fusiones entre ramas (merge). La fecha en la que se tomaron estos datos fue el 19 de noviembre.
<h3>Servicio de órdenes</h3>
Servicio encargado de la gestión de compras.
<img width="1454" height="898" alt="image" src="https://github.com/user-attachments/assets/4b0e878e-8f12-4294-b6c3-f7e4e17146e9" />

<h3>Servicio de pagos</h3>
Servicio encargado de la gestión de pagos
<img width="1468" height="602" alt="image" src="https://github.com/user-attachments/assets/396ebeeb-46fa-4cb5-9d33-49b0a828fee2" />

<h3>Servicio de usuarios</h3>
Encargado de la gestión de usuarios
<img width="911" height="892" alt="image" src="https://github.com/user-attachments/assets/58d72f8b-7f4f-4d90-85c1-1bf0f2564635" />

<h3>Servicio de notificaciones</h3>
<img width="988" height="298" alt="image" src="https://github.com/user-attachments/assets/9feea078-a259-49e1-8944-6f0952bbf0de" />

<h3>Servicio de contenido</h3>
<img width="712" height="910" alt="image" src="https://github.com/user-attachments/assets/0ecdac55-3c6e-4d7d-9b34-76536008604a" />
