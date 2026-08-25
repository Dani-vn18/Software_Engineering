---
tipo: roadmap
estado: activo
---

# Roadmap

## Principio
No perseguir cantidad de notas.

La métrica principal es:

> ¿El mapa permite recorrer una idea desde el problema hasta una decisión técnica razonada?

## Fase 0 — Gobierno
- [x] AGENTS.md
- [x] Arquitectura del conocimiento
- [x] Estándar de contenido
- [x] Taxonomía inicial
- [x] Checklist de calidad
- [ ] Revisar plantillas
- [x] Inicializar Git
- [x] Ejecutar auditoría inicial con Codex

## Estado real de la bóveda

> Auditoría inicial realizada el 2026-08-24 y cifras actualizadas el 2026-08-25. Este estado describe lo que existe; la amplitud de la taxonomía no se interpreta como una orden de crear todas sus notas.

### Estructura actual

- Hay 42 archivos Markdown: 32 de contenido y navegación, 6 especificaciones, 2 plantillas, `AGENTS.md` y `README.md`.
- El contenido se distribuye en 1 home, 1 mapa general, 19 conceptos, 2 problemas, 6 tecnologías, 2 laboratorios y 1 ruta de aprendizaje.
- La bóveda está concentrada en comunicación web y backend. Ya distingue conceptos de protocolos concretos, pero todavía no hay notas de principio o patrón ni implementaciones separadas de los laboratorios.
- Los dos laboratorios usan FastAPI como tecnología concreta, pero no existe una nota de tecnología para FastAPI. Esto no es prioritario hasta consolidar los conceptos que demuestran.
- Git ya está inicializado y el árbol de trabajo estaba limpio al comenzar esta auditoría.

### Notas existentes y madurez

- Las 19 notas conceptuales incluyen [[Cliente y servidor]], [[Puerto]], [[Cookies]] y [[Sessions]]. Seis conceptos heredados permanecen en `semilla`; `API`, `API REST` y `Webhook` conservan el estado no estándar `inicial`; diez conceptos están `revisado`.
- Las seis notas de tecnología son [[IP]], [[DNS]], [[TCP]], [[TLS]], [[HTTP]] y [[HTTPS]], todas en estado `revisado`. HTTP se reclasificó y movió desde Conceptos porque la arquitectura de la bóveda define los protocolos como tecnologías.
- Las semillas y las tres notas en estado `inicial` continúan siendo deuda de contenido. El módulo implementado no implica que el bloque posterior de APIs o eventos esté revisado.
- El problema “Dos sistemas necesitan comunicarse” ya conduce, mediante la ruta y el mapa, desde los roles hasta HTTPS, Cookies, Sessions y la frontera con API. El segundo problema y los laboratorios pertenecen a módulos posteriores.

### Duplicados potenciales, nombres y metadatos

- No hay nombres de archivo duplicados ni dos notas que representen inequívocamente el mismo nodo.
- La frontera entre [[Body]] y [[Payload]] ya está definida en Body: content/body pertenece a la estructura y versión de HTTP; payload es una idea más general sobre datos útiles. La nota Payload deberá alinearse cuando se audite el módulo de eventos, sin duplicar esta explicación.
- `API` y `API REST` deben mantenerse separadas, pero la segunda necesita explicar con más precisión qué añade REST para no repetir la definición genérica de API.
- `Idempotencia` representa el nodo `Idempotency` de la taxonomía. `Cliente y servidor` representa “Cliente/Servidor” sin usar `/` en el nombre de archivo, y `Puerto` normaliza la capitalización de “puerto”. Aún falta una política general para nombres en español y términos estándar en English.
- [[Request]], [[Response]], [[Headers]], [[Body]], [[Cookies]] y [[Sessions]] usan `dominio: internet-y-redes`. [[HTTP Methods]] y [[Status Codes]] se alinearon con `dominio: backend` según la taxonomía. `Event` e `Idempotencia` todavía figuran como backend, aunque corresponden principalmente a Sistemas Distribuidos. `Payload` no aparece en la taxonomía.
- Tres notas de contenido —el segundo problema y los dos laboratorios— no declaran `estado`. El mapa y la ruta están `revisado`; el problema principal ahora declara `estado: semilla`.
- Las plantillas todavía usan varios encabezados H1 y listas vacías ambiguas en el frontmatter. Las notas revisadas del módulo ya normalizan la jerarquía a un solo H1, pero la plantilla sigue siendo deuda de gobierno antes de crear nuevos módulos.

