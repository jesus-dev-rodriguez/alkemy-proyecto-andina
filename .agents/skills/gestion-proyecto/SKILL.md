---
name: gestion-proyecto
description: >-
  Gestiona el plan de trabajo en docs/plan.md y la configuración y
  sincronización del GitHub Project del equipo mediante gh project y guía de
  tablero. Usar bajo demanda al planificar sprints, actualizar el backlog o
  configurar el tablero del repositorio.
---

# Gestión de proyecto y plan de trabajo

## 1. Precondiciones y reglas generales

1. **Integridad de datos:** no inventar integrantes, roles, fechas de sprint, estimaciones, riesgos ni enlaces a issues o PRs. Si falta información, solicitarla al usuario o marcarla explícitamente como pendiente de definir por el equipo.
2. **Aprobación previa en mutaciones:** las consultas de solo lectura (`gh issue list`, `gh project view`, lectura de `docs/plan.md`) no requieren autorización; toda creación o modificación de `docs/plan.md` o de GitHub Projects requiere aprobación explícita del usuario.
3. **Autenticación para Projects:** antes de ejecutar `gh project`, verificar `gh auth status`. Si falta el scope `project`, detener la operación sobre Projects e indicar al usuario que ejecute:
   ```bash
   gh auth refresh -s project
   ```
4. **Respeto a reglas del repositorio:** mantener la convención de ramas, las condiciones de revisión y merge asistido definidas en `AGENTS.md`, y aplicar `.agents/skills/commits-granulares/SKILL.md` al commitear cambios en `docs/plan.md`.

## 2. Gestión de `docs/plan.md`

### Plantilla oficial

Todo `docs/plan.md` gestionado por esta skill debe conservar exactamente estas cinco secciones:

```markdown
# Plan de trabajo · Feria Andina

## Equipo y roles
| Persona | Rol(es) | Herramienta de IA principal |
|---|---|---|

## Backlog priorizado
| # | Historia (link al issue) | Estimación | Responsable | Sprint |
|---|---|---|---|---|

## Sprints
- Sprint <N> (<fechas>): <objetivo>

## Acuerdos del equipo
- Ramas: `<tipo>/<num-issue>-<descripcion-corta>` (usar `feature/<num-issue>-<descripcion-corta>` para historias funcionales)
- Nadie mergea con el pipeline en rojo
- Acuerdos multi-persona (incluir cuando haya más de un integrante): todo PR tiene al menos una revisión de otra persona y reunión de seguimiento acordada

## Riesgos y cómo los manejamos
| Riesgo | Qué hacemos si pasa |
|---|---|
```

### Procedimientos

1. **Inicializar `docs/plan.md`:**
   - Si el archivo no existe, crearlo usando la plantilla oficial.
   - Cargar únicamente los integrantes, sprints, acuerdos aplicables y riesgos confirmados por el usuario.
   - Consultar issues existentes con `gh issue list --state all` antes de poblar el backlog.
2. **Actualizar `Backlog priorizado`:**
   - Verificar cada historia o ítem contra GitHub (`gh issue view <id>`) para confirmar número, título y enlace real.
   - **Prohibido registrar estados volátiles** (`En curso`, `Cerrada`, etc.) dentro de `docs/plan.md`; el estado vivo se consulta en GitHub Issues y el Kanban.
   - Mantener el backlog siempre actualizado: actualizar `docs/plan.md` en bloque al planificar cada Sprint, o en el Paso 0 al asignar una historia fuera de planificación.
   - Finalizado el Sprint 0, listar en `Backlog priorizado` únicamente historias de usuario (`label:historia`) alineadas 1:1 con el Project #7 (las tareas técnicas menores quedan solo en GitHub Issues).
   - Mantener la estimación alineada con el campo del Project (`S`, `M` o `L`) en historias de usuario; dejar `—` en tareas de arranque previas al Sprint 1.
3. **Actualizar `Sprints`, `Acuerdos del equipo` y `Riesgos`:**
   - Registrar fechas y objetivos reales por sprint sin estados volátiles.
   - Preservar los acuerdos mínimos del equipo y no contradecir `AGENTS.md`.

