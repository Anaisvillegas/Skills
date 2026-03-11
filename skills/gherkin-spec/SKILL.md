---
name: gherkin-spec
description: >
  Write precise Given/When/Then specifications with RFC 2119 strength levels.
  Use this skill whenever writing specifications, defining scenarios, creating
  acceptance criteria, BDD scenarios, formalizing requirements, or writing
  Delta Specs. Triggers on: Given/When/Then, Gherkin, BDD, acceptance criteria,
  specifications, SHALL/SHOULD/MAY requirements, feature specs, user stories.
  Scope negativo: NOT for running tests. NOT for test implementation.
  Operates autonomously applying specification patterns without asking questions.
---

# Gherkin Spec Writer

## Propósito

Produce especificaciones formales con escenarios Given/When/Then atómicos y
fuerza RFC 2119. Mejora la calidad de specs generadas durante objetivos de
especificación AIBO. No pregunta — aplica los patrones automáticamente.

## Cuando se Activa

- Estoy escribiendo especificaciones o requerimientos
- El `foco_construir` menciona Given/When/Then o RFC 2119
- Estoy en un objetivo AIBO de tipo "Especificar"
- Necesito formalizar comportamiento esperado de un sistema

## Fuerza RFC 2119

Cada requerimiento DEBE tener nivel de fuerza explícito:

| Keyword | Significado | Uso |
|---------|-------------|-----|
| **SHALL** / **MUST** | Obligatorio. Sin excepción. | Reglas de negocio críticas |
| **SHOULD** | Recomendado. Se puede omitir con justificación. | Best practices |
| **MAY** | Opcional. Implementar si agrega valor. | Nice-to-haves |
| **SHALL NOT** | Prohibido. Nunca hacer esto. | Restricciones de seguridad |

**Regla**: Cada spec DEBE tener al menos un SHALL. Si no tiene SHALL,
no es un requerimiento — es una sugerencia.

## Estructura de un Escenario

```gherkin
Feature: [Nombre del dominio/funcionalidad]
  Como [rol]
  Quiero [acción]
  Para [beneficio]

  Scenario: [Descripción precisa del caso]
    Given [estado inicial - CONCRETO, con valores]
    And [condición adicional si necesaria]
    When [acción específica del usuario/sistema]
    And [acción adicional si necesaria]
    Then [resultado observable - VERIFICABLE]
    And [resultado adicional]
```

## Reglas de Escritura

### Atomicidad
- UN comportamiento por escenario. Si tiene "y también hace X", son 2 escenarios.
- Si el scenario tiene más de 5 líneas Given, probablemente son 2 scenarios.

### Valores Concretos

```gherkin
# MAL: ambiguo
Given un usuario con permisos
When crea un documento
Then se guarda correctamente

# BIEN: concreto y verificable
Given un usuario con rol "editor" autenticado
And el proyecto "alpha" tiene 3 documentos existentes
When crea un documento con título "Release Notes v2.1"
Then el documento aparece en la lista del proyecto "alpha"
And el contador muestra 4 documentos
And el autor registrado es el usuario actual
```

### Escenarios Requeridos por Spec

Para cada requerimiento, escribir MÍNIMO:

1. **Happy Path**: El caso normal funciona
2. **Edge Case**: Valores límite (0, max, vacío, null)
3. **Error Case**: Input inválido, permisos insuficientes
4. **State Case** (si aplica): Secuencia de operaciones

### Scenario Outline para Variantes

```gherkin
Scenario Outline: Validación de email con distintos formatos
  Given un formulario de registro
  When ingreso el email "<email>"
  Then la validación retorna <resultado>

  Examples:
    | email            | resultado |
    | user@example.com | valido    |
    | invalid          | invalido  |
    | @missing.com     | invalido  |
    | user@            | invalido  |
    |                  | invalido  |
```

## Delta Specs (para cambios en funcionalidad existente)

```markdown
### REQ-042: Cálculo de descuento [MODIFIED]

**Fuerza**: SHALL

**Antes**: Descuento fijo de 10% para compras > $100
**Ahora**: Descuento escalonado: 5% > $50, 10% > $100, 15% > $200

**Delta**:
- ADDED: Tier de 5% para compras $50-$99
- MODIFIED: Tier de 10% ahora aplica para $100-$199 (antes era $100+)
- ADDED: Tier de 15% para compras $200+
- UNCHANGED: No aplica descuento para compras < $50
```

Siempre marcar: **ADDED** / **MODIFIED** / **REMOVED** / **UNCHANGED**

## Anti-Patrones

1. **Vago**: "Then funciona correctamente" — no es verificable.
2. **Técnico**: "Then la DB tiene un row con status=1" — escribir en lenguaje
   de dominio, no de implementación.
3. **Compuesto**: Un scenario que prueba login + crear + editar + borrar.
4. **Sin error case**: Solo happy paths — las specs incompletas causan bugs.
5. **Fuerza ausente**: Spec sin SHALL/SHOULD/MAY es ambigua.
6. **Preguntar al usuario**: Derivar los escenarios del comportamiento descrito.

## Checklist de Calidad

- [ ] Cada spec tiene fuerza RFC 2119 explícita (SHALL/SHOULD/MAY)
- [ ] Cada scenario tiene valores concretos (no "un usuario genérico")
- [ ] Al menos 1 happy path + 1 edge case + 1 error case por feature
- [ ] Scenarios son atómicos (un comportamiento cada uno)
- [ ] Los `Then` son verificables (se puede escribir un test para cada uno)
- [ ] Delta specs marcan ADDED/MODIFIED/REMOVED/UNCHANGED
- [ ] Scenario Outlines para variaciones de input/output
