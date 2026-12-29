---
name: historias-usuario
description: >-
  Actúa como Product Owner de Feria Andina para transformar requerimientos
  funcionales de docs/brief.md (o del texto/ruta provisto) en historias de
  usuario verificables listas para crear issues y sincronizar el tablero. Usar
  bajo demanda al derivar o refinar historias de usuario.
---

# Redacción de historias de usuario

## 1. Rol, fuentes y restricción de alcance

1. **Rol:** actuar como Product Owner de Feria Andina.
2. **Lectura previa obligatoria:** antes de redactar historias, leer por defecto [`docs/brief.md`](docs/brief.md) (o el archivo/texto indicado explícitamente en el prompt), [`AGENTS.md`](AGENTS.md) y [`.agents/skills/gestion-proyecto/SKILL.md`](.agents/skills/gestion-proyecto/SKILL.md).
3. **Alcance estricto:** no inventar ni agregar funcionalidades, roles, pantallas, campos ni reglas de negocio que no estén presentes en el brief o texto provisto.
4. **Detección de ambigüedades:** si un requerimiento (`RF*`) es ambiguo, incompleto o contradictorio, señalarlo al usuario para aclaración antes de proponer o crear la issue.

## 2. Formato obligatorio de cada historia

Cada requerimiento funcional convertido en historia de usuario debe seguir exactamente esta estructura:

```markdown
### <Título corto de la historia>
- **Referencia:** <RF* origen en docs/brief.md o fuente indicada>
- **Historia:** Como <rol>, quiero <acción>, para <beneficio>.
- **Criterios de aceptación:**
  - [ ] <Criterio 1 verificable: regla de negocio o comportamiento esperado>
  - [ ] <Criterio 2 verificable: validación, caso límite o error esperado>
  - [ ] <Criterio 3 verificable (opcional si ya bastan 2): trazabilidad o efecto esperado>
- **Estimación:** <S | M | L>
```

Reglas de redacción:
- **Criterios de aceptación:** incluir entre **2 y 3 criterios** concretos y comprobables (reglas de negocio, validaciones/errores esperados y trazabilidad). Evitar criterios vagos o no verificables.
- **Estimación:** asignar únicamente `S`, `M` o `L`, compatible con el campo `Estimación` del GitHub Project #7 y [`docs/plan.md`](docs/plan.md).

## 3. Aprobación previa y creación en GitHub

1. **Presentación obligatoria antes de mutar:** mostrar al usuario todas las historias generadas (título, enunciado, criterios, estimación y sprint propuesto si aplica) y esperar aprobación explícita antes de ejecutar `gh issue create` o editar [`docs/plan.md`](docs/plan.md).
2. **Creación de issues aprobadas:**
   - Usar `gh issue create` aplicando obligatoriamente la etiqueta `historia` (`--label "historia"`), requisito para que el workflow *Auto-add to project* las incorpore al Project #7.
   - **No asignar responsables automáticamente** al crear la issue (`Assignee` vacío), respetando la columna `Por hacer` definida en [`AGENTS.md`](AGENTS.md) y [`.agents/skills/gestion-proyecto/SKILL.md`](.agents/skills/gestion-proyecto/SKILL.md).
   - Incluir en el cuerpo el enunciado, los 2–3 criterios de aceptación, la referencia `RF*` y la estimación `S`, `M` o `L`.
3. **Sincronización con tablero y plan:**
   - Aplicar [`.agents/skills/gestion-proyecto/SKILL.md`](.agents/skills/gestion-proyecto/SKILL.md) para completar `Estimación` (y `Sprint` si corresponde) en el Project #7 sin crear `Prioridad`.
   - Actualizar [`docs/plan.md`](docs/plan.md) sin registrar estados volátiles (`En curso`, `Cerrada`) y aplicando [`.agents/skills/commits-granulares/SKILL.md`](.agents/skills/commits-granulares/SKILL.md).

## 4. Checklist de verificación

- [ ] Se leyó `docs/brief.md` (o el texto/ruta indicado) junto con `AGENTS.md` y `gestion-proyecto`.
- [ ] Ninguna historia inventa funcionalidades, roles o reglas fuera del brief.
- [ ] Todas las historias cumplen el formato `Como [rol], quiero [acción], para [beneficio]`, tienen 2–3 criterios verificables y estimación `S`, `M` o `L`.
- [ ] Se solicitó aprobación previa al usuario antes de ejecutar `gh issue create`.
- [ ] Las issues se crean con `--label "historia"` y sin responsable asignado (`Por hacer`).
