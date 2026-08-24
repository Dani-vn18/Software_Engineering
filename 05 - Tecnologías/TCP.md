---
tipo: tecnologia
dominio: internet-y-redes
nivel: basico
estado: revisado
concepto_principal: transporte confiable y ordenado
prerrequisitos:
  - "[[IP]]"
  - "[[Puerto]]"
alternativas:
  - UDP
  - QUIC
relacionados:
  - "[[Cliente y servidor]]"
  - "[[HTTP]]"
  - "[[TLS]]"
---

# TCP

## 🎯 Resumen rápido

> **TCP → protocolo de transporte que ofrece entre dos extremos un flujo de bytes ordenado y confiable sobre la entrega best effort de IP.**

## ❓ ¿Qué problema ayuda a resolver?

[[IP]] puede perder, duplicar o desordenar paquetes. Muchas aplicaciones necesitan recibir todos los bytes en orden y controlar cuánto tráfico puede aceptar cada extremo sin implementar esas reglas desde cero.

Además, varios servicios y clientes comparten una misma red, por lo que la comunicación debe asociarse con direcciones y [[Puerto|puertos]] concretos.

## 💡 Idea antes del nombre técnico

Los extremos numeran lo que envían, confirman lo recibido y retransmiten lo que parece haberse perdido. También regulan la cantidad de datos en vuelo para no desbordar al receptor ni ignorar la congestión de la red.

La aplicación observa un flujo continuo de bytes. TCP se ocupa de reconstruirlo, pero no sabe dónde termina un mensaje de negocio y empieza el siguiente.

“Confiable” no significa que la conexión nunca falle ni que la entrega final esté garantizada a cualquier coste. TCP recupera pérdidas mientras puede; si deja de mantener la comunicación, informa el fallo y la aplicación debe decidir qué hacer.

## 🧠 ¿Qué concepto implementa?

TCP implementa **transporte orientado a conexión, confiable y ordenado**, junto con control de flujo y control de congestión.

## ⚙️ ¿Cómo funciona?

Antes de intercambiar datos, los extremos sincronizan estado mediante el **three-way handshake**:

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Servidor

    C->>S: SYN
    S-->>C: SYN + ACK
    C->>S: ACK
    C->>S: Flujo de bytes
```

Durante la conexión:

- los números de secuencia permiten reordenar bytes;
- los acknowledgements confirman recepción;
- las retransmisiones recuperan pérdidas detectadas;
- el control de flujo protege al receptor;
- el control de congestión ajusta el envío a las condiciones de red.

Al terminar, los extremos cierran la conexión y liberan estado. Una interrupción puede dejar incierto si la aplicación remota alcanzó a procesar los datos, aunque TCP los hubiera entregado al sistema operativo.

## 🗺️ Dónde encaja

```text
HTTP/1.1 o HTTP/2
        ↓
       TLS  (cuando se protege el canal)
        ↓
       TCP
        ↓
        IP
```

HTTP/3 usa QUIC sobre UDP y es una excepción importante, pero queda fuera del alcance actual.

## ✅ Cuándo usarla

- Cuando perder o reordenar bytes complicaría a la aplicación.
- Para protocolos como HTTP/1.1, HTTP/2 y muchos protocolos de bases de datos.
- Cuando una comunicación duradera se beneficia de control de flujo y congestión integrado.
- Como base de un canal [[TLS]] tradicional.

## 🚫 Cuándo NO usarla

- Cuando importa más recibir datos recientes que recuperar datos antiguos, como en ciertos medios en tiempo real.
- Cuando se necesita comunicación multicast o datagramas independientes.
- Cuando el coste de establecer y mantener una conexión no encaja con el caso de uso.
- No usar la confiabilidad de TCP como sustituto de [[Idempotencia]], confirmaciones de negocio o reintentos a nivel de aplicación.

## ⚖️ Trade-offs y alternativas

| Opción | Ventaja | Coste o límite |
|---|---|---|
| TCP | Flujo confiable, ordenado y ampliamente soportado | Estado por conexión, retransmisiones y bloqueo de bytes posteriores ante una pérdida —head-of-line blocking— |
| UDP | Datagramas simples y baja sobrecarga del protocolo | La aplicación debe decidir confiabilidad, orden y congestión |
| QUIC | Seguridad y múltiples streams sobre UDP | Mayor complejidad y soporte distinto según entorno |

La retransmisión mejora confiabilidad, pero aumenta latencia cuando hay pérdida. El orden global simplifica la aplicación, pero un segmento perdido puede retrasar bytes posteriores aunque ya hayan llegado.

## ❌ Errores frecuentes

> **“TCP envía mensajes.”** Envía un flujo de bytes; el protocolo de aplicación define los límites de sus mensajes.

> **“Si `send` tuvo éxito, el negocio remoto terminó.”** Solo indica progreso local; no prueba que la aplicación remota procesó la operación.

> **“TCP cifra los datos.”** No. [[TLS]] puede añadir confidencialidad, integridad y autenticación.

> **“Una conexión TCP elimina todos los fallos distribuidos.”** Puede romperse y dejar resultados ambiguos; la aplicación aún necesita diseñar timeouts, reintentos e idempotencia.

## 🔗 Prerrequisitos y relacionados

**Prerrequisitos:** [[IP]] y [[Puerto]].

**Relacionados:** [[Cliente y servidor]], [[DNS]], [[HTTP]], [[TLS]] e [[Idempotencia]].

## 🧭 Qué aprender después

1. [[HTTP]]
2. [[TLS]]
3. [[HTTPS]]
