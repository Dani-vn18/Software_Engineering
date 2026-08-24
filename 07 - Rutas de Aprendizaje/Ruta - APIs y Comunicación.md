---
tipo: ruta
dominio: internet-y-redes
nivel: basico
estado: revisado
---

# 🧭 Ruta — Comunicación web y APIs

Esta ruta empieza por el problema de comunicar dos sistemas, construye los fundamentos de red y seguridad, y solo después introduce APIs y formas de comunicación entre aplicaciones.

> Los Wikilinks apuntan a notas existentes. Los términos sin Wikilink pertenecen a módulos posteriores.

## Problema que organiza la ruta

1. [[Problema - Dos sistemas necesitan comunicarse]]

## Módulo 1 — Fundamentos de comunicación web

### Etapa 1 — Distinguir los roles

2. [[Cliente y servidor|Cliente/Servidor]] — quién solicita y quién presta un servicio.

### Etapa 2 — Localizar el servicio

3. [[IP]] — direcciona paquetes entre redes.
4. [[Puerto]] — permite dirigir la comunicación al servicio o proceso adecuado dentro de un host.
5. [[DNS]] — resuelve nombres de dominio a información de red, especialmente direcciones IP.

### Etapa 3 — Transportar datos de forma confiable

6. [[TCP]] — establece una conexión y entrega un flujo de bytes ordenado y confiable.

### Etapa 4 — Entender la conversación web

7. [[HTTP]] — define la semántica de la comunicación web.
8. [[Request]]
9. [[Response]]
10. [[Headers]]
11. [[Body]]
12. [[HTTP Methods]]
13. [[Status Codes]]

### Etapa 5 — Proteger la conversación

14. [[TLS]] — protege el canal frente a lectura y manipulación y autentica normalmente al servidor.
15. [[HTTPS]] — aplica HTTP sobre un canal protegido con TLS.

El orden de aprendizaje presenta HTTP antes de TLS para que HTTPS se entienda como la composición de ambos. No representa literalmente la pila de ejecución: en HTTP/1.1 y HTTP/2, HTTP suele operar sobre TLS y este sobre TCP. HTTP/3 usa QUIC, un transporte seguro construido sobre UDP; ambos quedan fuera de este módulo y no son prerrequisitos de la ruta actual.

## Prerrequisitos mínimos

| Concepto | Prerrequisitos |
|---|---|
| [[Cliente y servidor]] | Idea informal de aplicación y mensaje |
| [[IP]] | [[Cliente y servidor]] |
| [[Puerto]] | [[IP]] e idea básica de servicio o proceso |
| [[DNS]] | [[Cliente y servidor]] e [[IP]] |
| [[TCP]] | [[IP]] y [[Puerto]] |
| [[HTTP]] | [[Cliente y servidor]] y [[TCP]] |
| [[Request]] | [[HTTP]] |
| [[Response]] | [[HTTP]] y [[Request]] |
| [[Headers]] | [[HTTP]], [[Request]] y [[Response]] |
| [[Body]] | [[HTTP]], [[Request]], [[Response]] y [[Headers]] |
| [[HTTP Methods]] | [[HTTP]] y [[Request]] |
| [[Status Codes]] | [[HTTP]], [[Request]] y [[Response]] |
| [[TLS]] | [[TCP]] e intuición de confidencialidad, integridad y autenticación |
| [[HTTPS]] | [[HTTP]] y [[TLS]] |

## Granularidad acordada

### Notas independientes del módulo

- [[Cliente y servidor]]: modelo reutilizable en redes, backend, frontend y sistemas distribuidos.
- [[IP]]: protocolo de direccionamiento, distinto de DNS y de un puerto.
- [[Puerto]]: concepto que evita confundir dirección de máquina, servicio de red y [[Endpoint]].
- [[DNS]]: tecnología de nombres con funcionamiento y trade-offs propios.
- [[TCP]]: protocolo de transporte con garantías y costes propios.
- [[TLS]]: protocolo de seguridad independiente de HTTP.
- [[HTTPS]]: composición que suele confundirse tanto con HTTP como con TLS.

### Ideas que permanecen dentro de esas notas

- IPv4 e IPv6 son secciones de [[IP]], no notas separadas en este nivel.
- El three-way handshake, el orden, las retransmisiones y el cierre son secciones de [[TCP]].
- Resolver, caché y tipos de registro básicos son secciones de [[DNS]].
- El TLS handshake y la negociación son secciones de [[TLS]] en profundidad básica.

### Conceptos de apoyo para módulos posteriores

- `URL` merece una nota independiente por su relación con DNS, HTTP y [[Endpoint]], pero no se añade al alcance actual.
- `Certificado digital` merece una nota independiente dentro de Seguridad.
- `Encryption`, `Hashing` y autenticación deben enlazarse desde [[TLS]] cuando existan; no se duplicará su explicación profunda dentro de TLS.
- UDP, QUIC, Cookies, Sessions, CORS, Proxy y Reverse Proxy quedan fuera de este módulo.

## Módulo 2 — APIs sobre fundamentos web

16. [[API]]
17. [[Endpoint]]
18. [[API REST]]

Este bloque debe enlazar al módulo anterior en vez de volver a explicar cliente/servidor, HTTP, HTTPS o la estructura de los mensajes.

## Módulo 3 — Eventos y formas de comunicación

19. [[Event]]
20. [[Payload]]
21. [[Polling]]
22. [[Webhook]]
23. [[Idempotencia]]
24. [[WebSocket]]

Este bloque debe reutilizar HTTP, request/response y endpoint. La diferencia entre [[Body]] y [[Payload]] debe explicarse mediante enlaces, no repitiendo ambas definiciones.

## Laboratorios existentes

- [[Laboratorio - API REST con FastAPI]]
- [[Laboratorio - Webhook con FastAPI]]

Los laboratorios pertenecen a los módulos 2 y 3; no son prerrequisitos de Fundamentos de comunicación web.
