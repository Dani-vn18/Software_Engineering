---
tipo: concepto
dominio: backend
nivel: basico
estado: inicial
relacionados:
  - API REST
  - Endpoint
  - HTTP
---

# API

# 🎯 Resumen rápido

> **API → una forma organizada para que dos programas se comuniquen.**

# ❓ ¿Qué problema resuelve?

Dos aplicaciones necesitan intercambiar información o pedir acciones sin tener que conocer cómo funciona internamente la otra.

```text
Aplicación móvil
       ↓
      ???
       ↓
Backend
```

Necesitamos un **contrato de comunicación** entre ambas.

# 💡 Idea antes del nombre técnico

Imagina que una aplicación tiene un conjunto de puertas claramente identificadas.

Cada puerta permite pedir algo concreto:

- consultar usuarios,
- crear pedidos,
- registrar pagos,
- enviar mensajes.

La aplicación consumidora no necesita saber cómo está construido todo por dentro.

# 🏷️ Nombre técnico

Ese contrato de comunicación se conoce como **API — Application Programming Interface**.

# 🌎 Analogía

Una API se parece al **mesero de un restaurante**.

Tú no entras a la cocina ni necesitas conocer cómo funciona. Le dices al mesero qué necesitas usando opciones previamente definidas.

# 🗺️ Mapa visual

```mermaid
flowchart LR
    APP[Aplicación cliente]
    --> API[API]
    --> BACKEND[Backend]
    --> DB[(Base de datos)]
```

# 🔗 Conceptos relacionados

- [[API REST]]
- [[Endpoint]]
- [[Request]]
- [[Response]]
- [[HTTP]]
- [[Webhook]]

# 🧭 Qué aprender después

1. [[HTTP]]
2. [[Endpoint]]
3. [[API REST]]