### Wikilinks y navegación

- Todos los Wikilinks de las 32 notas de contenido y navegación resuelven a archivos existentes.
- [[Problema - Dos sistemas necesitan comunicarse]] ya recibe enlaces desde la ruta y el mapa. `Problema - Necesito saber cuándo ocurre algo` continúa sin enlaces entrantes y debe integrarse cuando se audite el bloque de eventos.
- El home funciona como índice y enlaza todo el primer bloque, pero depende de una lista manual extensa.
- El mapa general recibe un enlace desde el home y ofrece navegación Markdown para todos los nodos del módulo actual.
- `Arquitectura del Conocimiento.md` contiene cuatro Wikilinks ilustrativos todavía no resueltos: `Cache`, `Queue`, `Authentication` y `Transaction`. Son nodos futuros, no contenido actual, pero aparecen como enlaces pendientes en el grafo global.

### Rutas ya creadas

- Solo existe [[Ruta - APIs y Comunicación]]. Todos sus Wikilinks resuelven correctamente.
- La ruta comienza con el problema existente y enlaza [[Cliente y servidor]], [[IP]], [[Puerto]], [[DNS]] y [[TCP]] antes de [[HTTP]]; después recorre sus mensajes, [[TLS]], [[HTTPS]], [[Cookies]] y [[Sessions]].
- El bloque de eventos se reordenó para introducir [[Event]] y [[Payload]] antes de [[Webhook]], seguido por [[Idempotencia]]. La segunda nota de problema aún no está integrada.
- La secuencia indicada dentro de [[API]] no coincide completamente con la ruta: la nota propone aprender HTTP después de API, mientras la ruta coloca HTTP antes.

### Diferencias frente a la taxonomía

- La taxonomía enumera 251 entradas en 18 dominios; `TLS` aparece tanto en Internet y Redes como en Seguridad. Existen 22 coincidencias exactas con nombres de nota, correspondientes a 21 términos únicos.
- Al reconocer `Cliente y servidor` como “Cliente/Servidor”, `Puerto` como “puerto” e `Idempotencia` como `Idempotency`, 24 términos taxonómicos tienen cobertura semántica, aproximadamente el 10 %. `Payload` continúa fuera de la lista taxonómica.
- En Internet y Redes, el módulo cubre Cliente/Servidor, IP, puerto, DNS, TCP, TLS, HTTP, HTTPS, la estructura básica de mensajes, Cookies y Sessions. Quedan UDP, CORS, Proxy y Reverse Proxy.
- En Backend faltan `Resource`, `JSON`, `Serialization`, `Validation`, `Middleware`, `Background Job`, `Worker`, `Scheduler`, `Rate Limiting` y `Pagination`. No son prerrequisitos inmediatos para reparar el inicio de la ruta.
- Los demás dominios están aún sin desarrollar, salvo `Event` e `Idempotencia` en Sistemas Distribuidos y la relación transversal de `TLS` con Seguridad. Esto es coherente con una construcción modular y no debe corregirse mediante generación masiva.
- El mapa general muestra solo 8 agrupaciones, combina Cloud con DevOps y omite varias áreas de la taxonomía, entre ellas Programación, Sistemas Distribuidos, Testing y Calidad, Git y Colaboración, Observabilidad, Frontend, Aplicaciones Móviles, Data Engineering e Ingeniería de Agentes IA.

## Módulo seleccionado — Fundamentos de comunicación web

**Estado:** implementado y auditado; las ocho notas de fundamentos y las ocho notas del alcance HTTP están `revisado`.

**Alcance:** Cliente/Servidor, IP, Puerto, DNS, TCP, TLS, HTTP y HTTPS, junto con Request, Response, Headers, Body, Methods, Status Codes, Cookies y Sessions.

**Orden pedagógico mínimo:**

