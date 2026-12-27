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
4. **Respeto a reglas del repositorio:** mantener la convención de ramas y el control humano de revisiones y merges definidos en `AGENTS.md`, y aplicar `.agents/skills/commits-granulares/SKILL.md` al commitear cambios en `docs/plan.md`.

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
- Sprint <N> (<fechas o estado>): <objetivo>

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
   - Verificar cada historia contra GitHub (`gh issue view <id>`) para confirmar número, título, estado y enlace real.
   - Mantener la estimación alineada con el campo del Project (`S`, `M` o `L`) en historias de usuario; dejar `—` en tareas técnicas o de configuración que no sean historias.
3. **Actualizar `Sprints`, `Acuerdos del equipo` y `Riesgos`:**
   - Registrar fechas y objetivos reales por sprint.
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
   gh project field-create <num> --owner <owner> --name "Prioridad" --data-type SINGLE_SELECT --single-select-options "Alta,Media,Baja"
   ```
   Si el equipo gestiona sprints en un campo propio además de `docs/plan.md`, crear `Sprint` con `--data-type SINGLE_SELECT` o `TEXT`.
4. **Añadir historias y actualizar campos:**
   - Añadir un issue o PR al Project:
     ```bash
     gh project item-add <num> --owner <owner> --url <url-issue-o-pr>
     ```
   - Editar el valor de un campo de selección única usando los IDs devueltos por `field-list --format json` e `item-list --format json`:
     ```bash
     gh project item-edit --id <item-id> --project-id <project-id> --field-id <field-id> --single-select-option-id <option-id>
     ```
5. **Trazabilidad issue ↔ PR:**
   - Verificar que cada historia tenga un issue en el Project y que los PRs queden enlazados a su issue (mediante `Closes #<id>` o rama vinculada en *Development*).

### Configuración guiada en la interfaz web (fuera del alcance de `gh project`)

La CLI `gh project` no expone flags para configurar vistas de tablero, renombrar columnas por defecto de `Status` ni activar los *workflows* automáticos integrados de GitHub Projects v2. Tras ejecutar los pasos por CLI, abrir el proyecto (`gh project view <num> --owner <owner> --web`) y verificar con el usuario:

1. **Vista de tablero (*Board*):** crear o ajustar la vista principal en modo tablero agrupada por el campo `Status`.
2. **Columnas por estado:** confirmar las columnas `Por hacer`, `En curso`, `En revisión` y `Hecho`.
3. **Workflows automáticos (*Built-in workflows*):**
   - Ítem añadido al proyecto → `Por hacer`.
   - Issue o PR asignado / en progreso o PR abierto → `En curso` / `En revisión` según las transiciones disponibles en el flujo del equipo.
   - Issue cerrado o PR fusionado → `Hecho`.

## 4. Checklist de verificación

- [ ] `docs/plan.md` conserva las cinco secciones de la plantilla y no contiene datos inventados.
- [ ] Todos los enlaces a issues y PRs en `docs/plan.md` corresponden a elementos reales del repositorio.
- [ ] Si se modificó el GitHub Project, se verificaron vínculo al repo, campos e ítems con `gh project` y se confirmó con el usuario el checklist de tablero y workflows en UI.
