---
tipo: roadmap
estado: activo
---

# Roadmap

## Principio
No perseguir cantidad de notas.

La métrica principal es:

> ¿El mapa permite recorrer una idea desde el problema hasta una decisión técnica razonada?

## Fase 0 — Gobierno
- [x] AGENTS.md
- [x] Arquitectura del conocimiento
- [x] Estándar de contenido
- [x] Taxonomía inicial
- [x] Checklist de calidad
- [ ] Revisar plantillas
- [ ] Inicializar Git
- [ ] Ejecutar auditoría inicial con Codex

## Fase 1 — Fundamentos de comunicación web
Construir en este orden aproximado:

```text
Cliente/Servidor
→ IP/Puerto/DNS
→ TCP
→ HTTP
→ Request/Response
→ Headers/Body
→ API
→ Endpoint
→ API REST
→ Webhook/Polling/WebSocket
```

No introducir todavía Kafka, Kubernetes ni microservicios.

## Fase 2 — Persistencia
Database → Relational Database → SQL → Keys/Constraints → Index → Transaction → ACID.

## Fase 3 — Backend asíncrono
Trabajo lento → Background Job → Queue → Worker → Retry → Idempotency.

## Fase 4 — Arquitectura
Construir después de comunicación, datos y asincronía.

## Fase 5 — Cloud, DevOps y Observabilidad
Construir sobre sistemas ya comprendidos.

## Fase 6 — IA e Ingeniería de Agentes
Conectar LLM, RAG, Tools, Agents y MCP con fundamentos de software tradicionales.
