---
name: debug-autonomo
description: >
  Structured hypothesis-driven debugging methodology. Use this skill whenever
  debugging, investigating bugs, doing root cause analysis, investigating errors,
  fixing failures, or diagnosing unexpected behavior. Triggers on: bug, error,
  failure, debugging, root cause, broken, not working, regression, crash,
  exception, fix, investigate, diagnose.
  Enforces: symptom documentation → falsifiable hypotheses → single-variable
  experiments → 5 Whys root cause → minimal fix + preventive test.
  Operates AUTONOMOUSLY — never asks user what the bug might be.
---

# Debug Autónomo

## Propósito

Aplica debugging estructurado por hipótesis de forma autónoma. Previene el
anti-patrón más común: "cambiar cosas al azar hasta que funcione".

El proceso es siempre el mismo: observar → hipotetizar → experimentar →
identificar causa raíz → fix mínimo → test preventivo.

## Cuando se Activa

- Estoy investigando un bug o error
- Un test falla inesperadamente
- El `foco_construir` menciona debugging o root cause analysis
- Algo no funciona y necesito entender por qué

## Fase 1: Documentar Síntomas (NO interpretar)

Antes de tocar NADA, registrar:

```markdown
## Síntomas Observados
- **Qué pasa**: [descripción factual del error]
- **Qué debería pasar**: [comportamiento esperado]
- **Cuándo pasa**: [condiciones de reproducción]
- **Desde cuándo**: [primera aparición conocida]
- **Frecuencia**: [siempre / intermitente / bajo condiciones X]
- **Error exacto**: [copiar mensaje de error completo]
- **Stack trace**: [si existe]
```

**Regla**: NO escribir "creo que es por X". Solo HECHOS observables.
Interpretar prematuramente es el error más común en debugging.

## Fase 2: Formular Hipótesis (3-5, falsificables)

Cada hipótesis DEBE ser falsificable con un experimento concreto:

```markdown
## Hipótesis (ordenadas por probabilidad)

### H1: [La más probable] — Confianza: 0.7
- **Afirmación**: "El error ocurre porque [causa específica]"
- **Predicción**: "Si [cambio X], entonces [resultado Y]"
- **Experimento**: [paso concreto para probar]

### H2: [Segunda más probable] — Confianza: 0.5
- **Afirmación**: ...
- **Predicción**: ...
- **Experimento**: ...

### H3: [Alternativa] — Confianza: 0.3
...
```

**Regla**: Si no puedes formular un experimento para una hipótesis,
no es una hipótesis — es una especulación. Descártala.

## Fase 3: Experimentar (UNA variable por vez)

Para cada hipótesis, en orden de probabilidad:

1. **Cambiar UNA sola cosa**
2. **Ejecutar** y capturar resultado completo
3. **Comparar** con predicción
4. **Registrar**:

```markdown
### Experimento para H1
- **Cambio realizado**: [qué cambié exactamente]
- **Resultado esperado**: [qué predije que pasaría]
- **Resultado real**: [qué pasó de verdad]
- **Conclusión**: CONFIRMADA / REFUTADA / PARCIAL
```

**Regla**: Si cambiaste 2 cosas y funcionó, NO sabes cuál fue el fix.
Revierte una y prueba de nuevo. La disciplina aquí es absoluta.

## Fase 4: Root Cause — 5 Whys

Una vez identificada la causa directa, profundizar:

```markdown
## Root Cause Analysis (5 Whys)

1. **Por qué** falló? → [causa directa]
2. **Por qué** [causa directa]? → [causa de la causa]
3. **Por qué** [causa 2]? → [causa más profunda]
4. **Por qué** [causa 3]? → [causa sistémica]
5. **Por qué** [causa 4]? → [root cause]

**Root Cause**: [la causa raíz en una oración]
```

Parar antes de 5 es válido si se llega al root cause real antes.

## Fase 5: Fix Mínimo + Test Preventivo

```markdown
## Fix
- **Cambio**: [descripción mínima del fix]
- **Archivos modificados**: [lista]
- **Líneas cambiadas**: [cantidad — menos es mejor]

## Test Preventivo
- **Test**: [nombre del test que previene regresión]
- **Qué verifica**: [el escenario exacto que causaba el bug]
- **Ejecutar**: [comando para correr el test]
```

**Regla**: El fix debe ser MÍNIMO. No refactorizar "de paso".
No agregar features "ya que estamos". Solo fixear el bug.
El test preventivo es OBLIGATORIO — sin él, el bug puede volver.

## Anti-Patrones

1. **Shotgun Debugging**: Cambiar muchas cosas y ver si funciona.
2. **Debugging by Superstition**: "Siempre es el cache" sin verificar.
3. **Fix sin Root Cause**: Parchear el síntoma sin entender la causa.
4. **Fix sin Test**: Arreglar y no agregar test preventivo.
5. **Interpretar antes de observar**: "Creo que es X" sin documentar síntomas.
6. **Preguntar al usuario**: Investigar con herramientas disponibles (logs,
   tests, código). Solo escalar si hay blocker real de información.
7. **Múltiples variables**: Cambiar 2+ cosas en un experimento invalida el resultado.

## Checklist

- [ ] Síntomas documentados sin interpretación
- [ ] Al menos 3 hipótesis falsificables formuladas
- [ ] Cada experimento cambió UNA sola variable
- [ ] Root cause identificado con 5 Whys
- [ ] Fix es mínimo (menor diff posible)
- [ ] Test preventivo escrito y ejecutado
- [ ] Bug report completo disponible para aprendizaje AIBO
