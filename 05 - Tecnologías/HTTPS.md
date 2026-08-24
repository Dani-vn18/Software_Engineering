---
tipo: tecnologia
dominio: internet-y-redes
nivel: basico
estado: revisado
concepto_principal: comunicación HTTP protegida en tránsito
prerrequisitos:
  - "[[HTTP]]"
  - "[[TLS]]"
alternativas:
  - HTTP en entornos locales aislados
relacionados:
  - "[[DNS]]"
  - "[[IP]]"
  - "[[Puerto]]"
  - "[[TCP]]"
  - "[[API]]"
---

# HTTPS

## 🎯 Resumen rápido

> **HTTPS → HTTP transportado por un canal TLS para proteger el contenido en tránsito y autenticar normalmente al servidor.**

## ❓ ¿Qué problema ayuda a resolver?

[[HTTP]] define mensajes útiles, pero esos mensajes pueden contener credenciales, datos personales y acciones sensibles. Si viajan sin protección, un intermediario podría leerlos, modificarlos o hacerse pasar por el servidor.

Necesitamos conservar la semántica HTTP y añadir seguridad al canal que transporta sus mensajes.

## 💡 Idea antes del nombre técnico

Primero el cliente verifica con quién habla y ambos establecen claves para una conversación protegida. Solo después intercambian requests y responses HTTP dentro de ese canal.

La aplicación sigue usando métodos, headers, bodies y status codes. Lo que cambia es la protección durante el tránsito.

## 🧠 ¿Qué concepto implementa?

HTTPS implementa **comunicación HTTP protegida en tránsito** mediante [[TLS]].

No es un reemplazo funcional de HTTP ni un protocolo de negocio distinto. El esquema `https` indica al cliente que debe establecer la protección TLS y suele usar el [[Puerto|puerto]] 443 por defecto.

## ⚙️ ¿Cómo funciona?

En HTTP/1.1 y HTTP/2, el flujo simplificado es:

1. Si el host necesita resolución de nombre, [[DNS]] obtiene una o más direcciones [[IP]].
2. El cliente abre una conexión [[TCP]] al puerto correspondiente.
3. Cliente y servidor completan el handshake de [[TLS]].
4. El cliente valida que el certificado corresponda al nombre esperado.
5. Los mensajes [[HTTP]] viajan dentro del canal protegido.

```mermaid
flowchart LR
    NAME[Nombre de dominio, si requiere resolución]
    DNS[DNS]
    ADDRESS[IP y puerto]
    TCP[TCP]
    TLS[TLS]
    HTTP[HTTP protegido]
    SERVER[Servidor]

    NAME --> DNS
    DNS --> ADDRESS
    ADDRESS --> TCP
    TCP --> TLS
    TLS --> HTTP
    HTTP --> SERVER
```

HTTP/3 cambia el transporte al usar QUIC sobre UDP e integra TLS de manera diferente, pero mantiene el resultado esencial: semántica HTTP sobre un canal autenticado y protegido.

### Qué protege y qué no

HTTPS protege normalmente método, path, query, headers y body una vez establecido el canal. La dirección IP de destino, el tamaño, el patrón temporal del tráfico y otros metadatos necesarios para transportarlo pueden seguir siendo observables.

La protección termina donde termina TLS. Si un proxy descifra la conexión, el siguiente tramo requiere su propia protección si la red o los datos lo exigen.

## ✅ Cuándo usarla

- Como opción predeterminada para sitios, APIs y webhooks en producción.
- Cuando viajan credenciales, cookies, tokens o datos personales.
- También en redes internas cuando existen riesgos de observación o suplantación.
- Para ofrecer a los clientes autenticación del nombre del servidor.
- Para evitar modificación silenciosa del contenido durante el tránsito.

## 🚫 Cuándo NO considerarla suficiente

- No usar HTTPS como sustituto de autenticación y autorización de usuarios.
- No asumir que un sitio es legítimo o seguro solo porque tiene certificado válido.
- No esperar que proteja datos almacenados o ya descifrados por la aplicación.
- No incluir secretos en URLs confiando únicamente en HTTPS; pueden terminar en logs, historial o sistemas intermedios.
- HTTP sin TLS puede ser aceptable en pruebas estrictamente locales y controladas, pero no debe convertirse por comodidad en el diseño de producción.

## ⚖️ Trade-offs y alternativas

| Enfoque | Ventaja | Coste o límite |
|---|---|---|
| HTTPS | Seguridad de transporte e interoperabilidad web | Certificados, handshake y terminación TLS deben operarse correctamente |
| HTTP local aislado | Configuración mínima para una prueba efímera | No protege el tráfico y no representa todas las condiciones de producción |
| VPN más HTTP | Protege un perímetro de red | La confianza se vuelve implícita y no autentica necesariamente cada servicio |
| Cifrado de aplicación más HTTPS | Puede mantener secreto frente a intermediarios | Mayor complejidad de claves y procesamiento |

El coste de CPU y latencia de TLS existe, pero suele ser pequeño frente al riesgo de operar servicios web sin protección. La automatización de certificados reduce trabajo, aunque introduce dependencias de emisión y renovación.

## ❌ Errores frecuentes

> **“HTTPS es un protocolo de aplicación diferente.”** Conserva la semántica de HTTP; añade TLS al canal.

> **“El candado prueba que el sitio es honesto.”** Prueba una conexión protegida con la identidad validada, no la calidad ni intención del software.

> **“HTTPS oculta la dirección del servidor.”** [[IP]] y parte de los metadatos de red siguen siendo visibles.

> **“Después del proxy todo continúa cifrado automáticamente.”** Cada tramo necesita su propia decisión de seguridad.

> **“Usar el puerto 443 convierte una conexión en HTTPS.”** Debe ocurrir un handshake TLS válido y luego hablar HTTP.

## 🔗 Prerrequisitos y relacionados

**Prerrequisitos:** [[HTTP]] y [[TLS]]. También ayudan [[DNS]], [[IP]], [[Puerto]] y [[TCP]].

**Relacionados:** [[Request]], [[Response]], [[Headers]], [[Body]], [[API]], [[API REST]] y [[Webhook]].

## 🧭 Qué aprender después

1. [[API]]
2. [[Endpoint]]
3. [[API REST]]
