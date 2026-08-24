---
tipo: tecnologia
dominio: internet-y-redes
nivel: fundamental
estado: revisado
concepto_principal: direccionamiento y enrutamiento entre redes
prerrequisitos:
  - "[[Cliente y servidor]]"
alternativas: []
relacionados:
  - "[[Puerto]]"
  - "[[DNS]]"
  - "[[TCP]]"
---

# IP

## 🎯 Resumen rápido

> **IP → protocolo que direcciona paquetes y permite encaminarlos entre redes, sin garantizar que lleguen ni en qué orden.**

## ❓ ¿Qué problema ayuda a resolver?

Un [[Cliente y servidor|cliente]] y un servidor pueden estar en redes distintas y existir millones de destinos posibles. Hace falta una forma común de indicar origen y destino y de permitir que dispositivos intermedios encaminen cada unidad de información.

Una dirección local o el nombre humano de una aplicación no bastan para atravesar redes interconectadas.

## 💡 Idea antes del nombre técnico

Cada paquete lleva una dirección de origen y otra de destino. Los routers observan la dirección de destino y deciden el siguiente salto, sin necesitar conocer la conversación completa de la aplicación.

El sistema se esfuerza por entregar el paquete, pero no promete éxito. Las garantías adicionales, si se necesitan, pertenecen a otras capas como [[TCP]].

## 🧠 ¿Qué concepto implementa?

IP implementa **direccionamiento lógico y enrutamiento entre redes**. Es la base que permite conectar redes heterogéneas sin que la aplicación conozca cada enlace físico intermedio.

## ⚙️ ¿Cómo funciona?

La aplicación produce datos que otra capa encapsula en paquetes IP. Cada paquete incluye, entre otros campos, una dirección IP de origen y una de destino.

Los routers comparan el destino con sus tablas de enrutamiento y reenvían el paquete. Cada salto acerca el tráfico a una red donde el destino es alcanzable.

IP ofrece entrega **best effort**:

- un paquete puede perderse;
- varios paquetes pueden llegar desordenados;
- puede haber duplicación;
- no existen por sí solas confirmación, retransmisión ni cifrado.

### IPv4 e IPv6

- **IPv4** usa direcciones de 32 bits, por ejemplo `192.0.2.10`.
- **IPv6** usa direcciones de 128 bits, por ejemplo `2001:db8::10`.

Son versiones del mismo tipo de protocolo, no conceptos que necesiten notas separadas en este nivel. Pueden coexistir y una aplicación puede obtener varias direcciones mediante [[DNS]].

## 🗺️ Dónde encaja

```mermaid
flowchart LR
    CLIENT[Cliente]
    R1[Router]
    R2[Router]
    SERVER[Servidor]

    CLIENT -->|Paquete con IP destino| R1
    R1 --> R2
    R2 --> SERVER
```

IP conduce el paquete hasta un host o interfaz. [[Puerto]] ayuda después a entregar el tráfico al servicio correcto, y [[TCP]] puede aportar una conexión confiable.

## ✅ Cuándo usarla

- Para razonar sobre alcance entre hosts y redes.
- Para configurar interfaces, rutas, firewalls y servicios de red.
- Para diagnosticar si un destino es direccionable antes de revisar protocolos de aplicación.
- Como base de protocolos de transporte y de la comunicación en Internet.

## 🚫 Cuándo NO usarla como solución completa

- No usar una dirección IP como identidad confiable de una persona o cliente.
- No asumir que una IP determina por sí sola qué aplicación recibirá el tráfico.
- No esperar entrega, orden, retransmisión ni control de congestión de IP.
- No tratar una IP privada, pública o poco conocida como mecanismo de seguridad.

## ⚖️ Trade-offs y alternativas

- **Best effort:** mantiene la capa de red simple y escalable, pero delega confiabilidad y recuperación.
- **Direcciones dinámicas:** facilitan administración y movilidad, pero no son identificadores permanentes; [[DNS]] introduce nombres estables sobre ese cambio.
- **IPv4:** tiene compatibilidad muy amplia, pero no universal; su espacio limitado conduce con frecuencia a la traducción de direcciones o **NAT**.
- **IPv6:** amplía enormemente el espacio y mejora el diseño de direccionamiento, pero su adopción y operación coexistente añaden complejidad.

Dentro de Internet no hay una alternativa general que evite IP para este módulo. Protocolos no IP existen en otros entornos, pero no sustituyen la ruta web estudiada aquí.

## ❌ Errores frecuentes

> **“Una IP identifica una máquina para siempre.”** Puede cambiar, compartirse mediante NAT o pertenecer a una interfaz concreta.

> **“IP y [[DNS]] son lo mismo.”** DNS resuelve nombres; IP proporciona direcciones y encaminamiento.

> **“Si conozco la IP, conozco el servicio.”** También hacen falta el protocolo de transporte y normalmente un [[Puerto]].

> **“IP garantiza entrega.”** IP es best effort; una garantía de flujo confiable puede aportarla [[TCP]].

## 🔗 Prerrequisitos y relacionados

**Prerrequisito:** [[Cliente y servidor]].

**Relacionados:** [[Puerto]], [[DNS]], [[TCP]], [[HTTP]] y [[HTTPS]].

## 🧭 Qué aprender después

1. [[Puerto]]
2. [[DNS]]
3. [[TCP]]
