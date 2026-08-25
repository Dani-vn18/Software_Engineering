---
tipo: concepto
dominio: backend
nivel: basico
estado: revisado
prerrequisitos:
  - "[[HTTP]]"
  - "[[Request]]"
  - "[[Response]]"
relacionados:
  - "[[Status Codes]]"
  - "[[Headers]]"
  - "[[Body]]"
  - "[[Idempotencia]]"
  - "[[Endpoint]]"
  - "[[API REST]]"
---

# HTTP Methods

## 🎯 Resumen rápido

> **HTTP Methods → tokens con semántica estandarizada que expresan el propósito principal de una request.**

## ❓ ¿Qué problema resuelve?

Una [[Request]] necesita expresar para qué se dirige a un recurso. Si cada API inventara verbos sin semántica común, clientes, caches y proxies no podrían razonar de forma consistente sobre seguridad, reintentos o resultados esperados.

## 💡 Idea antes del nombre técnico

Además de identificar un destino, el cliente selecciona una operación con significado conocido. El destino decide si la admite, pero no puede cambiar arbitrariamente la semántica estándar del verbo.

## 🏷️ Nombre técnico

Ese token es el **HTTP request method**, habitualmente “HTTP method”. Los nombres estándar se escriben en mayúsculas y son case-sensitive.

## 🧠 Explicación sencilla

| Método | Semántica básica | Safe | Idempotente |
|---|---|---:|---:|
| GET | Transferir una representación actual del recurso objetivo | Sí | Sí |
| HEAD | Igual que GET, pero sin transferir contenido de respuesta | Sí | Sí |
| POST | Pedir al recurso que procese el contenido según su propia semántica | No | No por defecto |
| PUT | Reemplazar las representaciones actuales del recurso objetivo con el contenido enviado | No | Sí |
| PATCH | Aplicar los cambios descritos por un patch document | No | No por definición |
| DELETE | Solicitar que se elimine la asociación entre el recurso objetivo y su funcionalidad actual | No | Sí |
| OPTIONS | Consultar opciones de comunicación del recurso o servidor | Sí | Sí |

**Safe** significa que el cliente no solicita un cambio de estado; pueden existir efectos secundarios operativos como logging. **Idempotente** significa que repetir requests idénticas tiene el mismo efecto pretendido que hacer una sola, aunque las responses puedan diferir.

POST no significa “crear”. La creación es uno de sus usos posibles. También puede iniciar procesamiento, ejecutar una acción o agregar datos según la semántica del recurso.

PATCH no es idempotente por definición, aunque un formato y contrato concretos pueden permitir emitir una request PATCH de manera idempotente. Esa garantía debe diseñarse y documentarse; no se deduce del nombre del método.

## 🔬 ¿Qué ocurre realmente?

```http
GET /orders/781 HTTP/1.1
Host: api.example.com
```

El método aporta la semántica general de lectura. `/orders/781` identifica el objetivo. Los [[Headers]] pueden añadir condiciones o preferencias sin contradecir el significado de GET.

El servidor puede responder `405 Method Not Allowed` si conoce el método pero no lo permite para ese recurso, o `501 Not Implemented` si no lo reconoce o implementa.

## 🏗️ Dónde encaja

```text
Request = método + objetivo + headers + contenido opcional
                   ↓
        El servidor aplica la semántica
                   ↓
        Response con status code
```

[[API REST]] usa la interfaz uniforme de HTTP, pero emplear estos métodos no convierte por sí solo una API en REST.

## ✅ Cuándo usarlos

- Para comunicar intención con semántica HTTP estándar.
- Para permitir que clientes e intermediarios razonen sobre safety, caché y reintentos.
- Para diseñar APIs web coherentes con el protocolo.
- Para distinguir consulta, reemplazo, procesamiento específico y eliminación.

## 🚫 Cuándo NO usarlos de forma mecánica

- No usar GET para solicitar cambios de estado.
- No reducir POST a “crear” ni convertir todos los métodos en un CRUD rígido.
- No usar PUT como sinónimo universal de “actualizar cualquier campo”; su semántica es reemplazar el estado del recurso objetivo.
- No asumir que el método concede autorización para ejecutar la operación.
- No reintentar automáticamente cualquier método sin considerar [[Idempotencia]] y efectos externos.

## ⚖️ Trade-offs y alternativas

| Decisión | Beneficio | Coste o límite |
|---|---|---|
| Método estándar preciso | Interoperabilidad y comportamiento predecible | Exige modelar bien recurso y operación |
| POST para acción específica | Flexible cuando no existe otra semántica estándar | Menos información para caches y reintentos automáticos |
| PUT idempotente | Reintentos más razonables y estado objetivo explícito | Puede requerir enviar una representación completa |
| PATCH | Puede expresar cambios parciales sin reenviar una representación completa | El formato, las precondiciones y una posible idempotencia deben acordarse |

## ❌ Errores conceptuales frecuentes

> **“POST significa crear.”** Significa procesamiento específico del recurso; una creación puede ser el resultado.

> **“PUT y PATCH son intercambiables.”** PUT expresa reemplazo; PATCH aplica un conjunto de cambios parciales.

> **“Idempotente significa misma response.”** Se refiere al efecto pretendido en el servidor, no a bytes idénticos de respuesta.

> **“DELETE debe fallar la segunda vez.”** Puede responder diferente, pero repetir la intención no debería producir un efecto adicional distinto.

> **“DELETE garantiza que los datos físicos desaparecieron.”** HTTP solicita retirar la asociación del recurso objetivo con su funcionalidad actual; archivado, retención y borrado físico pertenecen a la implementación y a sus políticas.

> **“El método protege el recurso.”** Autenticación —comprobar una identidad— y autorización —decidir qué puede hacer— son controles separados de la semántica del método.

## 🔗 Prerrequisitos y relacionados

**Prerrequisitos:** [[HTTP]], [[Request]] y [[Response]].

**Relacionados:** [[Status Codes]], [[Headers]], [[Body]], [[Idempotencia]], [[Endpoint]] y [[API REST]].

## 🧭 Qué aprender después

1. [[Status Codes]]
2. [[Headers]]
3. [[Body]]
