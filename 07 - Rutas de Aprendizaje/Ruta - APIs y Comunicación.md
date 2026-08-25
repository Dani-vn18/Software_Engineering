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
8. [[Request]] — introduce el mensaje con el que el cliente inicia la interacción.
9. [[Response]] — completa primero la intuición del ciclo iniciado por la request.
10. [[HTTP Methods]] — precisa la intención expresada por la request.
11. [[Status Codes]] — precisa el resultado comunicado por la response.
12. [[Headers]] — añade contexto y control transversal a ambos mensajes.
13. [[Body]] — introduce al final el contenido opcional y cómo se interpreta.

Este es el orden pedagógico mínimo del submódulo **HTTP y ciclo Request/Response**. [[HTTP]] presenta primero un vocabulario superficial de método, status, headers y content; [[Request]] y [[Response]] completan después la interacción sin exigir todavía su detalle. Luego se profundiza la semántica específica de cada lado y, finalmente, los componentes transversales. No describe el orden físico de los bytes ni obliga a leer cada especificación de HTTP de forma lineal.

### Etapa 5 — Proteger la conversación

14. [[TLS]] — protege el canal frente a lectura y manipulación y autentica normalmente al servidor.
15. [[HTTPS]] — aplica HTTP sobre un canal protegido con TLS.

El orden de aprendizaje presenta HTTP antes de TLS para que HTTPS se entienda como la composición de ambos. No representa literalmente la pila de ejecución: en HTTP/1.1 y HTTP/2, HTTP suele operar sobre TLS y este sobre TCP. HTTP/3 usa QUIC, un transporte seguro construido sobre UDP; ambos quedan fuera de este módulo y no son prerrequisitos de la ruta actual.

### Etapa 6 — Mantener contexto entre interacciones

16. [[Cookies]] — permite que un user agent conserve datos pequeños y los devuelva mediante headers según reglas de alcance.
17. [[Sessions]] — relaciona varias interacciones mediante un contexto temporal de aplicación, normalmente identificado por una cookie.

Las cookies se estudian después de [[HTTPS]] porque su uso seguro depende de comprender la protección en tránsito. Sessions viene después para evitar presentar la cookie y el estado de aplicación como si fueran el mismo concepto.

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
| [[HTTP Methods]] | [[HTTP]], [[Request]] y [[Response]] |
| [[Status Codes]] | [[HTTP]], [[Request]], [[Response]] y [[HTTP Methods]] |
| [[Headers]] | [[HTTP]], [[Request]], [[Response]], [[HTTP Methods]] y [[Status Codes]] |
| [[Body]] | [[HTTP]], [[Request]], [[Response]], [[HTTP Methods]], [[Status Codes]] y [[Headers]] |
| [[TLS]] | [[TCP]] e intuición de confidencialidad, integridad y autenticación |
| [[HTTPS]] | [[HTTP]] y [[TLS]] |
| [[Cookies]] | [[HTTP]], [[Request]], [[Response]], [[Headers]] y [[HTTPS]] |
| [[Sessions]] | [[HTTP]], [[Request]], [[Response]], [[Cookies]] y [[HTTPS]] |

## Decisiones de granularidad y reutilización

### Notas independientes del submódulo HTTP

- [[HTTP]]: protocolo concreto; no debe confundirse con el modelo general cliente/servidor ni con una API.
- [[Request]] y [[Response]]: merecen notas separadas porque tienen estructura, responsabilidades y errores conceptuales diferentes.
- [[HTTP Methods]] y [[Status Codes]]: vocabularios semánticos reutilizados por clientes, servidores, APIs e intermediarios.
- [[Headers]]: mecanismo transversal de control y descripción para requests y responses.
- [[Body]]: contenido opcional del mensaje y frontera necesaria con el concepto más general de [[Payload]].
- [[Cookies]]: mecanismo HTTP del user agent con alcance, ciclo de vida y riesgos propios.
- [[Sessions]]: contexto temporal de aplicación; se mantiene separado de la cookie que suele transportar su identificador.