## 3. Gestión y sincronización del GitHub Project

### Operaciones automatizadas con `gh project`

1. **Inspeccionar estado previo:**
   ```bash
   gh project list --owner <owner>
   gh project field-list <num> --owner <owner> --format json
   gh project item-list <num> --owner <owner> --format json
   ```
2. **Crear y vincular el Project al repositorio:**
   ```bash
   gh project create --owner <owner> --title "Feria Andina"
   gh project link <num> --owner <owner> --repo <owner>/<repo>
   ```
3. **Crear campos propios necesarios:**
   ```bash
   gh project field-create <num> --owner <owner> --name "Estimación" --data-type SINGLE_SELECT --single-select-options "S,M,L"
   ```
   Si el equipo gestiona sprints en un campo propio además de `docs/plan.md`, crear `Sprint` con `--data-type SINGLE_SELECT` o `TEXT`. No crear el campo `Prioridad`, ya que no forma parte de la metodología establecida.
4. **Añadir historias y actualizar campos:**
   - Sincronizar con el Project **únicamente issues con etiqueta `historia`** (nunca tareas técnicas o de configuración):
     ```bash
     gh project item-add <num> --owner <owner> --url <url-issue-historia>
     ```
   - Editar el valor de un campo de selección única usando los IDs devueltos por `field-list --format json` e `item-list --format json`:
     ```bash
     gh project item-edit --id <item-id> --project-id <project-id> --field-id <field-id> --single-select-option-id <option-id>
     ```
5. **Trazabilidad issue ↔ PR:**
   - Verificar que cada historia tenga un issue con etiqueta `historia` en el Project y que los PRs queden enlazados a su issue (mediante `Closes #<id>` o rama vinculada en *Development*).

### Vistas, estados y automatización

1. **Vista `Kanban` y vista `Sprints`:**
   - Mantener la vista principal `Kanban` en modo tablero agrupada por `Status`, usando `gh` (incluida la API de GitHub vía `gh` cuando los subcomandos `gh project` no cubran vistas o edición de columnas).
   - Mantener una vista `Sprints` en formato `Table` agrupada por `Sprint` para visualizar las historias asignadas a cada sprint y su `Estimación` (`S`, `M`, `L`). El campo de selección única muestra el conteo por tamaño/sprint; si se requiriera suma numérica automática, sería necesario un campo numérico adicional.
2. **Columnas de `Status` y reglas de transición:**
   - `Por hacer`: toda historia por asignar.
   - `En curso`: toda historia asignada (sin PR abierto en espera de aprobación).
   - `En revisión`: toda historia con PR abierto en espera de aprobación.
   - `Hecho`: toda historia cerrada o mergeada a su rama padre.
3. **Automatización de cambios de estado:**
   - Combinar los *built-in workflows* nativos del Project (`Auto-add to project` con filtro `is:issue label:historia`, `Item added to project` → `Por hacer`, `Pull request linked to issue` → `En revisión`, `Pull request merged` / `Item closed` → `Hecho` y `Auto-close issue`) con la actualización automática vía `gh` ejecutada por el agente en los hitos no cubiertos por workflows nativos (como la transición a `En curso` al asignar la historia en el Paso 0), sin almacenar PATs ni secretos en el repositorio.
   - Dejar para verificación visual en la interfaz web únicamente lo que el API no exponga (como el filtro interno o mapeo de destino de los *built-in workflows*).

## 4. Checklist de verificación

- [ ] `docs/plan.md` conserva las cinco secciones de la plantilla, no contiene datos inventados ni estados volátiles y mantiene el backlog actualizado.
- [ ] Todos los enlaces a issues y PRs en `docs/plan.md` corresponden a elementos reales del repositorio.
- [ ] El Project cuenta con vista `Kanban`, vista `Sprints` agrupada por `Sprint`, las 4 columnas de `Status` (`Por hacer`, `En curso`, `En revisión`, `Hecho`), campos `Estimación` y `Sprint` (sin `Prioridad`) y únicamente historias (`label:historia`) sincronizadas.
