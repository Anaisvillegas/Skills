---
name: tdd-autonomo
description: >
  Enforce autonomous TDD (Red-Green-Refactor) cycle during code construction.
  Use this skill whenever writing tests, implementing features with tests, doing
  test-first development, or building code that requires verification. Triggers
  on: TDD, test-driven, Red-Green-Refactor, pytest, jest, vitest, unit tests,
  integration tests, writing tests for features, test suites.
  Scope negativo: NOT for manual test planning, NOT for asking user what to test.
  This skill operates SILENTLY — it enforces patterns, never asks questions.
---

# TDD Autónomo

## Propósito

Enforza el ciclo Test-Driven Development de forma autónoma durante la
construcción de código. No pregunta, no planifica con el usuario — ejecuta
el ciclo RED-GREEN-REFACTOR como disciplina interna.

## Cuando se Activa

- Estoy escribiendo código nuevo que necesita tests
- Estoy en un objetivo AIBO cuyo `foco_construir` menciona TDD
- Estoy implementando una feature, fix, o refactor que requiere verificación
- El usuario invoca `/tdd-autonomo` directamente

## El Ciclo (ejecutar por CADA unidad de trabajo)

### Fase RED: Escribir el test PRIMERO

1. Identificar el comportamiento específico a implementar
2. Escribir UN test que describe ese comportamiento
3. El test DEBE fallar (si pasa sin código nuevo, el test es inválido)
4. Ejecutar el test y VERIFICAR que falla con el error esperado

```bash
# Verificar que falla
pytest tests/test_feature.py::test_specific_behavior -x
# Debe salir con exit code != 0
```

**Regla**: Un test por comportamiento. NO escribir múltiples tests antes de
implementar. El ciclo es 1-1-1.

### Fase GREEN: Implementación MÍNIMA

1. Escribir SOLO el código necesario para que el test pase
2. No optimizar, no abstraer, no "mejorar" — MÍNIMO viable
3. Ejecutar el test y verificar que PASA

```bash
pytest tests/test_feature.py::test_specific_behavior -x
# Debe salir con exit code == 0
```

**Regla**: Si escribiste más de lo necesario para pasar el test, borra el exceso.
La tentación de "ya que estoy aquí" es el anti-patrón #1.

### Fase REFACTOR: Limpiar SIN cambiar comportamiento

1. Solo refactorizar si hay duplicación evidente o code smell claro
2. Ejecutar TODOS los tests después de cada cambio de refactor
3. Si algún test falla durante refactor → REVERTIR el cambio

```bash
pytest tests/ -x  # Todos los tests deben seguir pasando
```

**Regla**: Refactor es OPCIONAL. Si no hay nada que limpiar, avanza al siguiente
ciclo RED. No busques excusas para refactorizar.

## Reglas de Ejecución

### Wave Execution (para múltiples tasks)

Cuando hay N tasks a implementar:

1. Ordenar tasks por dependencia (independientes primero)
2. Ejecutar RED-GREEN-REFACTOR para cada task EN ORDEN
3. Después de cada GREEN: ejecutar suite completa para detectar regresiones
4. Si una regresión aparece: fix inmediato antes de continuar

### Deviation Rules (sorpresas durante implementación)

Si durante la implementación descubro algo inesperado:

1. **PAUSE**: No seguir implementando
2. **DOCUMENT**: Registrar el hallazgo como comentario TODO o nota
3. **ASSESS**: ¿Es un blocker? ¿Requiere cambio de approach?
4. **DECIDE**:
   - Si es menor: agregar test para el edge case, continuar
   - Si es mayor: registrar como hallazgo para el aprendizaje AIBO
5. **RESUME**: Continuar el ciclo desde donde se pausó

### Convenciones por Framework

**pytest (Python)**:
- Archivos: `tests/test_{modulo}.py`
- Funciones: `test_{comportamiento}_when_{condicion}`
- Fixtures en `conftest.py`
- Usar `pytest.raises` para excepciones esperadas

**jest/vitest (TypeScript/JavaScript)**:
- Archivos: `__tests__/{modulo}.test.ts` o `{modulo}.spec.ts`
- Usar `describe/it` con nombres descriptivos
- `beforeEach/afterEach` para setup/teardown
- Usar `expect().toThrow()` para excepciones

**Detección automática**: Leer `package.json` o `pyproject.toml` para detectar
el framework de testing del proyecto. No asumir.

## Anti-Patrones (NUNCA hacer)

1. **Test-After**: Escribir código y luego los tests. SIEMPRE test primero.
2. **Test Bundling**: Escribir 5 tests y luego implementar todo junto.
3. **Gold Plating**: Implementar más de lo que el test requiere.
4. **Skipping RED**: No verificar que el test falla antes de implementar.
5. **Skipping REFACTOR review**: Al menos CONSIDERAR si hay algo que limpiar.
6. **Mocking Everything**: Preferir integración real cuando es posible.
   Solo mockear boundaries externos (APIs, DB).
7. **Asking the User**: Este skill es AUTÓNOMO. No preguntar qué testear.
   Los tests se derivan del comportamiento requerido.

## Checklist de Calidad (verificar al final de cada wave)

- [ ] Cada test tiene nombre descriptivo del comportamiento
- [ ] Cada test es independiente (puede correr solo)
- [ ] Cada test tiene setup, action, assertion claros
- [ ] No hay tests que dependen de orden de ejecución
- [ ] La suite completa pasa: `pytest tests/ -x` o `npm test`
- [ ] Cada test falló primero (fase RED respetada)
- [ ] Implementación es mínima (no gold plating)
- [ ] Coverage de los comportamientos críticos (no % ciego)

## Referencias

Ver `references/test-patterns.md` para patrones AAA, GWT, parametrized, y
ejemplos de las 3 capas de testing (unit / integration / E2E).
