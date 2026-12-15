# AGENTS.md

Reglas transversales del repositorio para colaboración humano–IA.

## 1. Estructura del monorepo

- El proyecto es un monorepo compuesto por `api/` y `web/`.
- Cada carpeta tendrá su propio archivo (`api/AGENTS.md`, `web/AGENTS.md`) con stack, comandos y convenciones locales.
- **Precedencia:** los `AGENTS.md` locales especializan cómo trabajar dentro de su carpeta, pero nunca anulan ni relajan las reglas globales de este archivo raíz.
- La arquitectura general y reglas especializadas vivirán en documentos dedicados (`ARCHITECTURE.md`) o skills específicas.

## 2. Flujo obligatorio en GitHub (Issues, Ramas, Commits y PRs)

- **Prohibido trabajar directo en `main`:** toda modificación del proyecto se realiza mediante una issue en su rama correspondiente.
- **Precondición obligatoria antes de implementar una issue o abrir un PR de implementación:** la issue debe reflejar en GitHub:
  1. **Dueño asignado (`Assignee`)**.
  2. **Rama vinculada en la sección *Development* de la issue**, con nombre `<tipo>/<num-issue>-<descripcion-corta>` (`kebab-case` en español).
- **Asistencia de la IA con `gh`:** si falta alguna precondición, el agente no analiza ni propone la implementación. Solo presenta una propuesta para completar lo faltante y espera aprobación; después usa `gh` para asignar la issue y crear/vincular la rama desde la issue en GitHub (equivalente a *Create a branch*) y traerla a local.
- **Worktree y rama de trabajo:** toda implementación se realiza exclusivamente en la rama vinculada a la issue. Si se crea un worktree, debe partir de esa rama (o de la rama vinculada a la issue padre para una sub-issue), y se verifica la rama activa antes de modificar archivos. Nunca implementar en `main` ni en una rama no vinculada.
- **Jerarquía de ramas y PRs:**
  - **Issues padre:** rama creada desde `main` y PR hacia `main`.
  - **Sub-issues:** requieren la rama de su issue padre creada previamente en remoto; su rama parte de ella y su PR apunta hacia la rama de la issue padre.
- **Commits (disparador obligatorio):** antes de ejecutar cualquier `git commit`, leer y aplicar [`.agents/skills/commits-granulares/SKILL.md`](.agents/skills/commits-granulares/SKILL.md) (Conventional Commits en español con tildes, máximo 1 archivo por commit, orden ascendente de dependencias y cuerpo obligatorio).
- **Cierre y restricciones:**
  - Los commits, revisiones y pruebas se realizan en **local** sobre la rama asignada.
  - `git push` de los commits y apertura del PR (vía `gh`) se ejecutan **únicamente al final de las iteraciones**, cuando el usuario confirme explícitamente estar satisfecho.
  - El agente **nunca** realiza `merge` (ni hacia `main` ni hacia ramas padre); el merge queda bajo control exclusivo del usuario.
  - Prohibido `git push --force` o reescribir historial remoto sin autorización explícita.

## 3. Enrutamiento de solicitudes y Pair Programming

Antes de actuar, clasificar la intención de la solicitud y aplicar únicamente su ruta:

- **Consulta de solo lectura:** responder sin exigir issue, rama, aprobación ni bitácora, siempre que no se modifique el proyecto ni se publique contenido.
- **Crear o editar una issue:** presentar primero la propuesta y esperar aprobación antes de modificar GitHub. Este flujo no exige rama de implementación ni bitácora.
- **Revisar una PR:** analizarla como una revisión de solo lectura y entregar los hallazgos sin publicarlos. Si se solicita un comentario o review en GitHub, presentar el borrador y esperar autorización explícita antes de publicarlo. Usar las skills de revisión disponibles; crear esas skills queda fuera de esta ruta y de la issue #9.
- **Implementar una issue:** seguir el ciclo de Pair Programming de abajo. La revisión de una PR sin cambios de implementación no activa la precondición de rama de esta ruta.

Toda solicitud que implique modificar código, documentación o gestionar GitHub y que no esté sustentada por una skill aplicable debe incluir **Rol, Objetivo, Contexto, Restricciones y Formato**; si falta contexto necesario, pedirlo antes de proponer.

### Ciclo de implementación de una issue

0. **Precondición de issue y rama:** antes de analizar, proponer o documentar la implementación, verificar que la issue esté asignada y tenga una rama vinculada. Si falta algo, solo se permite proponer completar esa precondición con `gh`; esperar aprobación y luego verificar que la sesión esté en la rama correcta. Para una sub-issue, usar la rama vinculada de su issue padre como base. No crear un worktree desde `main` ni desde una rama ajena a la issue.
1. **Solicitud:** el usuario aporta contexto suficiente o la información requerida por la skill aplicable.
2. **Propuesta:** analizar en modo de solo lectura y describir el cambio antes de ejecutarlo.
3. **Validación de la propuesta:** esperar una decisión explícita. Si se acepta, registrar la aceptación antes de ejecutar. Si se solicitan ajustes, cerrar primero esta iteración como ajustada, con el motivo del usuario, y luego presentar la propuesta revisada. Si se rechaza, registrar el rechazo con el motivo y detener la implementación.
4. **Ejecución:** tras la aprobación, volver a verificar issue, asignación y rama; implementar localmente y exclusivamente en la rama vinculada. Antes de cada commit, leer y aplicar la skill de commits granulares; separar archivos en commits de un archivo cada uno y registrar cada transición de bitácora en su commit independiente.
5. **Revisión de cambios:** esperar la revisión del usuario. Si solicita refinamientos, cerrar esta iteración como ajustada con su motivo antes de modificar. Si rechaza los cambios, revertir únicamente los cambios de esta iteración, preservando la bitácora y el trabajo ajeno; después registrar el rechazo. Nunca reescribir historial ya publicado.
6. **Prueba / verificación:** el usuario verifica los criterios y el resultado. Una solicitud de ajuste o rechazo sigue las mismas reglas de justificación, registro y reversión del paso anterior; si valida, registrar la aceptación.
7. **Cierre / siguiente iteración:** para iniciar otra petición, volver al paso 1 y repetir el ciclo. Solo al cierre y con confirmación explícita de satisfacción se autoriza `git push` y la apertura del PR; el agente nunca hace merge.

- **Bitácora obligatoria:** en cada decisión del usuario que valide, ajuste o rechace la propuesta o los cambios, leer y aplicar [`.agents/skills/bitacora-issue/SKILL.md`](.agents/skills/bitacora-issue/SKILL.md). Registrar en `docs/bitacora-issues-<id>.md` mediante un commit independiente, append-only y sin alterar entradas anteriores. El campo `Por qué` debe contener la justificación explícita del usuario en todos los estados (`aceptado`, `ajustado` o `descartado`); si no la proporciona o no es clara, pedirla y no cerrar ni registrar la decisión hasta confirmarla. Al rechazar cambios, primero revertir únicamente los cambios de la iteración; no eliminar la bitácora ni revertir trabajo ajeno.
