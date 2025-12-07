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



