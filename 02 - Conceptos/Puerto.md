---
tipo: concepto
dominio: internet-y-redes
nivel: fundamental
estado: revisado
prerrequisitos:
  - "[[IP]]"
relacionados:
  - "[[Cliente y servidor]]"
  - "[[TCP]]"
  - "[[DNS]]"
  - "[[HTTP]]"
  - "[[HTTPS]]"
  - "[[Endpoint]]"
---

# Puerto

## 🎯 Resumen rápido

> **Puerto → número de la capa de transporte que ayuda al sistema operativo a demultiplexar tráfico hacia el socket correcto.**

## ❓ ¿Qué problema resuelve?

Una misma máquina puede ejecutar al mismo tiempo un servidor web, una base de datos y otros servicios. [[IP]] permite llegar al host, pero no indica cuál de esos servicios debe recibir la comunicación.

Sin otra referencia, todo el tráfico dirigido a una dirección IP llegaría sin un destinatario de transporte claramente identificable.

## 💡 Idea antes del nombre técnico

La dirección IP lleva el tráfico hasta el edificio; hace falta un número adicional que indique a qué ventanilla debe entregarse.

Ese número permite que el sistema operativo separe comunicaciones simultáneas y las asocie con sockets distintos. Un **socket** es el extremo que el sistema operativo expone a un proceso para comunicarse por red.

## 🏷️ Nombre técnico

Ese identificador se llama **port**, en español **puerto de red**. TCP y UDP mantienen espacios de puertos separados, con valores entre 0 y 65535.

## 🧠 Explicación sencilla

Un servidor se vincula normalmente a una combinación de protocolo, dirección local y puerto. Un cliente se conecta indicando, entre otros datos, la dirección y el puerto de destino.

Ejemplos convencionales:

- HTTP suele usar el puerto 80.
- HTTPS suele usar el puerto 443.
- PostgreSQL suele usar el puerto 5432.

Son convenciones, no obligaciones. Un servicio HTTPS puede escuchar en otro puerto si cliente y servidor lo acuerdan.

## 🔬 ¿Qué ocurre realmente?

Una conexión TCP suele distinguirse por esta combinación:

```text
protocolo + IP origen + puerto origen + IP destino + puerto destino
```

El cliente suele recibir un **puerto efímero** asignado temporalmente por el sistema operativo. El servidor escucha en un puerto conocido o configurado. Gracias a la combinación completa, muchos clientes pueden comunicarse con el mismo puerto del servidor al mismo tiempo.

Escuchar en un puerto no garantiza que sea accesible: un firewall, una regla de red, la traducción de direcciones o **NAT**, o la dirección a la que se vinculó el proceso pueden impedir el acceso.

## 🏗️ Dónde encaja

```text
https://example.com:443
                    └── puerto

DNS → IP del servidor
IP + protocolo + puerto → endpoint de transporte
HTTP path + método → endpoint de aplicación
```

Un puerto de red y un [[Endpoint|endpoint de API]] no son lo mismo. El primero forma parte de la identificación de un endpoint de transporte que el sistema operativo asocia con un socket; el segundo identifica una capacidad dentro de la aplicación.

## ✅ Cuándo usarlo

- Para configurar dónde escucha un servicio.
- Para construir una dirección de conexión junto con IP o nombre de host.
- Para diagnosticar si el tráfico alcanza el proceso correcto.
- Para definir reglas de firewall o exposición de servicios con el contexto de seguridad adecuado.

## 🚫 Cuándo NO usarlo

- No usar el número de puerto como identidad de un usuario o una aplicación.
- No asumir que un puerto conocido prueba qué software está detrás.
- No tratar un puerto abierto como mecanismo de autenticación o autorización.
- No usar “puerto” como sinónimo de [[Endpoint]] o URL.

## ⚖️ Trade-offs y alternativas

| Decisión | Beneficio | Coste o riesgo |
|---|---|---|
| Puerto convencional | Facilita configuración y compatibilidad | También es predecible; no aporta seguridad |
| Puerto no convencional | Puede evitar colisiones locales | Exige configuración explícita y no detiene escaneos |
| Varios servicios en un puerto mediante proxy | Simplifica exposición pública | Añade una capa de enrutamiento y operación |
| Un puerto por servicio | Separación directa | Consume más configuración y reglas de red |

## ❌ Errores conceptuales frecuentes

> **“La IP identifica la aplicación.”** La IP lleva al host o interfaz; el puerto ayuda a seleccionar el servicio.

> **“Cambiar el puerto vuelve seguro al servicio.”** Solo reduce descubrimiento accidental; no sustituye [[TLS]], autenticación ni firewall.

> **“Un puerto pertenece para siempre a un protocolo.”** Los puertos conocidos son convenciones y pueden reconfigurarse.

> **“Dos clientes no pueden usar el mismo puerto del servidor.”** Sí pueden; sus direcciones y puertos de origen distinguen las conexiones.

## 🔗 Prerrequisitos y relacionados

**Prerrequisito:** [[IP]].

**Relacionados:** [[Cliente y servidor]], [[TCP]], [[DNS]], [[HTTP]], [[HTTPS]] y [[Endpoint]].

## 🧭 Qué aprender después

1. [[DNS]]
2. [[TCP]]
3. [[HTTP]]
