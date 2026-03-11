---
name: crear-objetivo
description: >
  Design and persist individual AIBO objectives as reusable atoms.
  Triggers: "crear objetivo", "disenar objetivo", "nuevo objetivo",
  "objetivo para [dominio]", "necesito un objetivo que...", "disenar
  conocimiento", "armar un objetivo AIBO". Also trigger when the user
  wants to create a standalone objective with its 4 Conocimiento nodes,
  independent of any methodology.
  Scope negativo: NOT for composing methodologies (use /crear-metodologia).
  NOT for editing existing objectives (use /editar-metodologia with
  editar_objetivo). NOT for running methodologies in projects.
  Note: ALL objectives produce physical artifacts. InstruccionesAccion
  (5th Conocimiento) defines WHERE artifacts go using aibo/output/ convention.
version: 2.0.0
user-invocable: true
---

# Crear Objetivo AIBO

## Proposito

Disenar y persistir UN objetivo AIBO como entidad atomica reutilizable.
Un objetivo es un atomo de trabajo con 4 nodos de Conocimiento obligatorios
(+ 1 opcional: InstruccionesAccion) que puede vincularse a cualquier
metodologia. Usa MCP tool `crear_objetivo` de `mcp-metodologias` para
persistencia.

## Inputs

- **Requerido**: Descripcion de que debe hacer el objetivo
- **Opcional**: $ARGUMENTS -- nombre o dominio del objetivo

## Conocimiento de Diseno

Cada objetivo necesita exactamente 4 nodos obligatorios de Conocimiento
(+ 1 opcional: InstruccionesAccion para paradigma constructores). Lee las
referencias segun necesites:

- Estructura y anatomia: @references/anatomia-objetivo.md
- DimensionesEstimulos (RT-ICA): @references/estandares-estimulos.md
- DimensionesPlan: @references/estandares-plan.md
- TestDisponible y Criterio: @references/estandares-test-criterio.md
- Ejemplo gold (Obj0 Comprender): @references/examples/obj0-comprender.md
- Auditoria post-creacion: @references/auditoria-objetivo.md

## Proceso

### 1. Entender el objetivo

Usa AskUserQuestion para clarificar:
- Que debe lograr este objetivo?
- Es de comprension, especificacion, construccion, verificacion, u otro?
- Que metodo de validacion es apropiado? (cientifica vs seductiva)

### 2. Explorar objetivos existentes y leer referencias

**Primero**, usa las tools del maestro para explorar objetivos existentes como
inspiracion y evitar duplicados (NO requieren neo4j_instance):
- `maestro_listar_objetivos` — ver todos los objetivos del catalogo AIBO
- `maestro_ver_objetivo` con `profundidad: "completo"` — ver el conocimiento
  completo de un objetivo existente similar al que vas a crear

Si el usuario tiene su propia instancia Neo4j, usa `listar_objetivos` y
`ver_objetivo` (requieren `neo4j_instance`) para ver sus objetivos propios.

**Luego**, lee las referencias de diseno:
- @references/anatomia-objetivo.md para la estructura general
- Lee las referencias especificas de cada Conocimiento que necesites disenar
- Siempre lee @references/examples/obj0-comprender.md como gold standard

### 3. Disenar los 4+1 Conocimiento

ultrathink sobre el diseno de cada nodo:

**DimensionesEstimulos** (el mas importante):
- modelo_mental con filosofia RT-ICA adaptada al dominio
- estimulos_base con dimensiones independientes
- instrucciones_procesamiento con 5 fases
- formato_respuesta_esperado con estructura del output

**DimensionesPlan**:
- dimensiones checklist de temas a cubrir
- modo: "intercalado" o "acumular_primero"

**TestDisponible**:
- test binario exigente
- condiciones claras con ejemplos PASA/NO_PASA
- sesgo siempre PROFUNDIZABLE

**Criterio**:
- Dispatcher DISPONIBLE/PROFUNDIZABLE/BLOQUEANTE
- BLOQUEANTE siempre con 3 acciones

**InstruccionesAccion** (OPCIONAL — solo paradigma constructores):
TODOS los objetivos AIBO son constructores. Cada objetivo produce un artefacto
fisico (documento, spec, codigo, workflow, test). InstruccionesAccion define
QUE construir, DONDE colocarlo, y QUE aprender.

Campos (almacenados como propiedades separadas en Neo4j):
- `foco_construir`: que pieza construir, como investigar, que formato usar
- `foco_colocar`: DONDE va el artefacto fisico. DEBE usar la convencion:
  ```
  aibo/output/{nombre-proyecto}/
    documento/    -> Capitulos e informes (Obj0 comprension)
    specs/        -> Especificaciones verificadas (Obj1 especificacion)
    codigo/       -> Codigo construido (Obj2 construccion)
    tests/        -> Tests y resultados (Obj1/Obj3 verificacion)
    workflows/    -> Copias de workflows n8n relevantes
    README.md     -> Indice auto-generado del proyecto
  ```
  Incluir: destino (path), instruccion mkdir -p, patron de nombres (NN-titulo.md),
  y referencia a coordenadas.ubicacion en aibo_completar_validacion
