---
tipo: problema
dominio: backend
---

# Problema — Necesito saber cuándo ocurre algo

## Situación

Tu sistema necesita enterarse cuando otro servicio confirma un pago, recibe un mensaje o cambia un estado.

## Opción ingenua

Preguntar constantemente usando [[Polling]].

## Mejor idea en muchos casos

Permitir que el otro sistema te avise usando un [[Webhook]].

```mermaid
flowchart LR
    POLL[Preguntar constantemente]
    -->|alternativa| WEBHOOK[Webhook]
    --> EVENT[Event]
```
