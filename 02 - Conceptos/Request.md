---
tipo: concepto
dominio: internet-y-redes
nivel: basico
estado: revisado
prerrequisitos:
  - "[[HTTP]]"
relacionados:
  - "[[Response]]"
  - "[[Headers]]"
  - "[[Body]]"
  - "[[HTTP Methods]]"
  - "[[Cookies]]"
  - "[[Sessions]]"
  - "[[HTTPS]]"
---

# Request

## 🎯 Resumen rápido

> **Request → mensaje HTTP con el que un cliente expresa una intención sobre un destino.**

## ❓ ¿Qué problema resuelve?

El servidor necesita saber qué pretende el cliente, sobre qué destino actúa y qué información adicional acompaña la operación. Enviar bytes sin esa estructura obligaría a cada aplicación a inventar sus propias reglas.

## 💡 Idea antes del nombre técnico

El cliente prepara un mensaje estructurado: indica una intención, identifica el objetivo dentro del servidor y agrega contexto o contenido cuando hace falta. La request puede ser independiente o referenciar estado explícito, por ejemplo mediante un identificador de [[Sessions|sesión]].

## 🏷️ Nombre técnico

En [[HTTP]] este mensaje se llama **request** o solicitud.

## 🧠 Explicación sencilla

Una request incluye datos de control obligatorios:

- un [[HTTP Methods|método]], como GET o POST;
- un **request target**, que identifica el objetivo de la solicitud;
- la versión del protocolo en representaciones como HTTP/1.1.

También puede incluir [[Headers|header fields]] y [[Body|contenido]]. El request target no siempre es una URL completa: en HTTP/1.1 suele enviarse como path y query, mientras el host aparece en otro componente del mensaje.

## 🔬 ¿Qué ocurre realmente?

```http
POST /orders?notify=true HTTP/1.1
Host: api.example.com
Content-Type: application/json

{"product_id": 42, "quantity": 2}
```

- `POST` comunica la semántica general.
- `/orders?notify=true` es el request target de este ejemplo.
- `Host` y `Content-Type` son header fields.
- El JSON es contenido de la request.

El significado del contenido depende del método y del contrato de la aplicación. No todos los métodos ni todas las requests necesitan contenido.

## 🏗️ Dónde encaja

```text
Cliente → Request HTTP → Servidor → Response HTTP → Cliente
```

Con [[HTTPS]], la request conserva su semántica y viaja protegida en tránsito.

## ✅ Cuándo usarlo

- Para iniciar una interacción HTTP.
- Para consultar un recurso o solicitar una acción con semántica explícita.
- Para transportar condiciones, preferencias, credenciales o contenido mediante los componentes apropiados.
- Cuando el modelo request/response encaja con la interacción.

## 🚫 Cuándo NO usarlo como modelo único

- Cuando no hace falta comunicación de red y basta una llamada local.
- Cuando productor y consumidor deben quedar desacoplados temporalmente mediante mensajería.
- Cuando se necesita un canal bidireccional persistente; [[WebSocket]] puede ser más adecuado.
- No enviar secretos en el request target: puede aparecer en logs, historial y sistemas intermedios.

## ⚖️ Trade-offs y alternativas

| Decisión | Beneficio | Coste o límite |
|---|---|---|
| Request autocontenida | Intermediarios y servidores pueden interpretarla sin estado oculto | Repite contexto y metadatos |
| Contenido en el body | Admite estructuras grandes y formatos diversos | Requiere acordar formato y validación |
| Datos en el request target | Son apropiados para identificación y consulta | Pueden quedar expuestos en logs y tienen límites prácticos |
| Mensajería asíncrona | Desacopla disponibilidad y tiempo de procesamiento | Añade infraestructura y otra semántica de entrega |

Una request puede ser reenviada por el cliente o por infraestructura. Si el resultado quedó ambiguo, hay que saber si repetirla produciría un efecto adicional; esa propiedad se llama [[Idempotencia]] y depende también de la semántica del método.

## ❌ Errores conceptuales frecuentes

> **“Una request contiene siempre una URL completa.”** HTTP transmite un request target y datos de autoridad según la versión y forma del mensaje.

> **“Toda request necesita body.”** Muchas no llevan contenido; su necesidad depende del método y del caso.

> **“Enviar una request prueba que el servidor procesó la operación.”** Solo una [[Response]] o un mecanismo posterior puede informar el resultado.

> **“Request y [[Endpoint]] son lo mismo.”** La request es el mensaje; un endpoint identifica una capacidad expuesta por la aplicación.

## 🔗 Prerrequisitos y relacionados

**Prerrequisito:** [[HTTP]].

**Relacionados:** [[Response]], [[Headers]], [[Body]], [[HTTP Methods]], [[Cookies]], [[Sessions]], [[HTTPS]], [[Endpoint]] e [[Idempotencia]].

## 🧭 Qué aprender después

1. [[Response]]
2. [[HTTP Methods]]
3. [[Headers]]
