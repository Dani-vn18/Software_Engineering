---
tipo: concepto
dominio: internet-y-redes
nivel: basico
estado: revisado
prerrequisitos:
  - "[[HTTP]]"
  - "[[Request]]"
relacionados:
  - "[[HTTP Methods]]"
  - "[[Status Codes]]"
  - "[[Headers]]"
  - "[[Body]]"
  - "[[Cookies]]"
  - "[[HTTPS]]"
---

# Response

## 🎯 Resumen rápido

> **Response → mensaje HTTP con el que un servidor informa el resultado de una request y puede transferir contenido.**

## ❓ ¿Qué problema resuelve?

Después de recibir una [[Request]], el cliente necesita saber si el servidor la entendió, qué resultado produjo y si devuelve datos o instrucciones adicionales.

## 💡 Idea antes del nombre técnico

El servidor contesta con una señal breve sobre el resultado, agrega contexto y, cuando corresponde, incluye contenido. El cliente interpreta todo el mensaje, no solo un número.

## 🏷️ Nombre técnico

En [[HTTP]] este mensaje se llama **response** o respuesta.

## 🧠 Explicación sencilla

Una response contiene un [[Status Codes|status code]] y puede incluir [[Headers|header fields]] y [[Body|contenido]].

Una request puede recibir respuestas informativas `1xx` antes de una única respuesta final. La mayoría de las interacciones comunes muestran solo la respuesta final.

No toda response lleva contenido. Por ejemplo, las respuestas `1xx`, `204` y `304`, y las respuestas a HEAD, no transfieren contenido de representación.

## 🔬 ¿Qué ocurre realmente?

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /orders/781

{"id": 781, "status": "created"}
```

- `201` comunica que la operación creó uno o más recursos.
- `Location` puede identificar el recurso principal creado.
- `Content-Type` describe el formato del contenido.
- El JSON aporta una representación útil para el cliente.

El significado de una response depende conjuntamente del método de la request, el status code y los header fields.

## 🏗️ Dónde encaja

```text
Request → Servidor procesa o rechaza → Response
```

Una response puede indicar aceptación sin finalización, como `202 Accepted`. Por eso recibir una respuesta exitosa no siempre significa que todo trabajo posterior ya terminó.

## ✅ Cuándo usarlo

- Para cerrar o avanzar una interacción HTTP iniciada por una request.
- Para comunicar resultado mediante un status code estándar.
- Para devolver una representación, metadatos o ubicación de un recurso.
- Para indicar redirección, error o procesamiento pendiente.

## 🚫 Cuándo NO usarlo como señal suficiente

- No tratar cualquier `2xx` como prueba de que todo proceso asíncrono terminó.
- No depender solo del body e ignorar status y headers.
- No devolver siempre `200` cuando HTTP ya ofrece una semántica de error o redirección adecuada.
- No exponer detalles internos, credenciales o trazas sensibles en respuestas de error.

## ⚖️ Trade-offs y alternativas

| Decisión | Beneficio | Coste o límite |
|---|---|---|
| Status estándar + contenido | Separa resultado general de detalle específico | Cliente debe interpretar ambos coherentemente |
| Respuesta síncrona | Resultado inmediato y flujo simple | Mantiene al cliente esperando y puede agotar timeouts |
| `202 Accepted` + consulta posterior | Permite trabajo largo | Requiere un mecanismo para observar progreso o resultado |
| Notificación posterior | Evita polling continuo | Exige entrega, autenticidad y reintentos, por ejemplo con [[Webhook]] |

## ❌ Errores conceptuales frecuentes

> **“Una request produce exactamente una response.”** Puede haber respuestas informativas antes de una única respuesta final.

> **“Toda response tiene body.”** Algunos métodos y status codes no permiten contenido de representación.

> **“El status code contiene todo el detalle del negocio.”** Resume la semántica HTTP; el contrato de aplicación aporta detalle adicional.

> **“Response significa éxito.”** También comunica errores, redirecciones y resultados informativos.

## 🔗 Prerrequisitos y relacionados

**Prerrequisitos:** [[HTTP]] y [[Request]].

**Relacionados:** [[HTTP Methods]], [[Status Codes]], [[Headers]], [[Body]], [[Cookies]], [[HTTPS]], [[API REST]] y [[Webhook]].

## 🧭 Qué aprender después

1. [[HTTP Methods]]
2. [[Status Codes]]
3. [[Headers]]
