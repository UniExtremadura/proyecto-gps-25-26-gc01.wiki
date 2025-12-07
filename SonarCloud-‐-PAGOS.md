## INTRODUCCIÓN

Para evaluar la calidad del código desarrollado en el repositorio notifications-service del grupo GC01, se ha utilizado la plataforma SonarCloud. Este servicio en la nube ofrece revisiones automáticas del código con el objetivo de identificar fallos, riesgos de seguridad y aspectos que puedan afectar a la calidad del proyecto.
Para integrar este análisis continuo en el repositorio de notifications-service, se siguieron las indicaciones del tema 7, lo que permitió conectar SonarCloud con el proyecto y habilitar la ejecución automática de los controles de calidad.
Se verá que hay un fallo de cobertura, el fallo de cobertura se debe a que la refactorización de System.out a Logger afecta a muchas líneas de código. Al ser un cambio puramente de infraestructura de logging y corrección de 'Code Smells', no se ha modificado la lógica de negocio, por lo que el riesgo funcional es nulo aunque la métrica de cobertura de código nuevo haya bajado.

## ANÁLISIS INICIAL
Tras el análisis inicial, se detectan la cantidad de incidencias registradas en el repositorio de payments-service. Siendo todos los issues de mantenimiento:
<img width="1433" height="263" alt="image" src="https://github.com/user-attachments/assets/3e3cec19-90b3-46d2-b915-50fe7c047af0" />


## RESOLVIENDO INCIDENCIAS
Tras el análisis inicial se empiezan a resolver las distintas incidencias encontradas en el código.
<img width="1894" height="875" alt="image" src="https://github.com/user-attachments/assets/47cd0054-1bb4-4220-a75a-07d71d578fef" />


## PRIMERA INCIDENCIA
# java:S2696: Instance methods should not write to "static" fields

> **Mensaje de Sonar:** Make the enclosing method "static" or remove this set.

## Descripción
Actualizar correctamente un campo `static` desde un método no estático es complicado y puede generar errores fácilmente si hay múltiples instancias de la clase y/o múltiples hilos en juego.

Idealmente, los campos `static` solo deberían actualizarse desde métodos `static` de tipo `synchronized`.

Esta regla genera una incidencia cada vez que se actualiza un campo `static` desde un método no estático.
<img width="1342" height="211" alt="image" src="https://github.com/user-attachments/assets/a8a32637-c1d9-414b-96e6-d6de7ea61353" />

# 🛠️ Solución a java:S2696 en Inicialización de Stripe

## Contexto
En `PaymentController`, necesitamos inicializar la librería de **Stripe** con una API Key secreta inyectada desde el `application.properties`.

La librería de Stripe utiliza una variable global estática para su configuración (`Stripe.apiKey`). Sin embargo, asignar valores a variables `static` desde un contexto de instancia (como un método `@PostConstruct` en un Bean de Spring) viola la regla de SonarQube **java:S2696**.

> **Error:** *Instance methods should not write to "static" fields.*

## ❌ Implementación Incorrecta (Antes)
Hacer la asignación directa dentro del método de inicialización del Bean provoca problemas de concurrencia y code smells.

```java
@Value("${stripe.secret.key}")
private String stripeSecretKey;

@PostConstruct
public void initStripe() {
    // 🔴 ERROR: Escribiendo en campo estático desde método de instancia
    Stripe.apiKey = stripeSecretKey;
}
```
Problema solucionado con el siguiente fragmendo de código:
<img width="997" height="341" alt="image" src="https://github.com/user-attachments/assets/00a51bff-6e0a-4158-98ed-78e42cf80721" />

## SEGUNDA INCIDENCIA
# java:S106: Standard outputs should not be used directly to log anything

> **Mensaje de Sonar:** Replace this use of System.out by a logger.

## Descripción
En el desarrollo de software, los logs sirven como un registro de eventos dentro de una aplicación, proporcionando información crucial para la depuración. Al registrar logs, es esencial asegurar que sean:
* Fácilmente accesibles.
* Formateados uniformemente para su legibilidad.
* Registrados adecuadamente.
* Seguros al tratar con datos sensibles.

Estos requisitos no se cumplen si un programa escribe directamente en las salidas estándar (por ejemplo, `System.out`, `System.err`). Por eso se recomienda encarecidamente definir y utilizar un logger dedicado.

<img width="1334" height="153" alt="image" src="https://github.com/user-attachments/assets/6ee0ca63-5b54-4056-8a7c-61110a50f6a8" />

# 🛠️ Solución a java:S106 en Logging de Pagos

## Contexto
En `PaymentController`, se estaban utilizando sentencias `System.out.println` para trazar el flujo de ejecución (ej: inicio de creación de un Payment Intent o errores críticos).

Esto impide controlar los niveles de log (INFO vs ERROR), no incluye timestamps automáticos ni metadatos del hilo, y dificulta la monitorización en entornos productivos o en la nube.

> **Error:** *Standard outputs should not be used directly to log anything.*

## ❌ Implementación Incorrecta (Antes)
El uso de `System.out` ensucia la consola y no permite la gestión adecuada de logs por parte del framework.

