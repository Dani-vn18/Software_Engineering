---
tipo: especificacion
estado: activo
---

# Arquitectura del Conocimiento

## Objetivo
Representar Ingeniería de Software como una red navegable de conocimiento, no como un glosario de tecnologías.

La cadena mental preferida es:

```text
Problema
   ↓
Principio
   ↓
Concepto
   ↓
Patrón
   ↓
Tecnología
   ↓
Implementación
```

No todos los temas requieren las seis capas, pero esta estructura guía el razonamiento.

## Tipos de conocimiento

### Problema
Necesidad, restricción, fallo o tensión real.

Ejemplo:
> La aplicación repite miles de veces una consulta costosa.

### Principio
Idea general que orienta decisiones.

Ejemplos: Separation of Concerns, Loose Coupling, Least Privilege.

### Concepto
Idea técnica independiente de una herramienta concreta.

Ejemplos: [[Cache]], [[Queue]], [[Authentication]], [[Transaction]], [[API]].

### Patrón
Forma recurrente de organizar una solución.

Ejemplos: Cache-Aside, Circuit Breaker, Publisher/Subscriber.

### Tecnología
Herramienta, producto, framework, protocolo o plataforma concreta.

```text
Concepto: Cache
Tecnología: Redis
```

### Implementación
Uso concreto dentro de código o arquitectura.

```text
Redis + FastAPI + redis-py
```

### Laboratorio
Demostración mínima para observar el concepto funcionando.

## Source of Truth

El conocimiento esencial vive en Markdown:

```text
Markdown
   ├── Wikilinks
   ├── YAML / Properties
   ├── Mermaid
   └── Código
```

Las capas visuales son progresivas:

```text
Markdown → Mermaid → CSS → Canvas/SVG → HTML/JS → Web
```

Eliminar una capa visual nunca debe eliminar conocimiento esencial.

## Granularidad

Crear una nota independiente cuando una idea:
- aparece repetidamente;
- es prerrequisito;
- tiene relaciones con varios dominios;
- puede confundirse con otros conceptos;
- merece profundidad propia.

No crear una nota para cada término incidental.

## Separaciones importantes

```text
Queue = concepto
RabbitMQ = tecnología
```

```text
Container = concepto
Docker = tecnología
```

```text
Cache = concepto
Cache-Aside = patrón
Redis = tecnología
```