```text
Problema: dos sistemas necesitan comunicarse
→ Cliente y servidor
→ IP y Puerto
→ DNS
→ TCP
→ HTTP
→ Request/Response
→ Methods/Status Codes
→ Headers/Body
→ TLS
→ HTTPS
→ Cookies
→ Sessions
→ API
```

**Notas implementadas:** los conceptos [[Cliente y servidor]], [[Puerto]], [[Request]], [[Response]], [[Headers]], [[Body]], [[HTTP Methods]], [[Status Codes]], [[Cookies]] y [[Sessions]]; las tecnologías [[IP]], [[DNS]], [[TCP]], [[TLS]] y [[HTTPS]]; y la reimplementación de [[HTTP]] con plantilla de tecnología.

**Contenido integrado:** la nota de problema existente; el ciclo y estructura de [[HTTP]]; el estado web mediante [[Cookies]] y [[Sessions]]; y [[API]] como frontera del siguiente módulo.

**Decisiones de granularidad:** IPv4/IPv6, registros DNS básicos, TCP handshake y TLS handshake permanecen como secciones internas. `URL` y `Certificado digital` merecen notas independientes, pero quedan para módulos posteriores. La criptografía profunda se enlazará desde Seguridad y no se duplicará en TLS.

**Fuera de alcance:** UDP, QUIC, CORS, Proxy, Reverse Proxy, sockets en código y configuración de infraestructura.

- [x] Revisar contenido y duplicados del módulo
- [x] Definir prerrequisitos y orden pedagógico
- [x] Actualizar [[Ruta - APIs y Comunicación]]
- [x] Actualizar [[Mapa - Ingeniería de Software]]
- [x] Implementar las siete notas nuevas y reclasificar [[HTTP]]
- [x] Aplicar el Checklist de Calidad a las ocho notas del alcance
- [x] Auditar y completar [[Request]], [[Response]], [[Headers]], [[Body]], [[HTTP Methods]], [[Status Codes]], [[Cookies]] y [[Sessions]]

### Foco de trabajo — HTTP y ciclo Request/Response (2026-08-25)

**Estado:** arquitectura pedagógica revisada. No se crearon ni reescribieron notas de contenido en esta pasada; las siete notas existentes conservan su estado `revisado`.

**Contenido existente:** [[HTTP]], [[Request]], [[Response]], [[HTTP Methods]], [[Status Codes]], [[Headers]] y [[Body]]. No se detectó un vacío que justifique otra nota para el ciclo completo.

**Prerrequisitos mínimos:** el problema [[Problema - Dos sistemas necesitan comunicarse]], los roles de [[Cliente y servidor]] y una intuición de transporte obtenida de [[TCP]]. [[IP]], [[Puerto]] y [[DNS]] pertenecen al recorrido previo de red; no deben repetirse dentro de este submódulo.

**Orden pedagógico mínimo:**

```text
HTTP
→ Request
→ Response
→ HTTP Methods
→ Status Codes
→ Headers
→ Body
```

El ciclo completo se introduce antes de descomponer su semántica. Methods se estudia como intención de la request; Status Codes como resultado de la response; Headers y Body se estudian después porque atraviesan ambos tipos de mensaje.

**Decisión de granularidad:** las siete ideas anteriores conservan notas independientes. El ciclo Request/Response, el request target, cada método, cada header y las clases de status code permanecen como relaciones o secciones internas. `URL` sigue siendo candidata a nota independiente antes de profundizar [[Endpoint]] y [[API REST]].

**Reutilización:** enlazar [[Cliente y servidor]], [[TCP]], [[TLS]], [[HTTPS]], [[Idempotencia]], [[Payload]], [[API]], [[Endpoint]] y [[API REST]] desde el punto pertinente. No duplicar en este módulo transporte, seguridad del canal, reintentos, payload general ni diseño de APIs.

- [x] Revisar notas existentes y posibles duplicados
- [x] Identificar prerrequisitos y frontera con otros módulos
- [x] Definir el orden pedagógico mínimo
- [x] Registrar decisiones de granularidad y reutilización
- [x] Actualizar [[Ruta - APIs y Comunicación]] y [[Mapa - Ingeniería de Software]]
- [x] Desarrollar o modificar notas solo en una iteración posterior y con un objetivo conceptual concreto

### Implementación — Mensajes HTTP, Cookies y Sessions (2026-08-25)

