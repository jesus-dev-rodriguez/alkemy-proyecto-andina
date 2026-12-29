# AGENTS.md

Reglas transversales del repositorio para colaboración humano–IA.

## 1. Estructura del monorepo

- El proyecto es un monorepo compuesto por `api/` y `web/`.
- Cada carpeta tendrá su propio archivo (`api/AGENTS.md`, `web/AGENTS.md`) con stack, comandos y convenciones locales.
- **Precedencia:** los `AGENTS.md` locales especializan cómo trabajar dentro de su carpeta, pero nunca anulan ni relajan las reglas globales de este archivo raíz.
- La arquitectura general y reglas especializadas vivirán en documentos dedicados (`ARCHITECTURE.md`) o skills específicas.

## 2. Flujo obligatorio en GitHub (Issues, Ramas, Commits y PRs)

- **Prohibido trabajar directo en `main`:** toda modificación del proyecto se realiza mediante una issue en su rama correspondiente.
- **Precondición obligatoria antes de implementar o abrir PR:** la issue debe reflejar en GitHub:
  1. **Dueño asignado (`Assignee`)**.
  2. **Rama vinculada en la sección *Development* de la issue**, con nombre `<tipo>/<num-issue>-<descripcion-corta>` (`kebab-case` en español).
- **Asistencia de la IA con `gh`:** si la issue aún no tiene dueño o rama vinculada, el agente no comienza a implementar; previa aprobación en la propuesta, usa `gh` para asignar la issue y crear/vincular la rama desde la issue en GitHub (equivalente a *Create a branch*) y traerla a local.
- **Jerarquía de ramas y PRs:**
  - **Issues padre:** rama creada desde `main` y PR hacia `main`.
  - **Sub-issues:** requieren la rama de su issue padre creada previamente en remoto; su rama parte de ella y su PR apunta hacia la rama de la issue padre.
- **Preparación y revisión de PRs:** después de implementar y al preparar/revisar un PR, se pueden usar [`.agents/skills/describir-pr/SKILL.md`](.agents/skills/describir-pr/SKILL.md) para su descripción y [`.agents/skills/revisar-pr/SKILL.md`](.agents/skills/revisar-pr/SKILL.md) para analizar el diff antes del merge. Estas skills no son requisitos durante el desarrollo y `revisar-pr` permanece estrictamente en modo solo lectura. Sus resultados son insumos: la aprobación de la revisión y la autorización para fusionar corresponden al encargado.
- **Gestión de proyecto y plan de trabajo:** para inicializar o actualizar [`docs/plan.md`](docs/plan.md) y configurar o sincronizar el GitHub Project del equipo, se puede usar [`.agents/skills/gestion-proyecto/SKILL.md`](.agents/skills/gestion-proyecto/SKILL.md) bajo demanda. Es una skill de apoyo opcional que no bloquea consultas de solo lectura ni modifica el flujo de Pair Programming.
- **Redacción de historias de usuario:** para convertir requerimientos funcionales de [`docs/brief.md`](docs/brief.md) (o del texto indicado) en historias de usuario listas para issues del tablero, se puede usar [`.agents/skills/historias-usuario/SKILL.md`](.agents/skills/historias-usuario/SKILL.md) bajo demanda, sin alterar el flujo de Pair Programming.
- **Commits (disparador obligatorio):** antes de ejecutar cualquier `git commit`, leer y aplicar [`.agents/skills/commits-granulares/SKILL.md`](.agents/skills/commits-granulares/SKILL.md) (Conventional Commits en español con tildes, máximo 1 archivo por commit, orden ascendente de dependencias y cuerpo obligatorio).
- **Cierre y restricciones:**
  - Los commits, revisiones y pruebas se realizan en **local** sobre la rama asignada.
  - `git push` de los commits y apertura del PR (vía `gh`) se ejecutan **únicamente al final de las iteraciones**, cuando el usuario confirme explícitamente estar satisfecho.
  - El agente **solo** puede realizar `merge` (hacia `main` o hacia ramas padre) cuando se cumplan todas estas condiciones: (1) el encargado haya realizado y aprobado la `code-review` del PR, (2) el CI/pipeline del PR haya pasado en verde y (3) exista autorización explícita del usuario para proceder con el merge de ese PR.
  - Prohibido `git push --force` o reescribir historial remoto sin autorización explícita.

## 3. Modalidad obligatoria de Pair Programming

Las preguntas y conversaciones que no alteren el proyecto de ninguna manera tienen vía libre. Toda petición que modifique el proyecto (código, documentación o gestión en GitHub) sigue este flujo:

0. **Precondición de issue y rama (Paso 0):** toda tarea vinculada a una issue exige tener la issue asignada y estar posicionado en su rama vinculada antes de analizar, proponer o documentar (salvo si la petición es crear y vincular dicha issue).
1. **Solicitud (Usuario):** pide con contexto suficiente. Si la petición no está sustentada por skills aplicables, el agente debe exigir un prompt con **Rol, Objetivo, Contexto, Restricciones y Formato**.
2. **Propuesta (IA):** analiza con criterio (permitida solo lectura/consulta) y propone el plan, cambio o borrador antes de ejecutar.
3. **Validación de propuesta (Usuario):** valida, ajusta o rechaza la propuesta. Si la acepta, registrar la decisión con su justificación. Si pide ajustes, cerrar esta iteración como ajustada con su motivo y añadir una entrada separada para la nueva petición, sin decisión; después presentar la propuesta revisada. Si la rechaza, registrar el rechazo con su motivo y detener la implementación.
4. **Ejecución (IA):** tras aprobación, verifica/completa la asignación de issue y rama vinculada vía `gh` si aplica, y ejecuta los cambios en **local** con commits en la rama asignada (o ejecuta la gestión aprobada).
5. **Revisión (Usuario):** revisa los cambios locales o el artefacto generado. Si pide modificaciones, cerrar esta iteración como ajustada con su motivo, añadir una entrada pendiente sin decisión para la nueva petición y volver al paso 2 para presentar una propuesta. Si rechaza los cambios, revertir únicamente los archivos de esta iteración, preservar la bitácora y el trabajo ajeno, y luego registrar el rechazo con su motivo. Nunca reescribir historial publicado.
6. **Prueba / Verificación (Usuario):** prueba manualmente o verifica criterios y resultado. Si pide modificaciones, seguir la misma secuencia del paso 5; si rechaza los cambios, revertir únicamente los archivos de esta iteración y registrar el rechazo; si valida, registrar la aceptación.
7. **Cierre / Siguiente iteración (Usuario):** validados los cambios, puede iniciar otra iteración (paso 1) o autorizar explícitamente el `git push` y apertura del PR correspondiente; el merge posterior (manual o ejecutado por el agente) requiere `code-review` aprobada por el encargado, CI en verde y autorización explícita para ese PR.

- **Bitácora obligatoria:** al cerrar una iteración, leer y aplicar [`.agents/skills/bitacora-issue/SKILL.md`](.agents/skills/bitacora-issue/SKILL.md) y registrar la decisión (`aceptado`, `ajustado` o `descartado`) con el motivo explícito del usuario, mediante un commit independiente. Cuando el usuario pida un refinamiento, después de cerrar la iteración anterior añadir otra entrada append-only para la nueva petición, sin campo `Decisión`; esta entrada queda pendiente hasta presentar la propuesta. Tras recibir la decisión sobre esa propuesta, añadir una entrada de decisión separada, sin editar la petición pendiente ni registros anteriores. Si falta o no es clara la justificación de una decisión, pedirla antes de registrarla.
