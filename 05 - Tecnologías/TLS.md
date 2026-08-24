---
tipo: tecnologia
dominio: seguridad
nivel: basico
estado: revisado
concepto_principal: canal de comunicación seguro
prerrequisitos:
  - "[[TCP]]"
alternativas:
  - VPN o IPsec
  - cifrado de extremo a extremo en la aplicación
relacionados:
  - "[[HTTP]]"
  - "[[HTTPS]]"
  - "[[DNS]]"
---

# TLS

## 🎯 Resumen rápido

> **TLS → protocolo que, en su uso web habitual, crea un canal con confidencialidad e integridad y autentica al servidor.**

## ❓ ¿Qué problema ayuda a resolver?

Los datos que atraviesan una red pueden ser observados, modificados o redirigidos por intermediarios. [[TCP]] entrega bytes de forma confiable, pero no los cifra ni demuestra por sí mismo con quién se estableció la conexión.

Enviar contraseñas, tokens o información privada sin protección permitiría leerlos o alterarlos durante el tránsito.

## 💡 Idea antes del nombre técnico

Antes de enviar datos de aplicación, los extremos acuerdan claves temporales y verifican la identidad esperada según el modo de autenticación. Después protegen cada bloque para que un observador no pueda entenderlo ni modificarlo sin ser detectado.

En la web, el cliente autentica normalmente al servidor mediante un certificado. La autenticación del cliente con certificado es opcional y se conoce como mutual TLS o mTLS.

## 🧠 ¿Qué concepto implementa?

TLS implementa un **canal seguro** con tres propiedades principales:

- **Confidencialidad:** en la configuración web habitual, terceros no deberían poder leer el contenido protegido.
- **Integridad:** una modificación del contenido debería detectarse.
- **Autenticación:** el cliente puede comprobar que habla con la identidad esperada; opcionalmente el servidor también autentica al cliente mediante TLS.

TLS no implementa autorización de negocio, validación de entrada ni seguridad del software en los extremos.

## ⚙️ ¿Cómo funciona?

El flujo habitual completa el **TLS handshake** antes de intercambiar datos regulares de aplicación. Algunos modos permiten **datos anticipados** antes de terminarlo, con riesgo de repetición; quedan fuera de este nivel. De forma simplificada:

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Servidor

    C->>S: Versiones, algoritmos y material para acordar claves
    S-->>C: Selección, certificado y material criptográfico
    Note over C: Verifica identidad y certificado
    C->>S: Confirmación protegida
    S-->>C: Confirmación protegida
    C->>S: Datos de aplicación cifrados e íntegros
    S-->>C: Datos de aplicación cifrados e íntegros
```

Durante ese proceso:

1. se negocian parámetros compatibles;
2. se realiza un acuerdo de claves;
3. el servidor presenta normalmente un certificado que vincula su identidad con una clave pública;
4. el cliente valida la cadena de confianza, vigencia y nombre esperado;
5. ambos derivan claves de sesión y protegen los registros posteriores.

En el uso web habitual con certificados, la criptografía asimétrica ayuda a autenticar y acordar secretos; la criptografía simétrica protege eficientemente el tráfico. Los detalles matemáticos pertenecen al módulo de Seguridad y no se duplican aquí.

## 🗺️ Dónde encaja

En HTTPS tradicional:

```text
HTTP
 ↓
TLS
 ↓
TCP
 ↓
IP
```

TLS también protege otros protocolos de aplicación. No es sinónimo de [[HTTP]] ni depende conceptualmente de la web.

## ✅ Cuándo usarla

- Para proteger tráfico que cruza redes no confiables.
- Siempre que viajen credenciales, datos personales o acciones sensibles.
- Como opción predeterminada para servicios web, incluidos muchos servicios internos.
- Cuando el cliente necesita autenticar criptográficamente al servidor.
- Cuando mTLS encaja como autenticación entre servicios administrados.

## 🚫 Cuándo NO usarla como única protección

- No usar TLS como sustituto de autorización, validación, gestión de secretos o código seguro.
- No asumir que protege datos después de descifrarse en un proxy o servidor.
- No desactivar la validación del certificado para “hacer funcionar” una conexión.
- No diseñar criptografía casera en lugar de protocolos y bibliotecas TLS mantenidas.
- Si no existe comunicación de red, TLS puede no ser la capa adecuada; se requiere proteger almacenamiento o memoria por otros medios.

## ⚖️ Trade-offs y alternativas

| Enfoque | Cuándo aporta | Coste o límite |
|---|---|---|
| TLS | Canal seguro entre dos extremos de transporte | Handshake, gestión de certificados y punto de terminación |
| mTLS | Autenticación mutua entre servicios controlados | Emisión, rotación y revocación más complejas |
| VPN o IPsec | Protección de tráfico entre redes o hosts | No sustituye necesariamente la identidad de cada aplicación |
| Cifrado de extremo a extremo en la aplicación | Protege contenido incluso frente a intermediarios | Complica gestión de claves, búsqueda y procesamiento intermedio |

Terminar TLS en un **load balancer** o balanceador de carga simplifica certificados y descarga trabajo, pero el tráfico posterior deja de estar protegido por esa sesión. Puede requerirse una nueva conexión TLS hacia el backend.

## ❌ Errores frecuentes

> **“TLS y [[HTTPS]] son lo mismo.”** TLS es el canal seguro; HTTPS es HTTP usado sobre TLS.

> **“Un certificado válido demuestra que el negocio es confiable.”** Demuestra control de una identidad según la cadena validada, no honestidad ni ausencia de vulnerabilidades.

> **“TLS oculta toda la comunicación.”** Protege el contenido de aplicación, pero metadatos de red como direcciones IP siguen siendo observables.

> **“TLS protege los datos hasta la base de datos.”** La protección termina donde termina la sesión TLS; después depende de la arquitectura.

## 🔗 Prerrequisitos y relacionados

**Prerrequisito pedagógico en esta ruta:** [[TCP]] y una intuición básica de confidencialidad, integridad y autenticación. No es una afirmación de dependencia universal: HTTP/3 integra TLS dentro de QUIC.

**Relacionados:** [[HTTP]], [[HTTPS]], [[DNS]] e [[IP]].

## 🧭 Qué aprender después

1. [[HTTPS]]
2. [[API]]
3. [[API REST]]