- `foco_aprender`: que registrar como aprendizaje enriquecido (coordenadas,
  pieza_construida, resultado_colocacion) — campos OBLIGATORIOS en
  aibo_completar_validacion cuando hay foco_colocar
- `resultado_esperado_global`: vision de la pieza completada en el puzzle
- `modo_interaccion`: "seductiva" o "cientifica" (como se valida el objetivo)

### 4. Presentar diseno

Presenta al usuario un resumen de los 4+1 nodos con AskUserQuestion antes
de persistir. Incluye el modelo_mental, las dimensiones, y el test.
Si el objetivo sigue el paradigma de constructores, incluye InstruccionesAccion.

### 5. Persistir

Llama `crear_objetivo` con:
- `nombre`: nombre descriptivo
- `tipo`: DEJAR VACIO (tipo-agnostico). El tipo se asigna al vincular
  a una metodologia via `crear_metodologia` o `editar_metodologia`
- `objetivo_num`: siguiente numero disponible (consultar `maestro_listar_objetivos`
  para el catalogo global, o `listar_objetivos` con neo4j_instance para la instancia propia)
- `conocimiento`: JSON con los 4 tipos obligatorios + instrucciones_accion (opcional)
- `neo4j_instance`: REQUERIDO — ID de la instancia Neo4j destino. Preguntar
  al usuario si no se conoce. NO usar default. Ejemplo: '648a16aa' (grapho-paco)

### 6. Verificar

Llama `ver_objetivo` con el `objetivo_id` retornado y el mismo
`neo4j_instance` usado en Step 5. Verifica que los 5 nodos de
Conocimiento estan vigentes y completos.

### 7. Auditar

Ejecuta esta query contra Neo4j (via `read_neo4j_cypher` o MCP neo4j) para
verificar los 7 checks de calidad en una sola llamada:

```cypher
MATCH (obj:Recuerdo:Objetivo {id: $objetivo_id})
OPTIONAL MATCH (obj)-[r:ALMACENA {estado: 'vigente'}]->(k:Conocimiento)
WITH obj, k, labels(k) AS k_labels
RETURN k.id AS id,
  [l IN k_labels WHERE l <> 'Conocimiento'] AS tipo,
  CASE
    WHEN 'DimensionesEstimulos' IN k_labels THEN
      'A1:foco_div=' + toString(k.estimulos_base CONTAINS 'foco_division') +
      ' A2:fases=' + toString(k.instrucciones_procesamiento CONTAINS '"fases"') +
      ' A3:RT-ICA=' + toString(k.modelo_mental CONTAINS 'RT-ICA') +
      ' A4:no_tipo=' + toString(k.tipo IS NULL) +
      ' no_fecha=' + toString(k.fecha_creacion IS NULL) +
      ' no_cuad=' + toString(k.concepto_cuadrantes IS NULL)
    WHEN 'InstruccionesAccion' IN k_labels THEN
      'D1:fc=' + toString(k.foco_construir IS NOT NULL) +
      ' fp=' + toString(k.foco_colocar IS NOT NULL) +
      ' fa=' + toString(k.foco_aprender IS NOT NULL) +
      ' reg=' + toString(k.resultado_esperado_global IS NOT NULL) +
      ' mi=' + toString(k.modo_interaccion IS NOT NULL)
    WHEN 'Criterio' IN k_labels THEN
      'C1:nombre=' + toString(k.contenido CONTAINS '"nombre"') +
      ' modo=' + toString(k.contenido CONTAINS '"modo"') +
      ' bloq3=' + toString(k.contenido CONTAINS '"es_creativa":true')
    WHEN 'TestDisponible' IN k_labels THEN
      'B1:test=' + toString(k.contenido CONTAINS '"test"') +
      ' cond=' + toString(k.contenido CONTAINS '"condiciones"') +
      ' sesgo=' + toString(k.contenido CONTAINS 'PROFUNDIZABLE')
    WHEN 'DimensionesPlan' IN k_labels THEN 'OK'
  END AS audit
ORDER BY tipo
```

**Resultado esperado**: 5 filas, TODOS los valores `true`. Si alguno es `false`
o falta una fila, corrige y vuelve a auditar.

**Labels**: El nodo NO debe tener label `:Flujo` ni `:Capacidad` (tipo va en
CONTIENE.tipo_objetivo al vincular a una metodologia).

Para entender en detalle que verifica cada check y por que, consultar
@references/auditoria-objetivo.md.

## Output Esperado

- Recuerdo:Objetivo en Neo4j con 4-5 Conocimiento vigentes
- `objetivo_id` para vincular a metodologias
- Resumen del diseno: modelo mental, dimensiones, test, criterio

## Fuera de Scope

- Componer metodologias (usar /crear-metodologia)
- Editar objetivos existentes (usar `editar_objetivo` via /editar-metodologia)
- Vincular a una metodologia (usar /crear-metodologia o /editar-metodologia)
- Ejecutar en proyectos (usar herramientas AIBO)