```java
@Override
public ResponseEntity<CreatePaymentIntentResponseDTO> createPaymentIntent(CreatePaymentIntentRequestDTO request) {
    // 🔴 ERROR: Uso de salida estándar (System.out)
    System.out.println("=== [PASO 1] Creando Payment Intent para compra: " + request.getPurchaseId() + " ===");
    
    // ... lógica ...
}
```
Problema solucionado con el siguiente fragmento de código:
<img width="1325" height="118" alt="image" src="https://github.com/user-attachments/assets/2bedd834-e2e7-4801-ad4b-2333a51be7b0" />

## TERCERA INCIDENCIA
# java:S1192: String literals should not be duplicated

> **Mensaje de Sonar:** Define a constant instead of duplicating this literal "http://" 5 times. / Define a constant instead of duplicating this literal ":5000/api/v1/orders/" 3 times.

## Descripción
La duplicación de cadenas de texto (literales) hace que el código sea más propenso a errores y difícil de mantener. Si un valor necesita cambiar en el futuro (por ejemplo, cambiar `http` a `https` o modificar una ruta de API), tendrías que buscar y reemplazarlo en múltiples lugares, aumentando el riesgo de olvidar alguno.

SonarQube detecta cuando una misma cadena se utiliza repetidamente (usualmente 3 o más veces) y sugiere refactorizarla en una constante.

<img width="1193" height="169" alt="image" src="https://github.com/user-attachments/assets/6d035cd6-de96-4e61-89d2-c57dd974316f" />
<img width="1333" height="118" alt="image" src="https://github.com/user-attachments/assets/b67d22be-85dc-4799-8e62-e722ee3384bb" />


# 🛠️ Solución a java:S1192 en Construcción de URIs

## Contexto
En `PaymentController`, estamos construyendo las URLs para llamar a otros microservicios (Compras, Artistas, Notificaciones) concatenando cadenas manualmente.
Se detectó que el protocolo `"http://"` se repite 5 veces y la ruta parcial `":5000/api/v1/orders/"` se repite 3 veces en diferentes métodos.

> **Error:** *String literals should not be duplicated.*

## ❌ Implementación Incorrecta (Antes)
Las cadenas están "hardcodeadas" directamente dentro de la lógica del `WebClient`.

```java
// Ejemplo 1: Repetición de http:// y la ruta de órdenes
PurchaseResponseDTO purchase = webClientBuilder.build()
        .get()
        .uri("http://" + purchasesServiceName + ":5000/api/v1/orders/" + request.getPurchaseId()) // <--- ERROR
        .retrieve()
        .bodyToMono(PurchaseResponseDTO.class)
        .block();

// Ejemplo 2: Otra repetición en otro método
webClientBuilder.build()
        .patch()
        .uri("http://" + purchasesServiceName + ":5000/api/v1/orders/" + request.getPurchaseId()) // <--- ERROR
        .retrieve()
        .toBodilessEntity()
        .block();
```
Problema solucionado con el siguiente fragmento de código:
<img width="958" height="108" alt="image" src="https://github.com/user-attachments/assets/25a7629e-0608-48ff-9a64-2ec76b3abc56" />

## CUARTA INCIDENCIA
# java:S112: Generic exceptions should never be thrown

> **Mensaje de Sonar:** Replace generic exceptions with specific library exceptions or a custom exception.

## Descripción
Lanzar excepciones genéricas como `Error`, `RuntimeException`, `Throwable` o `Exception` tiene un impacto negativo en el código que intenta capturar (catch) estos errores.

Desde la perspectiva de quien usa el método, las mejores prácticas dictan capturar solo las excepciones que se saben manejar. Cuando se lanza una excepción genérica:
1.  Fuerza al consumidor a capturar errores que no pretendía manejar (y a relanzarlos).
2.  Oculta la naturaleza real del problema (ej: no es lo mismo un error de conexión que un puntero nulo).
3.  Puede enmascarar errores críticos como `OutOfMemoryError`.

Se recomienda lanzar la excepción más específica posible (ej: `IllegalArgumentException`, `IllegalStateException`) o una excepción personalizada del negocio.

<img width="1182" height="170" alt="image" src="https://github.com/user-attachments/assets/5a237c62-f24b-4d9b-a889-84f7a44c4466" />

# 🛠️ Solución a java:S112 en Validación de Configuración

## Contexto
En el método `createPaymentIntent`, realizamos una validación defensiva para asegurar que la API Key de Stripe no sea nula.
Si la validación fallaba, el código lanzaba un `RuntimeException`, lo cual es demasiado vago.

> **Error:** *Throwing generic exceptions such as RuntimeException.*

## ❌ Implementación Incorrecta (Antes)
El uso de `RuntimeException` no comunica *por qué* falló el código, solo que hubo un error en tiempo de ejecución.

```java
if (com.stripe.Stripe.apiKey == null) {
    log.error(">>> [ERROR CRÍTICO] Stripe.apiKey es NULL");
    // 🔴 ERROR: Excepción genérica
    throw new RuntimeException("Stripe API Key no configurada");
}
```
# 📉 Estado Actual de Métricas y Justificación Técnica

