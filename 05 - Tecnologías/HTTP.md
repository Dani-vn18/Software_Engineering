---
tipo: tecnologia
dominio: internet-y-redes
nivel: basico
estado: revisado
concepto_principal: comunicación request/response en la web
prerrequisitos:
  - "[[Cliente y servidor]]"
  - "[[TCP]]"
alternativas:
  - "[[WebSocket]]"
  - mensajería asíncrona
relacionados:
  - "[[Request]]"
  - "[[Response]]"
  - "[[Headers]]"
  - "[[Body]]"
  - "[[HTTP Methods]]"
  - "[[Status Codes]]"
  - "[[TLS]]"
  - "[[HTTPS]]"
  - "[[Cookies]]"
  - "[[Sessions]]"
---

# HTTP

## 🎯 Resumen rápido

> **HTTP → protocolo de aplicación que define solicitudes, respuestas y su semántica para intercambiar recursos y acciones en la web.**

## ❓ ¿Qué problema ayuda a resolver?

Un [[Cliente y servidor|cliente]] y un servidor pueden conectarse mediante la red, pero todavía necesitan reglas compartidas para expresar qué se solicita, qué metadatos acompañan el mensaje y cuál fue el resultado.

Sin un protocolo común, cada aplicación tendría que inventar su propio formato y comportamiento para operaciones web básicas.

## 💡 Idea antes del nombre técnico

El cliente envía un mensaje que describe una intención y un destino. El servidor responde con un resultado, metadatos y, cuando corresponde, contenido.

Ambos pueden evolucionar internamente mientras respeten el significado acordado de esos mensajes.

## 🧠 ¿Qué concepto implementa?

HTTP implementa un modelo estandarizado de **request/response para la web**. Define elementos como:

- [[HTTP Methods|método]] y objetivo de la solicitud;
- versión del protocolo;
- [[Headers|headers]];
- [[Body|body]] opcional;
- [[Status Codes|status code]] de la respuesta.

HTTP no obliga a usar JSON ni a diseñar una [[API REST]]. Puede transportar HTML, imágenes, archivos, streams y muchos otros formatos.

En este contexto, un **resource** es aquello a lo que apunta la request; una **representation** son datos que expresan su estado en un formato concreto. Se introducen aquí solo para poder leer la semántica HTTP; su modelado profundo pertenece al módulo de APIs.

## ⚙️ ¿Cómo funciona?

Una interacción básica contiene un [[Request]] y un [[Response]]:

```http
GET /users/42 HTTP/1.1
Host: api.example.com
Accept: application/json
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id": 42, "name": "Ana"}
```

El método comunica la intención general; el objetivo identifica el recurso dentro del servidor; los headers aportan control, contexto y metadata; el body lleva contenido cuando existe; el status code resume el resultado.

HTTP se considera **stateless** respecto a la semántica de cada solicitud: el protocolo no exige conservar una sesión de aplicación entre requests. Una aplicación sí puede mantener estado explícito mediante mecanismos como [[Cookies]] y [[Sessions]], sin convertirlos en una propiedad implícita del protocolo.

### Versiones y transporte

- HTTP/1.1 suele usar [[TCP]] y permite reutilizar conexiones.
- HTTP/2 multiplexa varios streams, normalmente sobre una conexión TCP en la web.
- HTTP/3 usa QUIC sobre UDP.

La semántica principal de métodos, respuestas y headers se conserva entre versiones, aunque cambie la representación y el transporte.

## 🗺️ Dónde encaja

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Servidor HTTP

    C->>S: Request: método + objetivo + headers + body opcional
    S-->>C: Response: status + headers + body opcional
```

Cuando se usa [[HTTPS]], estos mensajes viajan protegidos por [[TLS]].

## ✅ Cuándo usarla

- Para sitios y aplicaciones web.
- Para APIs accesibles con herramientas e infraestructura ampliamente compatibles.
- Para descargas, formularios, documentos y transferencia de representaciones.
- Cuando el modelo request/response y sus extensiones cubren la interacción.
- Cuando se desea aprovechar cachés, proxies, autenticación y observabilidad del ecosistema web.

## 🚫 Cuándo NO usarla como única opción

- Cuando se necesita comunicación bidireccional continua y de muy baja latencia; [[WebSocket]] puede encajar mejor.
- Cuando productores y consumidores deben quedar desacoplados temporalmente mediante una cola o broker.
- Cuando una llamada local dentro del mismo proceso resuelve el problema sin red.
- Cuando el protocolo especializado de una base de datos o sistema ya ofrece la semántica requerida.

## ⚖️ Trade-offs y alternativas

| Enfoque | Ventaja | Coste o límite |
|---|---|---|
| HTTP request/response | Interoperabilidad, semántica conocida y gran ecosistema | Overhead de metadatos y dependencia de una respuesta o interacción web |
| [[WebSocket]] | Canal bidireccional persistente | Más estado de conexión y semántica de mensajes definida por la aplicación |
| Mensajería asíncrona | Desacoplamiento temporal y acumulación temporal de mensajes | Infraestructura y consistencia más complejas |

La independencia entre solicitudes facilita escalamiento y recuperación, pero el estado de sesión debe diseñarse explícitamente cuando el negocio lo necesita.

## ❌ Errores frecuentes

> **“HTTP es lo mismo que Internet o [[TCP]].”** HTTP aporta semántica de aplicación; puede apoyarse en distintos transportes según la versión.

> **“HTTP siempre usa JSON.”** El formato depende de los headers y del contrato de la aplicación.

> **“Usar HTTP convierte una API en REST.”** REST añade restricciones arquitectónicas; no basta con usar métodos HTTP.

> **“[[Webhook]] es una alternativa a HTTP.”** Un webhook es un patrón de notificación que normalmente usa una request HTTP; cambia quién inicia la interacción, no necesariamente el protocolo.

> **“HTTP y [[HTTPS]] tienen semánticas diferentes.”** HTTPS conserva la semántica HTTP y protege el canal con TLS.

> **“Stateless significa que el servidor no puede guardar datos.”** Significa que HTTP no exige una sesión implícita entre solicitudes; la aplicación puede mantener estado de negocio.

## 🔗 Prerrequisitos y relacionados

**Prerrequisitos:** [[Cliente y servidor]] y, para HTTP/1.1 o HTTP/2 en esta ruta, [[TCP]].

**Relacionados:** [[Request]], [[Response]], [[Headers]], [[Body]], [[HTTP Methods]], [[Status Codes]], [[TLS]], [[HTTPS]], [[Cookies]], [[Sessions]], [[API]] y [[API REST]].

## 🧭 Qué aprender después

1. [[Request]] y [[Response]]
2. [[HTTP Methods]] y [[Status Codes]]
3. [[Headers]] y [[Body]]
4. [[TLS]], [[HTTPS]], [[Cookies]] y [[Sessions]]
