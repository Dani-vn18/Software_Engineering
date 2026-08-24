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
relacionados:
  - "[[Payload]]"
  - "[[HTTP Methods]]"
  - "[[Status Codes]]"
  - "[[HTTPS]]"
---

# Body

## 🎯 Resumen rápido

> **Body → parte de un mensaje que transporta contenido opcional; puede ser texto, datos binarios o una representación estructurada.**

## ❓ ¿Qué problema resuelve?

Los datos principales de una operación no caben adecuadamente en el método, el request target, los headers o el status code. Hace falta una zona del mensaje para transferir una representación o información que debe procesarse.

## 💡 Idea antes del nombre técnico

Primero se describe cómo interpretar el mensaje; después, si la interacción lo necesita, se transporta el contenido. Es parecido a separar las instrucciones del paquete de lo que contiene, sin asumir que todo paquete lleva algo dentro.

## 🏷️ Nombre técnico

En el uso cotidiano se habla de **body** o cuerpo. Las especificaciones modernas de semántica HTTP usan **content** para los bytes útiles después de retirar el framing de la versión del protocolo.

En HTTP/1.1, “message body” puede incluir codificación de transferencia que no forma parte del contenido final. El **framing** son las reglas que delimitan y transportan el mensaje. En HTTP/2 y HTTP/3 esa representación en el wire usa frames. La aplicación suele recibir ya el contenido reconstruido.

## 🧠 Explicación sencilla

El contenido:

- es opcional;
- puede aparecer en una [[Request]] o [[Response]];
- obtiene su significado del método, status code y [[Headers|header fields]];
- no está limitado a JSON.

Ejemplos posibles: JSON, HTML, texto, una imagen, un PDF o bytes de otro formato.

## 🔬 ¿Qué ocurre realmente?

```http
HTTP/1.1 200 OK
Content-Type: image/png
Content-Length: 24831

...bytes de la imagen...
```

`Content-Type` describe la representación. El contenido son los bytes de la imagen. El framing determina cómo localizar su final en esa versión de HTTP.

El propósito depende del contexto: el contenido de una request POST contiene información para que el recurso la procese; el de una response `200` a GET suele representar el estado actual del recurso objetivo.

## 🏗️ Dónde encaja

```text
Request  = control + headers + contenido opcional
Response = control + headers + contenido opcional
```

[[Payload]] es un término más general para los datos útiles transportados por un mensaje o evento. En HTTP conviene hablar con precisión de content o body según la capa observada, no tratarlos como sinónimos universales.

## ✅ Cuándo usarlo

- Para enviar una representación o datos de negocio que deben procesarse.
- Para transferir formatos estructurados, texto o archivos.
- Cuando la semántica del método o status code admite contenido.
- Cuando los datos no pertenecen al request target ni a headers de control.

## 🚫 Cuándo NO usarlo

- No asumir que todas las requests o responses llevan contenido.
- No enviar contenido en GET esperando que todos los clientes, servidores e intermediarios le asignen semántica interoperable.
- No colocar en el body datos que un intermediario necesita como control HTTP estándar.
- No asumir que el body está protegido si no se usa [[HTTPS]] u otra protección adecuada.
- No cargar un cuerpo ilimitado en memoria sin límites de tamaño o streaming.

## ⚖️ Trade-offs y alternativas

| Decisión | Beneficio | Coste o límite |
|---|---|---|
| JSON | Legible y ampliamente interoperable | Verboso y no ideal para todos los datos binarios |
| Formato binario | Compacto y eficiente | Menos inspeccionable y requiere contrato compatible |
| Streaming o procesamiento por partes | Permite procesar contenido grande progresivamente | Complica errores, límites y reintentos |
| Datos en headers | Visibles para semántica HTTP e intermediarios | No son apropiados para contenido grande o de negocio |

El contenido permite contratos ricos, pero introduce costes de serialización, validación, memoria, ancho de banda y compatibilidad de formatos.

## ❌ Errores conceptuales frecuentes

> **“Body significa JSON.”** JSON es solo uno de muchos formatos posibles.

> **“Toda response exitosa contiene body.”** `204`, `304`, las respuestas `1xx` y las respuestas a HEAD no transfieren contenido de representación.

> **“Body y [[Payload]] siempre son idénticos.”** Payload es una idea general; body/content depende de la estructura y versión de HTTP observada.

> **“`Content-Type` cifra el contenido.”** Solo describe el media type; [[TLS]] aporta protección en tránsito.

## 🔗 Prerrequisitos y relacionados

**Prerrequisitos:** [[HTTP]], [[Request]], [[Response]] y [[Headers]].

**Relacionados:** [[Payload]], [[HTTP Methods]], [[Status Codes]], [[TLS]] y [[HTTPS]].

## 🧭 Qué aprender después

1. [[HTTP Methods]]
2. [[Status Codes]]
3. [[TLS]]