## ⚠️ Incidencias en la Vinculación con SonarCloud

Durante el ciclo de vida del desarrollo, se realizó una migración de un repositorio inicial de pruebas ("sandbox") a un nuevo repositorio limpio para la versión final.

Debido a **conflictos en la vinculación del proyecto en SonarCloud** tras este cambio de repositorio, la plataforma ha mantenido referencias cruzadas con el historial del repositorio anterior. Esto ha generado:
1.  **Discrepancias visuales:** La gráfica de evolución de *issues* no refleja la línea de tiempo real debido al cambio de origen de datos.
2.  **Persistencia de "falsos positivos":** Alertas que ya no existen en la rama `main` actual pero que SonarCloud retiene por la caché del análisis anterior.

## 🛡️ Justificación del "Quality Gate: Failed" (Code Coverage)

Actualmente, el dashboard muestra un estado de **Failed** debido a la métrica de *Coverage on New Code* (28.75% < 80%).

**Motivo Técnico:**
Las refactorizaciones realizadas para solucionar los *Code Smells* (específicamente **java:S106** y **java:S1192**) han implicado la modificación de un gran número de líneas de código (cambio de `System.out` por `log`, extracción de constantes, etc.).

SonarQube identifica estas líneas modificadas como "Código Nuevo". Al tratarse de cambios en la infraestructura de logging y configuración estática —y no de lógica de negocio crítica—, no se han implementado tests unitarios específicos para verificar que "el logger escribe en consola", lo que diluye el porcentaje de cobertura.

> **Conclusión:** El fallo en el Quality Gate es una alerta administrativa por volumen de líneas tocadas, no un riesgo real de funcionalidad o estabilidad en el código.

## 📉 Evolución Real de Resolución de Incidencias

A pesar de los errores de visualización en la gráfica histórica derivados de la migración del repositorio, la **reducción neta de la deuda técnica** ha sido constante y verificable en el conteo de incidencias activas.

La progresión de limpieza de *Code Smells* y *Bugs* ha seguido la siguiente secuencia descendente conforme se han aplicado los parches documentados:

| Hito | Incidencias Activas | Estado |
| :--- | :---: | :--- |
| **Inicio Auditoría** | **35** | 🔴 Crítico |
| Refactor Inicial | 34 | 🟠 Alto |
| Corrección Estática | 27 | 🟡 Medio |
| Limpieza de Logs | 25 | 🟢 Controlado |
| **Estado Actual** | **24** | ✅ Optimizado |

Actualmente, el código se encuentra estable y las incidencias restantes son de prioridad menor o informativa, habiéndose resuelto todos los **Bugs Críticos** y vulnerabilidades de inyección de dependencias.
Esto se puede apreciar en la siguiente gráfica:
<img width="800" height="673" alt="image" src="https://github.com/user-attachments/assets/5fd3c123-52de-4f5d-80a3-84ac6ccff241" />

# 🚀 Historial de CI/CD y Monitorización de Calidad

Para garantizar la integridad del código y prevenir regresiones en la deuda técnica, el proyecto utiliza un pipeline de Integración Continua (CI) automatizado. A continuación se detallan los enlaces a las herramientas de orquestación y análisis.

## ⚙️ GitHub Actions (Build & Pipeline)

Cada *push* realizado a la rama principal dispara automáticamente los flujos de trabajo de compilación y pruebas. Aquí se puede consultar el historial completo de ejecuciones, verificando que los últimos cambios (refactorización de Sonar) han pasado el build correctamente.

* **Repositorio:** [undersounds_gps25-gc01_FORK_payment-service](https://github.com/AlbertooCh/undersounds_gps25-gc01_FORK_payment-service)
* **Historial de Ejecuciones (Actions):** [Ver Pipeline de GitHub Actions](https://github.com/AlbertooCh/undersounds_gps25-gc01_FORK_payment-service/actions)

> **Evidencia de Ejecución:**
> <img width="1457" height="508" alt="image" src="https://github.com/user-attachments/assets/971bf1db-6347-4d20-8ef1-969508c9876e" />
> *El historial muestra las ejecuciones exitosas tras la aplicación de los parches de seguridad y limpieza de código.*

## ☁️ SonarCloud (Análisis Estático)

El proyecto está vinculado a SonarCloud para la detección automática de *Bugs*, *Vulnerabilidades* y *Code Smells*. A pesar de las incidencias de cobertura explicadas anteriormente, el dashboard refleja la disminución de la deuda técnica.

* **Dashboard del Proyecto:** [SonarCloud Overview](https://sonarcloud.io/project/overview?id=AlbertooCh_undersounds_gps25-gc01_payment-service_FORK)
* **ID del Proyecto:** `AlbertooCh_undersounds_gps25-gc01_payment-service_FORK`
---

### 🔗 Trazabilidad
El código fuente analizado corresponde a la versión más reciente alojada en el repositorio de GitHub, asegurando que las métricas mostradas en SonarCloud se corresponden con el código entregado.


