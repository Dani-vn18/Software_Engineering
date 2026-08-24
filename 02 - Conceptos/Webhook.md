---
tipo: concepto
dominio: backend
nivel: basico
estado: inicial
prerrequisitos:
  - HTTP
  - Endpoint
---

# Webhook

# 🎯 Resumen rápido

> **Webhook → no preguntas constantemente; otro sistema te avisa cuando ocurre algo.**

# ❓ ¿Qué problema resuelve?

Supón que necesitas saber cuándo ocurre un pago.

Una solución sería preguntar cada pocos segundos:

```text
¿Ya pagó?
¿Ya pagó?
¿Ya pagó?
¿Ya pagó?
```

Eso es [[Polling]].

Un webhook cambia el modelo:

```text
Cuando ocurra el pago, avísame.
```

# 💡 Idea antes del nombre técnico

Le das a otro sistema una dirección de tu aplicación.

Cuando ocurre cierto [[Event|evento]], ese sistema envía automáticamente información a esa dirección.

# 🌎 Analogía

Es como pedirle a una tienda:

> No voy a llamar todos los días a preguntar si llegó mi paquete. Llámame cuando llegue.

# 🗺️ Mapa visual

```mermaid
flowchart LR
    SERVICE[Servicio externo]
    -->|Evento ocurre| WEBHOOK[Webhook Endpoint]
    --> APP[Tu aplicación]
    --> ACTION[Procesar acción]
```

# 🧩 Términos relacionados

- [[Event]]
- [[Payload]]
- [[Endpoint]]
- [[Request]]
- [[Idempotencia]]
- [[Polling]]
- [[HTTP]]

# ❌ Errores conceptuales frecuentes

> Un webhook normalmente también es un endpoint HTTP.

> Lo que cambia frente a una API tradicional es quién inicia la comunicación.

# 🧭 Qué aprender después

1. [[Event]]
2. [[Payload]]
3. [[Idempotencia]]
4. [[Polling]]
5. [[WebSocket]]

# 🧪 Laboratorio

- [[Laboratorio - Webhook con FastAPI]]
