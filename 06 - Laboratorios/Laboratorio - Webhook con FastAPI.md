---
tipo: laboratorio
tecnologia: FastAPI
conceptos:
  - Webhook
  - Event
  - Payload
---

# 🧪 Laboratorio — Webhook con FastAPI

## Objetivo

Simular un endpoint que recibe automáticamente eventos de otro sistema.

## Código

```python
from fastapi import FastAPI, Request

app = FastAPI()


@app.post("/webhooks/events")
async def receive_webhook(request: Request):
    payload = await request.json()

    print("Evento recibido:")
    print(payload)

    return {"status": "ok"}
```

## Ejemplo de payload

```json
{
  "event": "payment.confirmed",
  "payment_id": 123,
  "amount": 100000
}
```

## Flujo

```mermaid
sequenceDiagram
    participant S as Servicio externo
    participant W as Tu webhook
    participant A as Aplicación

    S->>W: POST /webhooks/events
    W->>A: Procesar evento
    W-->>S: 200 OK
```

## Conceptos involucrados

- [[Webhook]]
- [[Event]]
- [[Payload]]
- [[Request]]
- [[Idempotencia]]
