---
tipo: especificacion
estado: activo
---

# Estándar de Contenido

Cada nota debe intentar responder:

1. ¿Qué problema existe?
2. ¿Por qué importa?
3. ¿Cuál es la idea intuitiva?
4. ¿Cómo se llama técnicamente?
5. ¿Cómo funciona?
6. ¿Dónde encaja?
7. ¿Cuándo usarlo?
8. ¿Cuándo NO usarlo?
9. ¿Qué trade-offs introduce?
10. ¿Qué debo aprender antes y después?

## Orden recomendado

### 🎯 Resumen rápido
Una frase memorable.

### ❓ ¿Qué problema resuelve?
Introducir una situación real.

### 💡 Idea antes del nombre técnico
Explicar la solución sin depender todavía de jerga.

### 🏷️ Nombre técnico
Introducir el término formal.

### 🧠 Explicación sencilla
Construir intuición.

### 🌎 Analogía
Usarla solo cuando mejore comprensión.

### 🧩 Términos relacionados
Usar `[[Wikilinks]]`.

### 🗺️ Mapa visual
Mermaid cuando aporte comprensión.

### 🔬 ¿Qué ocurre realmente?
Profundización técnica.

### 🐍 Ejemplo mínimo
Python cuando ayude a observar el concepto.

### 🏗️ Arquitectura real
Mostrar dónde aparece.

### ✅ Cuándo usarlo
Casos apropiados.

### 🚫 Cuándo NO usarlo
Evitar soluciones universales.

### ⚖️ Trade-offs y alternativas
Explicar beneficios y costes.

### ❌ Errores conceptuales frecuentes
Corregir confusiones típicas.

### 🔗 Relaciones
Prerrequisitos y relacionados.

### 🧭 Qué aprender después
Mantener continuidad pedagógica.

## Profundidad progresiva

```text
1. Intuición
2. Funcionamiento técnico
3. Implicaciones arquitectónicas
```

No empezar directamente en el nivel 3.

## Código
Priorizar Python y ejemplos pequeños. Cuando corresponda: FastAPI, PostgreSQL, Redis.

## Mermaid
Preferir:
- `flowchart` para relaciones;
- `sequenceDiagram` para interacción temporal;
- `stateDiagram-v2` para estados;
- `erDiagram` para datos.

Evitar diagramas gigantes en notas individuales.

## Frontmatter sugerido

```yaml
---
tipo: concepto
dominio:
nivel:
estado: borrador
prerrequisitos: []
relacionados: []
---
```

Estados:
- semilla
- borrador
- revisado
- estable

Niveles:
- fundamental
- basico
- intermedio
- avanzado
