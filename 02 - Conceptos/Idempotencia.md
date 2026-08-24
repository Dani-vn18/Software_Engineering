---
tipo: concepto
dominio: backend
nivel: basico
estado: semilla
---

# Idempotencia

> **Idempotencia → procesar la misma operación varias veces sin duplicar su efecto final.**

## Problema

Un webhook puede ser reenviado.

Si recibes dos veces:

```text
pago_confirmado: 100000
```

no deberías registrar dos pagos distintos.

## Analogía

Presionar dos veces el botón del ascensor no debería crear dos ascensores.

## Relacionados

- [[Webhook]]
- [[Event]]
