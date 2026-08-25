---
tipo: concepto
dominio: backend
nivel: basico
estado: revisado
prerrequisitos:
  - "[[HTTP]]"
  - "[[Request]]"
  - "[[Response]]"
  - "[[HTTP Methods]]"
relacionados:
  - "[[Headers]]"
  - "[[Body]]"
  - "[[Sessions]]"
  - "[[API REST]]"
---

# Status Codes

## 🎯 Resumen rápido

> **Status Codes → códigos de tres dígitos que describen el resultado de una request y orientan cómo interpretar la response.**

## ❓ ¿Qué problema resuelve?

El cliente necesita una señal interoperable para distinguir éxito, redirección, error propio de la request o fallo del servidor antes de interpretar detalles específicos del negocio.

## 💡 Idea antes del nombre técnico

La response comienza con una categoría breve y estándar. El cliente puede tomar una decisión general aunque no conozca todavía el formato exacto del contenido.

## 🏷️ Nombre técnico

Esa señal es el **HTTP status code**. Es un entero de tres dígitos entre 100 y 599. El primer dígito define su clase.

## 🧠 Explicación sencilla

| Clase | Significado general |
|---|---|
| `1xx` | Información provisional; el procesamiento continúa |
| `2xx` | La request fue recibida, entendida y aceptada correctamente |
| `3xx` | Hace falta otra acción, normalmente una redirección o uso de caché |
| `4xx` | La request no puede satisfacerse por una condición atribuible a ella o al cliente |
| `5xx` | El servidor no pudo completar una request aparentemente válida |

Ejemplos importantes:

- `200 OK`: la request tuvo éxito; el significado del contenido depende del método.
- `201 Created`: se crearon uno o más recursos.
- `202 Accepted`: se aceptó procesamiento, pero todavía no terminó.
- `204 No Content`: éxito sin contenido de respuesta.
- `400 Bad Request`: el servidor no puede procesar la request por sintaxis, delimitación del mensaje u otra forma inválida.
- `401 Unauthorized`: faltan credenciales de autenticación válidas; la response debe incluir al menos un desafío `WWW-Authenticate` aplicable.
- `403 Forbidden`: el servidor entendió la request, pero se niega a cumplirla; autenticarse de nuevo no necesariamente ayuda.
- `404 Not Found`: no se encontró una representación actual o el servidor no desea revelar que existe.
- `500 Internal Server Error`: una condición inesperada impidió completar la request.

## 🔬 ¿Qué ocurre realmente?

```http
HTTP/1.1 404 Not Found
Content-Type: application/problem+json

{"title": "Order not found", "order_id": 781}
```

El status code comunica la categoría HTTP. El contenido aporta detalle específico. El cliente debe interpretar ambos sin hacer que el body contradiga al status.

Una request puede recibir cero o más responses informativas `1xx` antes de una única response final de otra clase.

## 🏗️ Dónde encaja

```text
Request con método
→ Servidor interpreta y procesa
→ Response con status code + headers + contenido opcional
```

El método influye en el significado del status. Por ejemplo, el contenido de `200` no representa lo mismo para GET que para POST.

## ✅ Cuándo usarlos

- Para expresar el resultado HTTP general con un código estándar.
- Para que clientes, proxies y herramientas apliquen comportamiento interoperable.
- Para distinguir éxito inmediato, aceptación asíncrona, redirección y error.
- Para acompañar un error de aplicación con contenido estructurado y coherente.

## 🚫 Cuándo NO usarlos incorrectamente

- No devolver siempre `200` y esconder todos los fallos en el body.
- No inventar códigos fuera del rango válido para estados internos del negocio.
- No elegir un status solo por su nombre coloquial; debe respetarse su semántica completa.
- No asumir que todo `4xx` significa que una persona cometió un error.
- No incluir información sensible en el contenido de error.

## ⚖️ Trade-offs y alternativas

| Decisión | Beneficio | Coste o límite |
|---|---|---|
| Status estándar específico | Clientes e infraestructura entienden la categoría | Elegirlo exige comprender método y contexto |
| Código genérico + detalle en body | Contrato más simple inicialmente | Pierde semántica útil para intermediarios y observabilidad |
| Código de negocio dentro del contenido | Expresa casos propios del dominio | Debe permanecer coherente con el status HTTP |
| `202` para trabajo asíncrono | Evita mantener abierta una operación larga | Requiere mecanismo posterior de estado o notificación |

Los status codes son extensibles, pero un cliente desconocido solo puede confiar en la clase indicada por el primer dígito. Por eso conviene preferir códigos registrados y ampliamente comprendidos.

## ❌ Errores conceptuales frecuentes

> **“`401` significa autorización insuficiente.”** Indica falta de credenciales de autenticación válidas; `403` expresa una negativa del servidor a cumplir la request.

> **“`202` significa que el trabajo terminó bien.”** Solo confirma aceptación para procesamiento.

> **“Todo `2xx` debe incluir body.”** `204` no lleva contenido y otros éxitos pueden tener contenido de longitud cero según su semántica.

> **“El status code reemplaza el contrato de errores.”** Resume el resultado HTTP; el contenido puede aportar información segura y accionable.

> **“Una sesión vencida siempre corresponde a un status code único.”** HTTP no define el ciclo de vida de [[Sessions|una sesión]]. Si faltan credenciales válidas para un esquema de autenticación HTTP corresponde `401`; `403` significa que el servidor entendió la request pero se niega a cumplirla. Una aplicación web también puede definir una redirección u otra respuesta coherente con su contrato.

## 🔗 Prerrequisitos y relacionados

**Prerrequisitos:** [[HTTP]], [[Request]], [[Response]] y [[HTTP Methods]].

**Relacionados:** [[Headers]], [[Body]], [[Sessions]], [[API REST]] y [[Webhook]].

## 🧭 Qué aprender después

1. [[Headers]]
2. [[Body]]
3. [[TLS]]
