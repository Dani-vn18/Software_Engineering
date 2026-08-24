---
tipo: mapa
dominio: general
---

# 🗺️ Mapa de Ingeniería de Software

Este mapa funciona como visión general. No pretende contener todo desde el principio.

```mermaid
flowchart TD

    SOFTWARE[Ingeniería de Software]

    SOFTWARE --> FUND[Fundamentos]
    SOFTWARE --> WEB[Internet y Redes]
    SOFTWARE --> BACKEND[Backend]
    SOFTWARE --> DATA[Datos]
    SOFTWARE --> ARCH[Arquitectura]
    SOFTWARE --> CLOUD[Cloud y DevOps]
    SOFTWARE --> SECURITY[Seguridad]
    SOFTWARE --> AI[Inteligencia Artificial]

    WEB --> HTTP[HTTP]
    WEB --> DNS[DNS]
    WEB --> TCP[TCP]

    BACKEND --> API[API]
    BACKEND --> AUTH[Autenticación]
    BACKEND --> ASYNC[Procesamiento Asíncrono]

    API --> REST[API REST]
    API --> WEBHOOK[Webhook]
    API --> WS[WebSocket]

    DATA --> SQL[SQL]
    DATA --> DATABASES[Bases de Datos]
    DATA --> CACHE[Cache]

    ARCH --> MONOLITH[Monolito]
    ARCH --> MICROSERVICES[Microservicios]
    ARCH --> EVENTS[Event Driven]

    CLOUD --> DOCKER[Docker]
    CLOUD --> CICD[CI/CD]

    AI --> LLM[LLM]
    AI --> RAG[RAG]
    AI --> AGENTS[Agentes IA]
```

## Regla del mapa

Cada nodo puede convertirse en un capítulo propio y enlazar hacia conceptos relacionados.