No hace falta crear una nota adicional llamada “Ciclo Request/Response”: el ciclo es la relación entre [[Request]] y [[Response]] y queda representado en esta ruta, en el mapa del módulo y en las propias notas.

### Prerrequisitos y límites que conservan nota propia

- [[Cliente y servidor]]: modelo reutilizable en redes, backend, frontend y sistemas distribuidos.
- [[IP]]: protocolo de direccionamiento, distinto de DNS y de un puerto.
- [[Puerto]]: concepto que evita confundir dirección de máquina, servicio de red y [[Endpoint]].
- [[DNS]]: tecnología de nombres con funcionamiento y trade-offs propios.
- [[TCP]]: protocolo de transporte con garantías y costes propios.
- [[TLS]]: protocolo de seguridad independiente de HTTP.
- [[HTTPS]]: composición que suele confundirse tanto con HTTP como con TLS.

### Ideas que permanecen dentro de las notas existentes

- IPv4 e IPv6 son secciones de [[IP]], no notas separadas en este nivel.
- El three-way handshake, el orden, las retransmisiones y el cierre son secciones de [[TCP]].
- Resolver, caché y tipos de registro básicos son secciones de [[DNS]].
- El TLS handshake y la negociación son secciones de [[TLS]] en profundidad básica.
- El ciclo Request/Response, el request target, las clases de status code y cada método o header concreto no necesitan notas individuales en este nivel.
- Una session cookie es una variante de ciclo de vida de [[Cookies|cookie]], no una tercera nota ni un sinónimo de [[Sessions|sesión de aplicación]].
- El procesamiento interno del servidor no pertenece a HTTP: se menciona para cerrar el ciclo, pero su arquitectura se desarrollará en módulos de Backend.

### Contenido que debe enlazarse en vez de duplicarse

- Los roles que inician y atienden la interacción se explican en [[Cliente y servidor]].
- El transporte de HTTP/1.1 y HTTP/2 se enlaza desde [[TCP]]; las excepciones de HTTP/3 se mantienen como contexto, no como un segundo tutorial de transporte.
- La protección del intercambio pertenece a [[TLS]] y [[HTTPS]], no a las notas de Request, Response o Body.
- [[Headers]] explica el mecanismo de transporte; [[Cookies]] explica almacenamiento, alcance y devolución; [[Sessions]] explica el estado de aplicación asociado.
- Los reintentos seguros se conectan con [[Idempotencia]] desde [[Request]] y [[HTTP Methods]].
- [[API]], [[Endpoint]] y [[API REST]] reutilizan HTTP y sus mensajes sin redefinirlos.
- [[Payload]] conserva el significado general de “datos útiles”; [[Body]] explica la estructura específica de HTTP.

### Conceptos de apoyo para módulos posteriores

- `URL` merece una nota independiente por su relación con DNS, HTTP y [[Endpoint]], pero no se añade al alcance actual.
- `Certificado digital` merece una nota independiente dentro de Seguridad.
- `Encryption`, `Hashing` y autenticación deben enlazarse desde [[TLS]] cuando existan; no se duplicará su explicación profunda dentro de TLS.
- UDP, QUIC, CORS, Proxy y Reverse Proxy quedan fuera de este módulo.

## Módulo 2 — APIs sobre fundamentos web

18. [[API]]
19. [[Endpoint]]
20. [[API REST]]

Este bloque debe enlazar al módulo anterior en vez de volver a explicar cliente/servidor, HTTP, HTTPS o la estructura de los mensajes.

## Módulo 3 — Eventos y formas de comunicación

21. [[Event]]
22. [[Payload]]
23. [[Polling]]
24. [[Webhook]]
25. [[Idempotencia]]
26. [[WebSocket]]

Este bloque debe reutilizar HTTP, request/response y endpoint. La diferencia entre [[Body]] y [[Payload]] debe explicarse mediante enlaces, no repitiendo ambas definiciones.

## Laboratorios existentes

- [[Laboratorio - API REST con FastAPI]]
- [[Laboratorio - Webhook con FastAPI]]

Los laboratorios pertenecen a los módulos 2 y 3; no son prerrequisitos de Fundamentos de comunicación web.
