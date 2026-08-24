---
tipo: tecnologia
dominio: internet-y-redes
nivel: basico
estado: revisado
concepto_principal: resolución distribuida de nombres
prerrequisitos:
  - "[[Cliente y servidor]]"
  - "[[IP]]"
alternativas:
  - archivo hosts
  - configuración directa por IP
relacionados:
  - "[[Puerto]]"
  - "[[TCP]]"
  - "[[HTTP]]"
  - "[[HTTPS]]"
---

# DNS

## 🎯 Resumen rápido

> **DNS → sistema distribuido que permite consultar información asociada a nombres de dominio, especialmente las direcciones IP necesarias para localizar servicios.**

## ❓ ¿Qué problema ayuda a resolver?

Las direcciones [[IP]] son difíciles de recordar y pueden cambiar cuando un servicio se mueve, escala o usa varios servidores. Si cada cliente dependiera de una IP escrita manualmente, cualquier cambio exigiría reconfigurarlo.

Necesitamos nombres estables y delegables que puedan resolverse a información de red actual.

## 💡 Idea antes del nombre técnico

El cliente pregunta a un directorio por un nombre como `example.com`. El directorio responde con datos que permiten continuar, por ejemplo una dirección IPv4 o IPv6.

La respuesta puede guardarse temporalmente para evitar repetir consultas. Esa caché acelera el sistema, pero también hace que los cambios tarden en ser observados por todos.

## 🧠 ¿Qué concepto implementa?

DNS implementa **resolución distribuida y jerárquica de nombres**. La autoridad se delega por zonas, de modo que no existe una única base de datos central con todos los nombres de Internet.

## ⚙️ ¿Cómo funciona?

En el flujo simplificado:

1. la aplicación solicita resolver un nombre;
2. un resolver revisa su caché;
3. si no tiene una respuesta válida, consulta la jerarquía DNS hasta encontrar servidores autoritativos;
4. devuelve registros y un tiempo de vida o **TTL**;
5. el cliente usa el resultado, por ejemplo para abrir una conexión [[TCP]].

Registros básicos:

- `A`: nombre → dirección IPv4.
- `AAAA`: nombre → dirección IPv6.
- `CNAME`: nombre alias → otro nombre canónico.

DNS admite muchos otros registros; no todos representan direcciones IP.

## 🗺️ Dónde encaja

```mermaid
sequenceDiagram
    participant C as Cliente
    participant R as Resolver DNS
    participant A as DNS autoritativo
    participant S as Servidor

    C->>R: ¿Qué dirección tiene example.com?
    alt Respuesta en caché
        R-->>C: IP + TTL
    else Sin caché válida
        R->>A: Consulta el nombre
        A-->>R: IP + TTL
        R-->>C: IP + TTL
    end
    C->>S: Conexión a IP y puerto
```

El diagrama omite servidores raíz e intermediarios para mostrar la responsabilidad esencial. DNS localiza; no abre por sí mismo la conexión.

## ✅ Cuándo usarla

- Para desacoplar a los clientes de direcciones IP cambiantes.
- Para publicar servicios con nombres comprensibles y delegables.
- Para distribuir tráfico mediante varias respuestas, con límites y políticas externas.
- Para operar [[HTTP]] y [[HTTPS]] con nombres de host estables.

## 🚫 Cuándo NO usarla

- No usar DNS como base de datos de consistencia inmediata.
- No asumir que cambiar un registro produce efecto instantáneo en todas las cachés.
- No usar la resolución exitosa como prueba de que el servicio está sano o autorizado.
- No confundir un nombre de dominio con una URL completa ni con un [[Endpoint]].

## ⚖️ Trade-offs y alternativas

| Enfoque | Ventaja | Coste o límite |
|---|---|---|
| DNS | Nombres globales, jerarquía y caché | Propagación observable, dependencia externa y operación adicional |
| Archivo `hosts` | Simple y útil para pruebas locales | Manual, no escala y puede divergir entre máquinas |
| IP en configuración | Elimina una consulta DNS | Acopla al cliente a una dirección cambiante |
| Registro de servicios especializado | Puede incluir salud y descubrimiento dinámico | Añade infraestructura y no reemplaza siempre el DNS público |

Un TTL largo reduce consultas y mejora resiliencia temporal, pero prolonga datos obsoletos. Un TTL corto acelera cambios, pero aumenta consultas y dependencia del resolver.

## ❌ Errores frecuentes

> **“DNS solo convierte nombres en IP.”** Esa es la función central aquí, pero DNS almacena diferentes tipos de registros.

> **“DNS propagation es una copia global que debe terminar.”** A menudo el retraso observable proviene de cachés con TTL y de la delegación distribuida.

> **“DNS incluye el [[Puerto]].”** Normalmente el puerto viene del protocolo, la URL o la configuración; un registro `A` o `AAAA` no lo contiene.

> **“Si DNS responde, el servidor está disponible.”** La respuesta solo aporta datos de resolución.

## 🔗 Prerrequisitos y relacionados

**Prerrequisitos:** [[Cliente y servidor]] e [[IP]].

**Relacionados:** [[Puerto]], [[TCP]], [[HTTP]], [[HTTPS]] y [[Endpoint]].

## 🧭 Qué aprender después

1. [[TCP]]
2. [[HTTP]]
3. [[TLS]]