**Estado:** implementado y auditado con el Checklist de Calidad.

**Alcance cerrado:** [[Request]], [[Response]], [[Headers]], [[Body]], [[HTTP Methods]], [[Status Codes]], [[Cookies]] y [[Sessions]]. Las seis primeras notas ya estaban desarrolladas y recibieron una auditoría focalizada; Cookies y Sessions se crearon con plantilla de concepto.

**Orden aplicado:**

```text
HTTP
→ Request
→ Response
→ HTTP Methods
→ Status Codes
→ Headers
→ Body
→ TLS y HTTPS
→ Cookies
→ Sessions
→ API
```

**Decisiones conceptuales:**

- Cookie se define como almacenamiento y transporte controlado por el user agent; no como sesión, autenticación ni autorización.
- Session se define como contexto temporal de aplicación entre interacciones; una cookie suele transportar solo su identificador.
- Session cookie permanece como variante de persistencia de una cookie, no como nota independiente.
- Methods y Status Codes se alinearon con el dominio Backend indicado por la taxonomía, aunque conservan HTTP como prerrequisito.
- El transporte se explica en [[Headers]], la protección en [[HTTPS]] y el estado útil en [[Sessions]]; las notas nuevas enlazan estas capas sin repetirlas.
- No se añadieron CORS, CSRF, autenticación, autorización, tokens ni almacenamiento concreto de sesiones. Se mencionan solo cuando delimitan un riesgo o una alternativa imprescindible.

**Checklist aplicado:**

- [x] Exactitud conceptual y separación entre protocolo, estado e implementación
- [x] Problema e intuición antes del término técnico
- [x] Cuándo usar, cuándo no, trade-offs y alternativas
- [x] Errores conceptuales, prerrequisitos y siguiente aprendizaje
- [x] Wikilinks resolubles y enlaces entrantes para las dos notas nuevas
- [x] Mermaid limitado a los dos ciclos temporales donde mejora la comprensión
- [x] Sin ejemplos Python innecesarios ni dependencias de implementación
- [x] Ruta, mapa y navegación principal actualizados

### Auditoría de calidad — HTTP y ciclo Request/Response (2026-08-25)

**Resultado:** las nueve notas del recorrido —[[HTTP]], [[Request]], [[Response]], [[HTTP Methods]], [[Status Codes]], [[Headers]], [[Body]], [[Cookies]] y [[Sessions]]— permanecen en estado `revisado`. No se detectaron duplicados, Wikilinks rotos, notas huérfanas ni código innecesario.

**Correcciones aplicadas:**

- HTTP ya no reduce headers a metadata y enlaza explícitamente el estado de aplicación con Cookies y Sessions.
- Request dejó de presentarse como necesariamente autocontenida; puede referenciar estado explícito sin cambiar la semántica stateless de HTTP.
- HTTP Methods declara Response como prerrequisito, precisa que PATCH no es idempotente por definición y corrige la intuición de DELETE.
- Status Codes declara Methods como prerrequisito, incorpora el desafío obligatorio de `401` y evita presentar `403` como respuesta genérica a una sesión vencida.
- Headers y Body declaran Methods y Status Codes como prerrequisitos pedagógicos, en coherencia con el orden de la ruta.
- El frontmatter separa prerrequisitos de relaciones laterales para no registrar el mismo enlace en ambas propiedades.
- Los términos adelantados reciben una intuición local mínima: Request introduce [[Idempotencia]] como ausencia de efecto adicional al repetir, Methods distingue autenticación de autorización y Cookies define CSRF antes de usar el acrónimo.
- Cookies distingue una cookie host-only de una con `Domain` y aclara que el header `Cookie` no devuelve atributos como `Path`, expiración o flags.
- Sessions deja explícito que la expiración debe aplicarse server-side y que firmar estado autocontenido no aporta confidencialidad.
- El Mermaid del módulo se redujo de 18 a 11 nodos y eliminó la repetición de IP, Puerto, DNS, TCP, problema y frontera con API; esa navegación continúa en Markdown y en la ruta.
- Los ejemplos del módulo son mensajes HTTP y diagramas de secuencia pequeños; no se añadió Python porque no aportaría observabilidad adicional al concepto.

