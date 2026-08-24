---
tipo: concepto
dominio: internet-y-redes
nivel: fundamental
estado: revisado
prerrequisitos: []
relacionados:
  - "[[IP]]"
  - "[[Puerto]]"
  - "[[DNS]]"
  - "[[TCP]]"
  - "[[HTTP]]"
  - "[[API]]"
---

# Cliente y servidor

## 🎯 Resumen rápido

> **Cliente/Servidor → un sistema inicia una interacción para pedir algo y otro espera solicitudes para prestar un servicio.**

## ❓ ¿Qué problema resuelve?

Dos aplicaciones necesitan colaborar sin mezclar su código ni compartir necesariamente la misma máquina. Por ejemplo, una aplicación móvil necesita consultar pedidos administrados por un backend.

Sin roles claros no sabemos quién inicia la comunicación, dónde vive la capacidad ofrecida ni qué contrato debe respetar cada lado.

## 💡 Idea antes del nombre técnico

Una parte publica una capacidad y permanece disponible para atenderla. La otra se acerca cuando necesita esa capacidad, hace una solicitud y recibe un resultado.

Los roles describen **una interacción**, no la identidad permanente de una máquina. Un backend puede actuar como servidor frente a una aplicación móvil y como cliente cuando consulta una base de datos u otro servicio.

## 🏷️ Nombre técnico

Este modelo se conoce como **Client/Server**, en español **Cliente/Servidor**. En esta bóveda la nota se llama “Cliente y servidor” porque `/` no es válido en nombres de archivo de Windows.

## 🧠 Explicación sencilla

- El **cliente** inicia una interacción para obtener datos o solicitar una acción.
- El **servidor** espera solicitudes y ofrece una capacidad bajo reglas conocidas.
- El **protocolo** define cómo se expresan e interpretan los mensajes. [[HTTP]] es un ejemplo.
- La **dirección** permite localizar el servidor. En la web intervienen [[DNS]], [[IP]] y [[Puerto]].

Cliente y servidor no implican frontend y backend de forma obligatoria. Una herramienta de línea de comandos, un proceso backend u otro servidor también pueden ser clientes.

## 🗺️ Mapa visual

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Servidor

    C->>S: Solicitud
    S-->>C: Respuesta
```

El diagrama muestra una interacción request/response. No afirma que toda comunicación distribuida tenga que seguir ese patrón.

## 🔬 ¿Qué ocurre realmente?

En una comunicación web típica:

1. el cliente obtiene una dirección mediante [[DNS]] o configuración;
2. identifica una interfaz de red mediante [[IP]] y un servicio mediante [[Puerto]];
3. establece comunicación usando un protocolo de transporte como [[TCP]];
4. intercambia mensajes de aplicación, por ejemplo [[Request]] y [[Response]] de [[HTTP]].

El servidor suele permanecer escuchando, pero puede atender muchas conexiones concurrentes. El cliente puede conservar una conexión o abrir una nueva según el protocolo y la implementación.

## 🏗️ Dónde encaja

```text
Aplicación móvil (cliente)
    → API web (servidor y, a la vez, cliente de otros servicios)
        → Base de datos (servidor para la API)
```

La misma aplicación puede cambiar de rol en cada relación.

## ✅ Cuándo usarlo

- Cuando una capacidad debe estar centralizada y disponible para varios consumidores.
- Cuando conviene separar la interfaz pública de la implementación interna.
- Cuando una parte puede iniciar solicitudes y tolerar la disponibilidad y latencia de otra.
- Como modelo inicial para comprender web, APIs y bases de datos en red.

## 🚫 Cuándo NO usarlo como único modelo

- Cuando los participantes deben comunicarse como pares sin un servidor central estable.
- Cuando la interacción principal es una difusión de eventos a muchos consumidores.
- Cuando el trabajo puede resolverse dentro del mismo proceso sin comunicación de red.
- Cuando llamar “cliente” y “servidor” oculta roles más útiles como productor, consumidor o peer.

## ⚖️ Trade-offs y alternativas

| Enfoque | Ventaja | Coste o límite |
|---|---|---|
| Cliente/Servidor | Contrato y responsabilidades claros | El servidor puede convertirse en cuello de botella o punto de fallo |
| Peer-to-peer | Distribuye responsabilidades entre pares | Descubrimiento, confianza y coordinación más complejos |
| Mensajería por eventos | Desacopla temporalmente productores y consumidores | Añade intermediación, consistencia eventual y operación adicional |
| Llamada local | Menos latencia y fallos de red | No separa despliegues ni permite consumidores remotos |

## ❌ Errores conceptuales frecuentes

> **“El cliente siempre es una interfaz gráfica.”** Falso: cualquier proceso que inicia la interacción puede ser cliente.

> **“Una máquina es cliente o servidor para siempre.”** Falso: son roles relativos a una comunicación.

> **“Servidor significa hardware físico.”** Puede ser un proceso, una aplicación o un conjunto distribuido de instancias.

> **“Cliente/Servidor es lo mismo que [[HTTP]].”** HTTP puede implementar ese modelo, pero el modelo existe con muchos otros protocolos.

## 🔗 Prerrequisitos y relacionados

**Prerrequisitos:** ninguno; basta la idea informal de aplicación y mensaje.

**Relacionados:** [[IP]], [[Puerto]], [[DNS]], [[TCP]], [[HTTP]], [[API]] y [[WebSocket]].

## 🧭 Qué aprender después

1. [[IP]]
2. [[Puerto]]
3. [[DNS]]
