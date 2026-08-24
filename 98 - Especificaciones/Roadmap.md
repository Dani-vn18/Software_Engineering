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

> Auditoría inicial realizada el 2026-08-24. Este estado describe lo que existe; la amplitud de la taxonomía no se interpreta como una orden de crear todas sus notas.

### Estructura actual

- Hay 40 archivos Markdown: 30 de contenido y navegación, 6 especificaciones, 2 plantillas, `AGENTS.md` y `README.md`.
- El contenido se distribuye en 1 home, 1 mapa general, 17 conceptos, 2 problemas, 6 tecnologías, 2 laboratorios y 1 ruta de aprendizaje.
- La bóveda está concentrada en comunicación web y backend. Ya distingue conceptos de protocolos concretos, pero todavía no hay notas de principio o patrón ni implementaciones separadas de los laboratorios.
- Los dos laboratorios usan FastAPI como tecnología concreta, pero no existe una nota de tecnología para FastAPI. Esto no es prioritario hasta consolidar los conceptos que demuestran.
- Git ya está inicializado y el árbol de trabajo estaba limpio al comenzar esta auditoría.

### Notas existentes y madurez

- Las 17 notas conceptuales incluyen [[Cliente y servidor]] y [[Puerto]]. Seis conceptos heredados permanecen en `semilla`; `API`, `API REST` y `Webhook` conservan el estado no estándar `inicial`; ocho conceptos están `revisado`.
- Las seis notas de tecnología son [[IP]], [[DNS]], [[TCP]], [[TLS]], [[HTTP]] y [[HTTPS]], todas en estado `revisado`. HTTP se reclasificó y movió desde Conceptos porque la arquitectura de la bóveda define los protocolos como tecnologías.
- Las semillas y las tres notas en estado `inicial` continúan siendo deuda de contenido. El módulo implementado no implica que el bloque posterior de APIs o eventos esté revisado.
- El problema “Dos sistemas necesitan comunicarse” ya conduce, mediante la ruta y el mapa, desde los roles hasta HTTPS y la frontera con API. El segundo problema y los laboratorios pertenecen a módulos posteriores.

### Duplicados potenciales, nombres y metadatos

- No hay nombres de archivo duplicados ni dos notas que representen inequívocamente el mismo nodo.
- La frontera entre [[Body]] y [[Payload]] ya está definida en Body: content/body pertenece a la estructura y versión de HTTP; payload es una idea más general sobre datos útiles. La nota Payload deberá alinearse cuando se audite el módulo de eventos, sin duplicar esta explicación.
- `API` y `API REST` deben mantenerse separadas, pero la segunda necesita explicar con más precisión qué añade REST para no repetir la definición genérica de API.
- `Idempotencia` representa el nodo `Idempotency` de la taxonomía. `Cliente y servidor` representa “Cliente/Servidor” sin usar `/` en el nombre de archivo, y `Puerto` normaliza la capitalización de “puerto”. Aún falta una política general para nombres en español y términos estándar en English.
- [[Request]], [[Response]], [[Headers]], [[Body]], [[HTTP Methods]] y [[Status Codes]] ya usan `dominio: internet-y-redes`. `Event` e `Idempotencia` todavía figuran como backend, aunque corresponden principalmente a Sistemas Distribuidos. `Payload` no aparece en la taxonomía.
- Tres notas de contenido —el segundo problema y los dos laboratorios— no declaran `estado`. El mapa y la ruta están `revisado`; el problema principal ahora declara `estado: semilla`.
- Las plantillas y las notas desarrolladas usan varios encabezados H1 dentro del mismo documento. La revisión pendiente de plantillas debe corregir jerarquía de encabezados, listas vacías del frontmatter y consistencia de propiedades antes de crear nuevos módulos.

### Wikilinks y navegación

- Todos los Wikilinks de las 30 notas de contenido resuelven a archivos existentes.
- [[Problema - Dos sistemas necesitan comunicarse]] ya recibe enlaces desde la ruta y el mapa. `Problema - Necesito saber cuándo ocurre algo` continúa sin enlaces entrantes y debe integrarse cuando se audite el bloque de eventos.
- El home funciona como índice y enlaza todo el primer bloque, pero depende de una lista manual extensa.
- El mapa general recibe un enlace desde el home y ofrece navegación Markdown para todos los nodos del módulo actual.
- `Arquitectura del Conocimiento.md` contiene cuatro Wikilinks ilustrativos todavía no resueltos: `Cache`, `Queue`, `Authentication` y `Transaction`. Son nodos futuros, no contenido actual, pero aparecen como enlaces pendientes en el grafo global.

### Rutas ya creadas

- Solo existe [[Ruta - APIs y Comunicación]]. Todos sus Wikilinks resuelven correctamente.
- La ruta comienza con el problema existente y enlaza [[Cliente y servidor]], [[IP]], [[Puerto]], [[DNS]] y [[TCP]] antes de [[HTTP]], seguido por [[TLS]] y [[HTTPS]].
- El bloque de eventos se reordenó para introducir [[Event]] y [[Payload]] antes de [[Webhook]], seguido por [[Idempotencia]]. La segunda nota de problema aún no está integrada.
- La secuencia indicada dentro de [[API]] no coincide completamente con la ruta: la nota propone aprender HTTP después de API, mientras la ruta coloca HTTP antes.

