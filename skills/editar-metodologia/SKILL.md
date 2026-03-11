---
name: editar-metodologia
description: >
  Modify existing AIBO methodologies: add/remove objectives, manage relations,
  update objective knowledge. Triggers: "editar metodologia", "modificar
  metodologia", "agregar objetivo", "quitar objetivo", "vincular objetivo",
  "desvincular objetivo", "actualizar conocimiento", "cambiar metodologia",
  "agregar capacidad a metodologia". Also when the user wants to restructure
  an existing methodology or update the knowledge content of an objective.
  Scope negativo: NOT for creating new methodologies from scratch (use
  /crear-metodologia). NOT for creating new objectives (use /crear-objetivo).
  NOT for running methodologies in projects (use AIBO project tools).
  NOT for deleting entire methodologies.
version: 3.0.0
user-invocable: true
---

# Editar Metodologia AIBO

## Proposito

Modificar metodologias AIBO existentes: vincular/desvincular objetivos,
agregar/quitar relaciones PRECEDE/REQUIERE, y actualizar conocimiento de
objetivos individuales. Usa MCP tools de `mcp-metodologias` para toda
persistencia.

## Inputs

- **Requerido**: Que quiere modificar y en cual metodologia
- **Opcional**: $ARGUMENTS -- sombrero_id o nombre de la metodologia

## Proceso

### 1. Identificar la metodologia

El usuario necesita proporcionar su `neo4j_instance` para editar. Si no la
tiene, preguntarla con AskUserQuestion.

Si el usuario no dio el sombrero_id, llama `listar_metodologias` con su
`neo4j_instance` para mostrar opciones. Luego `ver_metodologia` con
`profundidad: "completo"` y el mismo `neo4j_instance` para ver estado actual.

NOTA: Las tools `listar_metodologias` y `ver_metodologia` requieren
`neo4j_instance` — son tools de la instancia del usuario, NO del maestro.

### 2. Entender el cambio

Usa AskUserQuestion para clarificar que operacion necesita:

| Operacion | Tool MCP |
|---|---|
| Agregar objetivo existente | `editar_metodologia` (objetivos_agregar) |
| Quitar objetivo | `editar_metodologia` (objetivos_eliminar) |
| Agregar relacion PRECEDE/REQUIERE | `editar_metodologia` (relaciones_agregar) |
| Quitar relacion | `editar_metodologia` (relaciones_eliminar) |
| Actualizar conocimiento de objetivo | `editar_objetivo` (conocimiento_actualizar) |
| Crear objetivo nuevo y vincularlo | Usar `/crear-objetivo` primero, luego `editar_metodologia` |

### 3. Explorar si necesario

Si el cambio involucra agregar objetivos, usa las tools del **catalogo maestro**
(NO requieren neo4j_instance) para encontrar objetivos reutilizables:

- `maestro_listar_objetivos` con `filtro_tipo: "todos"` — ver todos los
  objetivos del catalogo AIBO
- `maestro_ver_objetivo` con `profundidad: "completo"` — ver el conocimiento
  completo de cada objetivo candidato

Si el usuario ha creado objetivos propios, usar tambien `listar_objetivos` con
su `neo4j_instance` para ver los de su instancia.

### 4. Ejecutar el cambio

Todas las tools de escritura requieren `neo4j_instance` del usuario.

**Vincular objetivo existente**: `editar_metodologia` con
`objetivos_agregar: [{objetivo_id, objetivo_num, tipo}]` donde `tipo` es
"Flujo" o "Capacidad" (se guarda en CONTIENE.tipo_objetivo). Usa MERGE
(no duplica). Requiere `neo4j_instance`.

**Desvincular objetivo**: `editar_metodologia` con
`objetivos_eliminar: [objetivo_id]`. Solo quita CONTIENE + relaciones scoped.
El objetivo y su conocimiento se preservan intactos. Requiere `neo4j_instance`.

**Agregar/quitar relaciones**: `editar_metodologia` con
`relaciones_agregar` o `relaciones_eliminar` usando `{from_id, to_id}`.
Requiere `neo4j_instance`.

**Actualizar conocimiento**: `editar_objetivo` con `conocimiento_actualizar`.
Crea NUEVA version del Conocimiento (nunca modifica el nodo anterior).
Requiere `neo4j_instance`.

**Crear objetivo nuevo y vincularlo**:
1. Dirigir al usuario a usar `/crear-objetivo` para disenar y persistir
2. Una vez creado, llamar `editar_metodologia` con `objetivos_agregar`
   incluyendo `tipo` (Flujo/Capacidad)

### 5. Verificar

Llama `ver_metodologia` con el `neo4j_instance` del usuario post-cambio.
Confirma:
- Objetivos correctos vinculados con tipo_objetivo correcto
- Relaciones PRECEDE/REQUIERE intactas
- Cada objetivo tiene 4-5 Conocimiento vigente (4 obligatorios + InstruccionesAccion opcional)

Si se desvinculo un objetivo, llamar `ver_objetivo` para verificar que sigue
existiendo con su conocimiento intacto.

## Output Esperado

- Metodologia actualizada en Neo4j
- Resumen de cambios realizados
- Verificacion de integridad post-cambio

## Fuera de Scope

- Crear metodologias nuevas desde cero (usar /crear-metodologia)
- Disenar objetivos nuevos (usar /crear-objetivo)
- Ejecutar metodologias en proyectos (usar herramientas AIBO)
- Eliminar metodologias completas (hacer manualmente en Neo4j Browser)
