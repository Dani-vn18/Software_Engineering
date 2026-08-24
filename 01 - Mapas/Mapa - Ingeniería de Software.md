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

## Módulo actual — Fundamentos de comunicación web

Este diagrama muestra dependencias pedagógicas, no una captura literal de todas las capas de red. Todos sus nodos de contenido ya tienen una nota navegable en la lista inferior.

```mermaid
flowchart LR
    PROBLEM[Dos sistemas necesitan comunicarse]
    CLIENT[Cliente y servidor]
    IP[IP]
    PORT[Puerto]
    DNS[DNS]
    TCP[TCP]
    HTTP[HTTP]
    MESSAGE[Request y Response]
    STRUCTURE[Headers y Body]
    SEMANTICS[HTTP Methods y Status Codes]
    TLS[TLS]
    HTTPS[HTTPS]
    API[API]

    PROBLEM --> CLIENT
    CLIENT --> IP
    IP --> PORT
    IP --> DNS
    PORT --> TCP
    DNS -.->|si se usa un nombre| TCP
    TCP --> HTTP
    HTTP --> MESSAGE
    MESSAGE --> STRUCTURE
    MESSAGE --> SEMANTICS
    HTTP -.->|después se estudia| TLS
    TLS --> HTTPS
    HTTPS -.->|siguiente módulo| API

    classDef existing fill:#ecfdf5,stroke:#047857,stroke-width:2px,color:#022c22

    class PROBLEM,CLIENT,IP,PORT,DNS,TCP,HTTP,MESSAGE,STRUCTURE,SEMANTICS,TLS,HTTPS,API existing
```

### Navegación disponible

- Problema: [[Problema - Dos sistemas necesitan comunicarse]].
- Roles y localización: [[Cliente y servidor]], [[IP]], [[Puerto]] y [[DNS]].
- Transporte y seguridad: [[TCP]], [[TLS]] y [[HTTPS]].
- Protocolo y mensajes: [[HTTP]], [[Request]], [[Response]], [[Headers]], [[Body]], [[HTTP Methods]] y [[Status Codes]].
- Continuación hacia backend: [[API]], [[Endpoint]] y [[API REST]].
- Ruta completa: [[Ruta - APIs y Comunicación]].

## Regla del mapa

Cada nodo puede convertirse en un capítulo propio y enlazar hacia conceptos relacionados.
