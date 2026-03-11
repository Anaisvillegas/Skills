---
name: crear-metodologia
description: >
  Compose existing AIBO objectives into a methodology. Triggers: "crear
  metodologia", "necesito una metodologia para...", "componer objetivos",
  "armar flujo metodologico", "metodologia para [dominio]", "nueva
  metodologia". Also trigger when discussing how to structure a new AIBO
  methodology or combine existing objectives for a new use case.
  Scope negativo: NOT for creating individual objectives (use
  /crear-objetivo). NOT for editing existing methodologies (use
  /editar-metodologia). NOT for running methodologies (use AIBO project
  tools).
version: 4.0.0
user-invocable: true
---

# Crear Metodologia AIBO

## Proposito

Componer objetivos AIBO existentes en una metodologia (Sombrero:Metodologia).
NO crea objetivos nuevos -- si falta un objetivo, dirigir al usuario a
`/crear-objetivo` primero. Usa MCP tools de `mcp-metodologias` para toda
persistencia.

## Inputs

- **Requerido**: Descripcion del dominio o tipo de trabajo
- **Opcional**: $ARGUMENTS -- dominio o nombre de la metodologia deseada

## Proceso

### 1. Entender el pedido

Usa AskUserQuestion para clarificar:
- Que dominio o tipo de trabajo necesita cubrir?
- Que resultados espera (conocimiento, specs, codigo, verificacion)?
- Quiere reutilizar capacidades existentes?

### 2. Explorar inspiracion en el maestro

Usa tools del **catalogo maestro** (NO requieren neo4j_instance) para
explorar metodologias y objetivos existentes como referencia:

- `maestro_listar_metodologias` — ver todas las metodologias del catalogo AIBO
- `maestro_ver_metodologia` con `profundidad: "completo"` — ver estructura
  completa de una metodologia similar para reutilizar ideas

Si el usuario quiere ver sus propias metodologias, usar `listar_metodologias`
con su `neo4j_instance`.

### 3. Explorar objetivos disponibles en el maestro

Usa tools del maestro para encontrar objetivos reutilizables:

- `maestro_listar_objetivos` con `filtro_tipo: "todos"` — ver todos los
  objetivos del catalogo
- `maestro_ver_objetivo` con `profundidad: "completo"` — ver el conocimiento
  completo de cada objetivo relevante

Si el usuario ha creado objetivos propios, usar `listar_objetivos` con su
`neo4j_instance` para ver tambien los de su instancia.

### 4. Mapear cobertura

Para cada necesidad del usuario, clasifica:

| Clasificacion | Accion |
|---|---|
| **REUTILIZABLE** | Objetivo existente que cubre la necesidad |
| **FALTANTE** | No hay objetivo, necesita crearse con /crear-objetivo |

Presenta el mapeo al usuario con AskUserQuestion. Para cada FALTANTE,
sugiere: "Este objetivo no existe aun. Usa `/crear-objetivo` para
disenarlo y crearlo, luego vuelve aqui para componer la metodologia."

Si hay FALTANTES y el usuario quiere crearlos ahora, pausar esta skill
e indicar que use `/crear-objetivo`.

### 5. Definir roles y conexiones

Para cada objetivo a incluir, definir:
- **Tipo en la metodologia**: Flujo (secuencial) o Capacidad (paralela)
- **objetivo_num**: Flujos 0-5, Capacidades 6+

Definir relaciones:
- **PRECEDE**: Conecta flujos en orden secuencial (from → to)
- **REQUIERE**: Conecta capacidades a sus prerequisitos de flujo

### 6. Presentar diseno completo

Con AskUserQuestion, mostrar al usuario:
- Flujo secuencial con PRECEDE chain
- Capacidades con REQUIERE links
- Objetivos reutilizados vs nuevos creados

### 7. Persistir

Llama `crear_metodologia` con:
- `nombre`, `descripcion`
- `objetivos`: array de `{id, objetivo_num, tipo}` donde tipo es
  "Flujo" o "Capacidad" (se guarda en CONTIENE.tipo_objetivo)
- `relaciones`: `{precede: [{from_id, to_id}], requiere: [{from_id, to_id}]}`
- `neo4j_instance`: REQUERIDO — ID de la instancia Neo4j del usuario.
  Preguntar si no se conoce. NO usar el del maestro.

### 8. Verificar

Llama `ver_metodologia` con el `sombrero_id` retornado y el mismo
`neo4j_instance` del Step 7. Verifica:
- Cada objetivo vinculado con tipo_objetivo correcto
- PRECEDE conecta flujos en orden
- REQUIERE conecta capacidades a prerequisitos
- Cada objetivo tiene 4-5 nodos de Conocimiento vigente (4 obligatorios + InstruccionesAccion opcional)

## Output Esperado

- Sombrero:Metodologia en Neo4j con objetivos y relaciones
- Resumen: flujo secuencial, capacidades paralelas, objetivos reutilizados
- `sombrero_id` para conectar a proyectos via `aibo_conectar_metodologia`

## Fuera de Scope

- Disenar objetivos nuevos (usar /crear-objetivo)
- Modificar metodologias existentes (usar /editar-metodologia)
- Ejecutar la metodologia (usar `aibo_conectar_metodologia`)
