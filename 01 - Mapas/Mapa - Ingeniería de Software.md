---
tipo: mapa
dominio: general
estado: revisado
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

    WEB --> WEBFOUND[Fundamentos de comunicación web]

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

## Módulo actual — Mensajes HTTP, Cookies y Sessions

Este diagrama muestra solo las relaciones necesarias para comprender el módulo. Los prerrequisitos de red completos y el orden lineal de estudio permanecen en [[Ruta - APIs y Comunicación]].

```mermaid
flowchart LR
    HTTP[HTTP]
    REQUEST[Request]
    RESPONSE[Response]
    METHODS[HTTP Methods]
    STATUS[Status Codes]
    HEADERS[Headers]
    BODY[Body]
    TLS[TLS]
    HTTPS[HTTPS]
    COOKIES[Cookies]
    SESSIONS[Sessions]

    HTTP --> REQUEST
    REQUEST --> RESPONSE
    REQUEST --> METHODS
    METHODS -.->|influye en| STATUS
    RESPONSE --> STATUS
    REQUEST --> HEADERS
    RESPONSE --> HEADERS
    HEADERS --> BODY
    HTTP --> TLS
    TLS --> HTTPS
    HEADERS --> COOKIES
    HTTPS --> COOKIES
    COOKIES --> SESSIONS

    classDef existing fill:#ecfdf5,stroke:#047857,stroke-width:2px,color:#022c22

    class HTTP,REQUEST,RESPONSE,METHODS,STATUS,HEADERS,BODY,TLS,HTTPS,COOKIES,SESSIONS existing
```

### Navegación disponible

- Problema: [[Problema - Dos sistemas necesitan comunicarse]].
- Roles y localización: [[Cliente y servidor]], [[IP]], [[Puerto]] y [[DNS]].
- Transporte y seguridad: [[TCP]], [[TLS]] y [[HTTPS]].
- Submódulo HTTP: [[HTTP]], [[Request]], [[Response]], [[HTTP Methods]], [[Status Codes]], [[Headers]], [[Body]], [[Cookies]] y [[Sessions]].
- Continuación hacia backend: [[API]], [[Endpoint]] y [[API REST]].
- Ruta completa: [[Ruta - APIs y Comunicación]].

## Regla del mapa

Cada nodo puede convertirse en un capítulo propio y enlazar hacia conceptos relacionados.
