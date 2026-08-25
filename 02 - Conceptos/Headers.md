---
tipo: concepto
dominio: internet-y-redes
nivel: basico
estado: revisado
prerrequisitos:
  - "[[HTTP]]"
  - "[[Request]]"
  - "[[Response]]"
  - "[[HTTP Methods]]"
  - "[[Status Codes]]"
relacionados:
  - "[[Body]]"
  - "[[Cookies]]"
  - "[[Sessions]]"
  - "[[HTTPS]]"
---

# Headers

## 🎯 Resumen rápido

> **Headers → campos nombre/valor que describen, modifican o controlan la semántica de un mensaje HTTP.**

## ❓ ¿Qué problema resuelve?

El método, el destino y el status code no alcanzan para expresar formato, condiciones, autenticación, caché o preferencias. Incluir todo dentro del contenido mezclaría control del protocolo con datos de la aplicación.

## 💡 Idea antes del nombre técnico

Antes de leer o producir el contenido, los participantes intercambian campos pequeños con instrucciones y contexto. Cada nombre tiene una semántica definida que indica cómo interpretar su valor.

## 🏷️ Nombre técnico

HTTP llama **fields** a estos pares nombre/valor. Cuando aparecen antes del contenido se llaman **header fields**, habitualmente “headers”.

## 🧠 Explicación sencilla

Un header puede:

- describir el contenido: `Content-Type: application/json`;
- expresar preferencias: `Accept: application/json`;
- condicionar una operación: `If-None-Match: "abc"`;
- transportar credenciales: `Authorization: Bearer ...`;
- controlar caché: `Cache-Control: no-store`;
- intercambiar [[Cookies|cookies]] mediante `Set-Cookie` y `Cookie`;
- indicar ubicación: `Location: /orders/781`.

No todos son simples metadatos descriptivos: algunos cambian cómo debe procesarse la [[Request]] o interpretarse la [[Response]]. Los nombres no distinguen mayúsculas de minúsculas —son **case-insensitive**—, pero las reglas del valor dependen de cada field.

## 🔬 ¿Qué ocurre realmente?

```http
GET /reports/annual HTTP/1.1
Host: example.com
Accept: application/pdf
If-None-Match: "v7"
```

La request identifica un destino, prefiere PDF y pide reutilizar una copia local si todavía coincide con `"v7"`. El servidor podría responder `304 Not Modified` sin transferir nuevamente el contenido.

HTTP también admite **trailer fields** después del contenido en situaciones específicas. No deben confundirse con la sección inicial de headers.

## 🏗️ Dónde encaja

```text
Control de la request o response
→ Headers necesarios para interpretar o procesar
→ Contenido opcional
→ Trailers opcionales
```

En [[HTTPS]], los headers HTTP quedan protegidos una vez establecido el canal seguro, aunque la información necesaria para transportar la conexión no desaparece.

## ✅ Cuándo usarlos

- Para datos que afectan o describen la semántica HTTP.
- Para negociación de formato, condiciones, caché y autenticación HTTP.
- Para describir el [[Body|contenido]] sin mezclarlo con la representación.
- Para información transversal que intermediarios autorizados necesitan interpretar.

## 🚫 Cuándo NO usarlos

- No guardar contenido grande o estructuras de negocio completas en headers.
- No inventar un header si el protocolo ya define uno con la semántica necesaria.
- No asumir que todos los headers pueden combinarse o repetirse de la misma forma.
- No combinar varias líneas `Set-Cookie` como si fueran una lista común; este field tiene reglas especiales.
- No registrar indiscriminadamente `Authorization`, cookies u otros valores sensibles.
- No confiar en un header enviado por el cliente sin validarlo según el límite de confianza de la arquitectura.

## ⚖️ Trade-offs y alternativas

| Enfoque | Ventaja | Coste o límite |
|---|---|---|
| Header estándar | Interoperabilidad con clientes, servidores y proxies | Hay que respetar su semántica exacta |
| Header de aplicación | Extiende el contrato sin cambiar el contenido | Aumenta acoplamiento y puede perderse en intermediarios |
| Dato dentro del body | Adecuado para información de negocio estructurada | Intermediarios HTTP no pueden tratarlo como control genérico |
| Dato en el request target | Útil para identificar o parametrizar una consulta | Puede exponerse en logs y no sirve para toda semántica |

Los headers hacen extensible a HTTP, pero aumentan el tamaño de cada mensaje y pueden propagar información sensible a más componentes.

## ❌ Errores conceptuales frecuentes

> **“Los headers son solo etiquetas informativas.”** Algunos modifican precondiciones, caché, autenticación o selección de representación.

> **“El nombre distingue mayúsculas y minúsculas.”** Los field names de HTTP son case-insensitive.

> **“Todo valor enviado por un proxy es confiable.”** Solo debe confiarse en intermediarios y campos configurados explícitamente.

> **“`Content-Type` describe siempre lo que el receptor pidió.”** Describe el contenido enviado; `Accept` expresa una preferencia del cliente.

> **“Una cookie viaja dentro del body.”** El servidor la establece con `Set-Cookie` en la response y el navegador la devuelve con `Cookie` en requests que coinciden con su alcance.

## 🔗 Prerrequisitos y relacionados

**Prerrequisitos:** [[HTTP]], [[Request]], [[Response]], [[HTTP Methods]] y [[Status Codes]].

**Relacionados:** [[Body]], [[Cookies]], [[Sessions]], [[HTTPS]] y [[API REST]].

## 🧭 Qué aprender después

1. [[Body]]
2. [[HTTPS]]
3. [[Cookies]]
