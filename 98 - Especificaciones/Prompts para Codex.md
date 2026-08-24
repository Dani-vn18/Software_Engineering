---
tipo: especificacion
estado: activo
---

# Prompts para Codex

## Prompt 0 — Auditoría inicial

```text
Lee AGENTS.md y todas las especificaciones que referencia.

Analiza la bóveda completa antes de modificarla.

No generes todavía contenido masivo.

Quiero un diagnóstico de:
- estructura actual;
- notas existentes;
- duplicados potenciales;
- inconsistencias de nombres;
- Wikilinks relevantes;
- rutas ya creadas;
- diferencias entre la bóveda y Taxonomía.md.

Después actualiza únicamente `98 - Especificaciones/Roadmap.md`
con una sección "Estado real de la bóveda" y una propuesta de los
próximos 3 módulos pequeños y pedagógicamente coherentes.

No crees todavía esos módulos.
```

## Prompt 1 — Diseñar un módulo

```text
Lee AGENTS.md.

Quiero trabajar el módulo: [NOMBRE].

Antes de crear notas:
1. revisa contenido existente;
2. identifica prerrequisitos;
3. propone el orden pedagógico mínimo;
4. define qué ideas merecen notas independientes;
5. identifica contenido que debe enlazarse en vez de duplicarse.

Actualiza la ruta de aprendizaje y el mapa Mermaid del módulo.

No desarrolles todavía todas las notas.
```

## Prompt 2 — Implementar un módulo

```text
Lee AGENTS.md, Taxonomía.md, Estándar de Contenido.md y la ruta
de aprendizaje del módulo.

Implementa únicamente este alcance:

[CONCEPTOS]

Para cada nota:
- usa la plantilla correcta;
- empieza por problema e intuición;
- crea Wikilinks;
- usa Mermaid solo si aporta;
- usa Python solo si aporta;
- explica cuándo usar y cuándo no;
- incluye trade-offs y errores conceptuales;
- define prerrequisitos y siguiente aprendizaje.

No expandas el alcance salvo para corregir un enlace imprescindible.

Al terminar aplica Checklist de Calidad.md y actualiza Roadmap.md.
```

## Prompt 3 — Auditar módulo

```text
Audita el módulo recién creado.

No agregues nuevas áreas.

Busca y corrige:
- errores técnicos;
- explicaciones engañosas;
- duplicados;
- Wikilinks rotos o inconsistentes;
- conceptos utilizados antes de explicarse;
- prerrequisitos faltantes;
- saltos pedagógicos;
- notas huérfanas;
- Mermaid demasiado complejo;
- código que no demuestra el concepto;
- tecnologías presentadas como conceptos;
- ausencia de trade-offs o de "cuándo NO usarlo".

Documenta deuda futura en Roadmap.md.
```