**Checklist:** exactitud, progresión pedagógica, clasificación concepto/tecnología, trade-offs, “cuándo NO”, prerrequisitos, enlaces entrantes, frontmatter y legibilidad Mermaid verificados.

### Auditoría del módulo — 2026-08-24

Correcciones aplicadas:

- Se reemplazó “URL” por **request target** en Request y se explicó la diferencia sin crear una nota nueva.
- Headers dejó de presentarse como simple metadata: algunos fields modifican o controlan la semántica HTTP.
- Body distingue el content abstracto de HTTP, el message body dependiente de versión y el concepto general [[Payload]].
- HTTP Methods ya no reduce POST a “crear” y diferencia safety, [[Idempotencia]], PUT y PATCH.
- Status Codes precisa las clases, `202`, `401`, `403` y respuestas sin contenido.
- TCP aclara que “confiable” no significa conexión infalible ni confirmación de negocio.
- DNS se representa como paso opcional cuando ya existe una dirección IP; no como requisito técnico de TCP.
- TLS y HTTPS delimitan protección del canal, terminación TLS y metadata observable.
- La ruta declara por separado los prerrequisitos de las seis notas que componen un mensaje HTTP, evitando agrupaciones que ocultaban dependencias.
- Los diagramas lineales usan aristas explícitas y el mapa mantiene DNS como una rama opcional, sin saltos pedagógicos ni Mermaid innecesariamente complejo.
- Los 15 nodos del recorrido auditado hasta HTTPS tienen prerrequisitos, trade-offs, “cuándo NO”, errores frecuentes y enlaces entrantes.

### Deuda futura del módulo

- Crear `URL` antes de profundizar [[Endpoint]] y [[API REST]]; la distinción con request target está explicada provisionalmente dentro de [[Request]].
- Crear `Certificado digital`, `Encryption` y `Hashing` dentro del futuro módulo de Seguridad antes de llevar [[TLS]] a nivel intermedio.
- Crear UDP y QUIC antes de profundizar HTTP/3; por ahora solo se documentan como excepción para no enseñar que todo HTTP depende de TCP.
- Crear los prerrequisitos de Seguridad —Authentication, Authorization, CSRF y XSS— antes de elevar [[Cookies]] o [[Sessions]] a nivel intermedio; sus riesgos solo se delimitan en este módulo básico.
- Posponer cookie prefixes, cookies particionadas y políticas de third-party cookies hasta un módulo avanzado de navegador y seguridad; son detalles evolutivos, no prerrequisitos del ciclo básico.
- Tratar almacenes concretos, replicación, afinidad y consistencia de sesiones cuando existan los módulos de Backend y Persistencia; [[Sessions]] conserva por ahora el trade-off arquitectónico sin presentar un producto como concepto.
- Diseñar más adelante un laboratorio pequeño para observar resolución DNS, conexión TCP, handshake TLS, mensajes HTTP, `Set-Cookie`/`Cookie` e invalidación server-side. No es necesario para comprender las notas actuales.
- Promover las notas de `revisado` a `estable` solo después de una revisión independiente o retroalimentación de aprendizaje.

## Fase 1 — Fundamentos de comunicación web
Construir en este orden aproximado:

```text
Cliente/Servidor
→ IP/Puerto/DNS
→ TCP
→ HTTP
→ Request/Response
→ Methods/Status Codes
→ Headers/Body
→ TLS
→ HTTPS
→ Cookies/Sessions
→ API
→ Endpoint
→ API REST
→ Webhook/Polling/WebSocket
```

No introducir todavía Kafka, Kubernetes ni microservicios.

## Fase 2 — Persistencia
Database → Relational Database → SQL → Keys/Constraints → Index → Transaction → ACID.

## Fase 3 — Backend asíncrono
Trabajo lento → Background Job → Queue → Worker → Retry → Idempotency.

## Fase 4 — Arquitectura
Construir después de comunicación, datos y asincronía.

## Fase 5 — Cloud, DevOps y Observabilidad
Construir sobre sistemas ya comprendidos.

## Fase 6 — IA e Ingeniería de Agentes
Conectar LLM, RAG, Tools, Agents y MCP con fundamentos de software tradicionales.
