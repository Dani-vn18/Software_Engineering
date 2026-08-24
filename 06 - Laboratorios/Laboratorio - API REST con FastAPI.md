---
tipo: laboratorio
tecnologia: FastAPI
conceptos:
  - API REST
  - Endpoint
  - Request
  - Response
---

# 🧪 Laboratorio — API REST con FastAPI

## Objetivo

Ver físicamente cómo un cliente hace una solicitud y un servidor responde.

## Instalar

```bash
pip install fastapi uvicorn
```

## Código

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/users/{user_id}")
def get_user(user_id: int):
    return {
        "id": user_id,
        "name": "Daniel"
    }
```

## Ejecutar

```bash
uvicorn main:app --reload
```

## Probar

Abre:

```text
http://127.0.0.1:8000/users/10
```

## Qué está ocurriendo

```mermaid
sequenceDiagram
    participant C as Cliente
    participant A as FastAPI

    C->>A: GET /users/10
    A-->>C: 200 + JSON
```

## Conceptos involucrados

- [[API REST]]
- [[Endpoint]]
- [[HTTP Methods]]
- [[Request]]
- [[Response]]
- [[Status Codes]]