### Diferencias frente a la taxonomía

- La taxonomía enumera 251 entradas en 18 dominios; `TLS` aparece tanto en Internet y Redes como en Seguridad. Existen 20 coincidencias exactas con nombres de nota, correspondientes a 19 términos únicos.
- Al reconocer `Cliente y servidor` como “Cliente/Servidor”, `Puerto` como “puerto” e `Idempotencia` como `Idempotency`, 23 entradas taxonómicas tienen cobertura semántica, aproximadamente el 9 %. `Payload` continúa fuera de la lista taxonómica.
- En Internet y Redes, el módulo cubre Cliente/Servidor, IP, puerto, DNS, TCP, TLS, HTTP, HTTPS y la estructura básica de mensajes. Quedan UDP, Cookies, Sessions, CORS, Proxy y Reverse Proxy.
- En Backend faltan `Resource`, `JSON`, `Serialization`, `Validation`, `Middleware`, `Background Job`, `Worker`, `Scheduler`, `Rate Limiting` y `Pagination`. No son prerrequisitos inmediatos para reparar el inicio de la ruta.
- Los demás dominios están aún sin desarrollar, salvo `Event` e `Idempotencia` en Sistemas Distribuidos y la relación transversal de `TLS` con Seguridad. Esto es coherente con una construcción modular y no debe corregirse mediante generación masiva.
- El mapa general muestra solo 8 agrupaciones, combina Cloud con DevOps y omite varias áreas de la taxonomía, entre ellas Programación, Sistemas Distribuidos, Testing y Calidad, Git y Colaboración, Observabilidad, Frontend, Aplicaciones Móviles, Data Engineering e Ingeniería de Agentes IA.

## Módulo seleccionado — Fundamentos de comunicación web

**Estado:** implementado y auditado; las ocho notas principales y las seis notas de estructura HTTP están `revisado`.

**Alcance:** Cliente/Servidor, IP, Puerto, DNS, TCP, TLS, HTTP y HTTPS, junto con la estructura de mensajes HTTP ya existente.

**Orden pedagógico mínimo:**

```text
Problema: dos sistemas necesitan comunicarse
→ Cliente y servidor
→ IP y Puerto
→ DNS
→ TCP
→ HTTP
→ Request/Response
→ Headers/Body y Methods/Status Codes
→ TLS
→ HTTPS
→ API
```

**Notas implementadas:** los conceptos [[Cliente y servidor]] y [[Puerto]]; las tecnologías [[IP]], [[DNS]], [[TCP]], [[TLS]] y [[HTTPS]]; y la reimplementación de [[HTTP]] con plantilla de tecnología.

**Contenido integrado:** la nota de problema existente; [[HTTP]], [[Request]], [[Response]], [[Headers]], [[Body]], [[HTTP Methods]] y [[Status Codes]]; y [[API]] como frontera del siguiente módulo.

**Decisiones de granularidad:** IPv4/IPv6, registros DNS básicos, TCP handshake y TLS handshake permanecen como secciones internas. `URL` y `Certificado digital` merecen notas independientes, pero quedan para módulos posteriores. La criptografía profunda se enlazará desde Seguridad y no se duplicará en TLS.

**Fuera de alcance:** UDP, QUIC, Cookies, Sessions, CORS, Proxy, Reverse Proxy, sockets en código y configuración de infraestructura.

- [x] Revisar contenido y duplicados del módulo
- [x] Definir prerrequisitos y orden pedagógico
- [x] Actualizar [[Ruta - APIs y Comunicación]]
- [x] Actualizar [[Mapa - Ingeniería de Software]]
- [x] Implementar las siete notas nuevas y reclasificar [[HTTP]]
- [x] Aplicar el Checklist de Calidad a las ocho notas del alcance
- [x] Auditar y completar [[Request]], [[Response]], [[Headers]], [[Body]], [[HTTP Methods]] y [[Status Codes]]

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
- Los 14 nodos del recorrido tienen prerrequisitos, trade-offs, “cuándo NO”, errores frecuentes y enlaces entrantes.

### Deuda futura del módulo

- Crear `URL` antes de profundizar [[Endpoint]] y [[API REST]]; la distinción con request target está explicada provisionalmente dentro de [[Request]].
- Crear `Certificado digital`, `Encryption` y `Hashing` dentro del futuro módulo de Seguridad antes de llevar [[TLS]] a nivel intermedio.
- Crear UDP y QUIC antes de profundizar HTTP/3; por ahora solo se documentan como excepción para no enseñar que todo HTTP depende de TCP.
- Diseñar más adelante un laboratorio pequeño para observar resolución DNS, conexión TCP, handshake TLS y mensajes HTTP. No es necesario para comprender las notas actuales.
- Promover las notas de `revisado` a `estable` solo después de una revisión independiente o retroalimentación de aprendizaje.

## Fase 1 — Fundamentos de comunicación web
Construir en este orden aproximado:

```text
Cliente/Servidor
→ IP/Puerto/DNS
→ TCP
→ HTTP
→ Request/Response
→ Headers/Body
→ TLS
→ HTTPS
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
