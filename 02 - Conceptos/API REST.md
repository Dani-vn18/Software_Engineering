---
tipo: concepto
dominio: backend
nivel: basico
estado: inicial
prerrequisitos:
  - API
  - HTTP
---

# API REST

# 🎯 Resumen rápido

> **API REST → tú preguntas; el servidor responde usando HTTP y recursos bien definidos.**

# ❓ ¿Qué problema resuelve?

Necesitamos una manera consistente de diseñar APIs para consultar, crear, modificar y eliminar información a través de la web.

# 💡 Idea antes del nombre técnico

En lugar de inventar una forma distinta de comunicarse para cada aplicación, utilizamos convenciones comunes:

- una dirección,
- una acción,
- datos enviados,
- una respuesta.

# 🧠 Explicación sencilla

Una API REST normalmente expone [[Endpoint|endpoints]] sobre recursos como usuarios, pedidos o productos.

Usa [[HTTP Methods|métodos HTTP]] como GET, POST, PUT, PATCH y DELETE.

# 🌎 Analogía

Piensa en un restaurante:

- recurso → plato,
- endpoint → lugar del menú donde encuentras el plato,
- GET → consultar,
- POST → pedir algo nuevo,
- PUT/PATCH → modificar,
- DELETE → cancelar,
- status code → respuesta de la cocina.

# 🗺️ Mapa visual

```mermaid
flowchart LR
    CLIENT[Cliente]
    -->|HTTP Request| REST[API REST]
    --> BACKEND[Backend]
    --> DB[(Database)]

    DB --> BACKEND
    BACKEND -->|HTTP Response| REST
    REST --> CLIENT
```

# 🧩 Términos relacionados

- [[Endpoint]]
- [[Request]]
- [[Response]]
- [[HTTP Methods]]
- [[Status Codes]]
- [[Headers]]
- [[Body]]
- [[HTTP]]

# ❌ Errores conceptuales frecuentes

> Una API no es lo mismo que un endpoint.

> REST no significa simplemente usar JSON.

> HTTP y REST no son sinónimos.

# 🧭 Qué aprender después

1. [[Endpoint]]
2. [[Request]]
3. [[Response]]
4. [[Webhook]]

# 🧪 Laboratorio

- [[Laboratorio - API REST con FastAPI]]
