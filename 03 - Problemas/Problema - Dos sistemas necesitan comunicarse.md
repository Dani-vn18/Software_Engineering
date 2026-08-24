---
tipo: problema
dominio: internet-y-redes
nivel: fundamental
estado: semilla
---

# Problema — Dos sistemas necesitan comunicarse

## Situación

Una aplicación móvil necesita consultar y modificar datos que viven en un backend.

## Necesidad

Crear una forma organizada, estable y segura para intercambiar información.

## Conceptos que aparecen

```mermaid
flowchart LR
    PROBLEM[Dos sistemas necesitan comunicarse]
    ROLES[Cliente y servidor]
    LOCATION[IP y puerto; DNS si se usa un nombre]
    TRANSPORT[TCP]
    WEB[HTTP]
    SECURITY[TLS y HTTPS]
    API[API]

    PROBLEM --> ROLES
    ROLES --> LOCATION
    LOCATION --> TRANSPORT
    TRANSPORT --> WEB
    WEB --> SECURITY
    SECURITY --> API
```

## Relacionados

- [[Cliente y servidor]]
- [[IP]]
- [[Puerto]]
- [[DNS]]
- [[TCP]]
- [[TLS]]
- [[HTTPS]]
- [[API]]
- [[API REST]]
- [[Endpoint]]
- [[HTTP]]
