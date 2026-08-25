---
tipo: concepto
dominio: internet-y-redes
nivel: basico
estado: revisado
prerrequisitos:
  - "[[HTTP]]"
  - "[[Request]]"
  - "[[Response]]"
  - "[[Headers]]"
  - "[[HTTPS]]"
relacionados:
  - "[[Sessions]]"
  - "[[API]]"
  - "[[Endpoint]]"
---

# Cookies

## 🎯 Resumen rápido

> **Cookie → pequeño dato que un user agent guarda para un sitio y devuelve en requests HTTP cuyo alcance coincide.**

## ❓ ¿Qué problema resuelve?

[[HTTP]] no exige recordar automáticamente una interacción anterior. Sin un mecanismo adicional, un servidor no puede pedirle al navegador que conserve un identificador o una preferencia y la envíe de nuevo en visitas posteriores.

Una aplicación web necesita continuidad para casos como reconocer una [[Sessions|sesión]], recordar idioma o mantener una preferencia pequeña sin incluir esos datos manualmente en cada enlace o [[Body|body]].

## 💡 Idea antes del nombre técnico

El servidor entrega al navegador una etiqueta pequeña junto con una [[Response]]. El navegador la guarda con reglas que delimitan dónde, cuándo y por qué canal puede devolverla. Cuando una [[Request]] futura coincide con esas reglas, el navegador adjunta la etiqueta automáticamente.

## 🏷️ Nombre técnico

Esa etiqueta se llama **HTTP cookie**. El servidor suele crearla o modificarla con el header `Set-Cookie`; el user agent la devuelve mediante el header `Cookie`.

Un **user agent** es el software que actúa en nombre de la persona, normalmente un navegador. Otros clientes HTTP no necesariamente almacenan cookies de forma automática.

## 🧠 Explicación sencilla

Una cookie tiene un nombre, un valor y atributos que controlan su alcance y ciclo de vida:

- sin `Domain`, la cookie es **host-only** y vuelve solo al host que la estableció; con un `Domain` válido también puede alcanzar subdominios compatibles;
- `Path` restringe las rutas donde puede enviarse;
- `Expires` o `Max-Age` define persistencia; sin ellos suele ser una **session cookie** del navegador;
- `Secure` permite enviarla solo mediante canales seguros como [[HTTPS]];
- `HttpOnly` impide que scripts del navegador lean la cookie mediante las APIs habituales;
- `SameSite` limita parte del envío en contextos entre sitios.

Estos atributos reducen exposición, pero no convierten el valor en secreto ni en dato confiable. El cliente controla su almacenamiento y puede borrarlo o alterarlo.

## 🔬 ¿Qué ocurre realmente?

El servidor establece una cookie en una response:

```http
HTTP/1.1 200 OK
Set-Cookie: session_id=8f31...; Path=/; Secure; HttpOnly; SameSite=Lax
```

Después, si el destino y los atributos coinciden, el navegador la devuelve:

```http
GET /account HTTP/1.1
Host: example.com
Cookie: session_id=8f31...
```

```mermaid
sequenceDiagram
    participant B as Navegador
    participant S as Servidor

    B->>S: Request sin cookie
    S-->>B: Response + Set-Cookie
    Note over B: Guarda valor y atributos
    B->>S: Request posterior + Cookie
    S-->>B: Response asociada al contexto
```

El user agent no devuelve `Set-Cookie` ni sus atributos dentro del header `Cookie`: envía únicamente los pares nombre/valor que coinciden con la request. Por ello, el servidor no puede deducir de `Cookie` el `Path`, la expiración o los flags con los que almacenó cada valor. Además, varias cookies pueden compartir nombre si su `Domain` o `Path` difiere, por lo que el nombre por sí solo no define su identidad completa.

## 🏗️ Dónde encaja

```text
Response: Set-Cookie
        ↓
User agent almacena nombre, valor y atributos
        ↓
Request compatible: Cookie
        ↓
Servidor interpreta el valor según su contrato
```

Una cookie suele transportar un identificador opaco para [[Sessions|una sesión]], no todo el estado de la aplicación. También puede contener estado autocontenido si se protege su integridad y, cuando sea sensible, su confidencialidad; esa decisión cambia los trade-offs de tamaño, revocación y exposición.

## ✅ Cuándo usarlas

- Para que un navegador adjunte automáticamente un identificador de sesión a requests compatibles.
- Para preferencias pequeñas vinculadas a un sitio, como idioma o consentimiento.
- Cuando los atributos de alcance y seguridad del mecanismo web son útiles.
- Para valores pequeños que el servidor trata como entrada no confiable y valida en cada uso.

## 🚫 Cuándo NO usarlas

- No guardar contraseñas, secretos sin protección ni información sensible en texto claro.
- No transportar objetos grandes o estado de negocio completo; los navegadores imponen límites prácticos de tamaño y cantidad.
- No asumir que `Secure` cifra la cookie almacenada o que `HttpOnly` evita todos los ataques.
- No usar una cookie como prueba suficiente de autorización; el servidor debe validar el contexto asociado.
- No depender de cookies si el cliente no es un user agent que las gestione o si el contrato requiere credenciales explícitas por request.

## ⚖️ Trade-offs y alternativas

| Enfoque | Ventaja | Coste o límite |
|---|---|---|
| Cookie con identificador opaco | Valor pequeño y revocación central desde [[Sessions|la sesión]] | Requiere estado o consulta en el servidor |
| Cookie con estado autocontenido protegido | Reduce consultas a un almacén de sesión | Tiene límites de tamaño y revocación más difícil |
| Storage del navegador | No se adjunta automáticamente a cada request | El código debe leerlo y decidir cómo transmitirlo; cambia la exposición a scripts |
| Credencial explícita por request | Contrato claro para clientes no navegador | El cliente debe almacenarla y adjuntarla correctamente |

El envío automático simplifica la continuidad, pero también exige considerar **CSRF (Cross-Site Request Forgery)**: otro sitio puede inducir al navegador a enviar una request con cookies adjuntas automáticamente. `SameSite` reduce parte de ese riesgo, pero no reemplaza por sí solo una defensa completa.

## ❌ Errores conceptuales frecuentes

> **“Cookie y [[Sessions|sesión]] son lo mismo.”** La cookie es un mecanismo de almacenamiento y transporte del user agent; una sesión es contexto de aplicación entre interacciones.

> **“Toda cookie desaparece al cerrar el navegador.”** Solo las cookies sin persistencia explícita se tratan como session cookies, y la restauración de sesión del navegador puede afectar el momento real de eliminación.

> **“`HttpOnly` cifra el valor.”** Impide el acceso mediante APIs habituales de scripts; no cifra ni evita que el navegador envíe la cookie.

> **“`Secure` hace confiable el contenido.”** Restringe el envío a un canal seguro, pero el servidor todavía debe validar el valor.

> **“`Path` es una frontera de seguridad entre aplicaciones del mismo host.”** Controla el envío, pero no ofrece aislamiento fuerte frente a código que comparte el mismo origen.

## 🔗 Prerrequisitos y relacionados

**Prerrequisitos:** [[HTTP]], [[Request]], [[Response]], [[Headers]] y [[HTTPS]].

**Relacionados:** [[Sessions]], [[API]] y [[Endpoint]].

## 🧭 Qué aprender después

1. [[Sessions]]
2. [[API]]
3. [[Endpoint]]
