---
tipo: concepto
dominio: internet-y-redes
nivel: basico
estado: revisado
prerrequisitos:
  - "[[HTTP]]"
  - "[[Request]]"
  - "[[Response]]"
  - "[[Cookies]]"
  - "[[HTTPS]]"
relacionados:
  - "[[Headers]]"
  - "[[API]]"
  - "[[Endpoint]]"
---

# Sessions

## 🎯 Resumen rápido

> **Session → contexto de aplicación que permite relacionar varias interacciones de un cliente durante un periodo limitado.**

## ❓ ¿Qué problema resuelve?

Cada [[Request]] HTTP puede interpretarse de forma independiente, pero muchas aplicaciones necesitan continuidad: reconocer un carrito, conservar un flujo de varios pasos o asociar requests posteriores con un contexto ya establecido.

Reenviar todo el estado en cada request puede exponer información, aumentar el tamaño de los mensajes y dificultar la revocación. Confiar solo en la conexión de red tampoco funciona: una persona puede abrir varias conexiones y estas pueden cerrarse o cambiar.

## 💡 Idea antes del nombre técnico

El servidor crea un expediente temporal y entrega al cliente un identificador difícil de adivinar. El cliente presenta ese identificador en interacciones posteriores; el servidor lo usa para recuperar y validar el contexto correspondiente.

El identificador y el estado no son necesariamente lo mismo. En el diseño más común, una [[Cookies|cookie]] lleva solo el identificador y el servidor conserva el estado de la sesión.

## 🏷️ Nombre técnico

Ese contexto se llama **session** o sesión de aplicación. Una **server-side session** mantiene el estado en el servidor o en un almacén compartido y usa un identificador opaco para localizarlo.

Una **session cookie**, en cambio, es simplemente una cookie sin expiración persistente explícita. Puede transportar un identificador de sesión, pero los dos términos no son equivalentes.

## 🧠 Explicación sencilla

Una sesión suele tener:

- un identificador aleatorio con suficiente entropía;
- estado asociado, como un carrito o identidad ya verificada;
- fecha de creación y límites de expiración;
- reglas para renovar, rotar e invalidar el identificador;
- un mecanismo para transportar el identificador, normalmente [[Cookies|una cookie]] protegida por [[HTTPS]].

[[HTTP]] puede seguir siendo stateless en su semántica: cada request contiene lo necesario para identificar su contexto. La aplicación construye estado entre requests al consultar la sesión.

## 🔬 ¿Qué ocurre realmente?

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Servidor
    participant ST as Almacén de sesiones

    C->>S: Request que inicia contexto
    S->>ST: Crear session_id y estado
    ST-->>S: Sesión creada
    S-->>C: Response + Set-Cookie: session_id
    C->>S: Request + Cookie: session_id
    S->>ST: Buscar y validar sesión
    ST-->>S: Contexto vigente
    S-->>C: Response según el contexto
```

Un ciclo habitual es:

1. crear la sesión y generar un identificador impredecible;
2. devolverlo mediante `Set-Cookie` con atributos como `Secure`, `HttpOnly` y `SameSite`;
3. recibirlo en el header `Cookie` de requests posteriores;
4. comprobar existencia, expiración y permisos asociados;
5. rotarlo cuando cambia el nivel de confianza y revocarlo al cerrar el contexto.

Las sesiones pueden tener expiración por inactividad y una duración absoluta. Ambas limitan cuánto tiempo sigue siendo útil un identificador robado. El almacén también necesita eliminar sesiones vencidas.

La aplicación debe comprobar y aplicar esos límites en el servidor. La expiración de la cookie del navegador ayuda a retirar el identificador del cliente, pero no reemplaza la invalidación de la sesión server-side.

## 🏗️ Dónde encaja

```text
Request + session_id
        ↓
Servidor valida el identificador
        ↓
Almacén recupera contexto temporal
        ↓
La aplicación autoriza o procesa
        ↓
Response y posible renovación de la sesión
```

En varias instancias de servidor, el estado puede residir en un almacén compartido o distribuirse con una estrategia explícita. Fijar cada cliente a una sola instancia simplifica algunas consultas, pero añade acoplamiento al balanceo y complica recuperación.

## ✅ Cuándo usarlas

- Cuando una aplicación web necesita continuidad controlada entre varias requests.
- Cuando se requiere revocar contexto desde el servidor antes de su expiración natural.
- Para carritos, asistentes de varios pasos o autenticación basada en sesión.
- Cuando el coste de mantener o consultar estado central es aceptable.

## 🚫 Cuándo NO usarlas

- No crear una sesión si cada operación puede ser realmente independiente.
- No usar el identificador como dato predecible, reutilizable indefinidamente o expuesto en URLs.
- No almacenar estado ilimitado ni objetos difíciles de versionar en la sesión.
- No depender de memoria local de una sola instancia si la aplicación distribuye requests sin afinidad ni almacén compartido.
- No tratar la existencia de una sesión como autorización automática para cualquier acción.

## ⚖️ Trade-offs y alternativas

| Enfoque | Ventaja | Coste o límite |
|---|---|---|
| Sesión server-side + cookie opaca | Revocación y estado sensible bajo control del servidor | Almacenamiento, limpieza y consulta adicional |
| Estado autocontenido firmado | Menos consultas y despliegue más distribuido | Revocación y rotación de claves más complejas; el contenido sigue visible si no se cifra |
| Credencial explícita y requests independientes | Encaja bien con clientes no navegador | El cliente gestiona credenciales y la revocación requiere otro diseño |
| Sin sesión | Menor estado operativo | El cliente debe reenviar el contexto necesario en cada interacción |

El estado central facilita invalidación, pero introduce disponibilidad y consistencia: si el almacén de sesiones falla, las requests que dependen de él también pueden fallar.

## ❌ Errores conceptuales frecuentes

> **“HTTP stateless prohíbe guardar sesiones.”** HTTP no exige una sesión implícita; una aplicación puede relacionar requests mediante datos explícitos como un identificador.

> **“Toda la sesión vive dentro de la [[Cookies|cookie]].”** En el patrón server-side, la cookie suele contener solo una referencia opaca.

> **“Cerrar sesión consiste únicamente en borrar la cookie.”** Una sesión server-side también debe invalidarse para que una copia del identificador no siga funcionando.

> **“`HttpOnly` evita CSRF.”** Reduce el acceso desde scripts, pero no evita el envío automático descrito en [[Cookies]]: el navegador todavía puede adjuntar la cookie a requests compatibles iniciadas desde otro sitio.

> **“Una sesión autenticada autoriza cualquier operación.”** La aplicación debe comprobar autorización para cada acción sensible.

## 🔗 Prerrequisitos y relacionados

**Prerrequisitos:** [[HTTP]], [[Request]], [[Response]], [[Cookies]] y [[HTTPS]].

**Relacionados:** [[Headers]], [[API]] y [[Endpoint]].

## 🧭 Qué aprender después

1. [[API]]
2. [[Endpoint]]
3. [[API REST]]
