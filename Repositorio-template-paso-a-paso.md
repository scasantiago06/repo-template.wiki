# Repositorio template: paso a paso

*Guía complementaria de la Guía Profesional de Git y GitHub · Versión 1.0 · diciembre 2026*

Objetivo: crear **una sola vez** un repositorio plantilla con toda la estructura profesional (archivos base, seguridad, CI, plantillas) y poder crear cada repo nuevo con unos pocos comandos.

## Qué hace (y qué no hace) un template

- **Sí copia**: la estructura de directorios y los archivos de la rama por defecto; opcionalmente, las demás ramas (*Include all branches*). Las ramas copiadas tienen historiales sin relación, así que no puedes hacer PRs ni merges entre ellas.
- **El repo nuevo empieza con un solo commit**, a diferencia de un fork.
- **No soporta Git LFS**: un template no puede incluir archivos almacenados con LFS.
- **No copia los ajustes del repositorio** (rulesets, métodos de merge, seguridad, permisos de Actions). Por eso este documento incluye un script que los aplica en cada repo nuevo.
- **Cambios futuros del template no se propagan** a repos ya creados.

## Requisitos

- Git instalado y configurado (Parte 1 de la guía principal).
- Clave SSH registrada y 2FA activa.
- GitHub CLI instalado y autenticado:

```bash
gh auth login
gh auth status
```

Reemplaza `TU-USUARIO` por tu usuario de GitHub en todos los comandos.

## Paso 1. Crear el repositorio

```bash
gh repo create repo-template --public --license mit --clone
cd repo-template
mkdir -p .github/ISSUE_TEMPLATE .github/workflows .github/rulesets scripts
```

Puede ser público o privado. Si es privado, los rulesets y algunas funciones de seguridad dependen de tu plan (ver la tabla de la guía principal).

## Paso 2. Crear los archivos base

Cada bloque es un archivo. Puedes copiarlo con el editor o con `cat > archivo << 'EOF'`.

### 2.1 `.gitignore`

Punto de partida genérico. Al iniciar un proyecto, añade al final la plantilla de tu lenguaje desde https://github.com/github/gitignore.

```text
# Secretos y entorno
.env
.env.*
!.env.example
*.pem
*.key
secrets.json

# Logs y temporales
*.log
tmp/

# Sistema y editores
.DS_Store
Thumbs.db
.idea/
```

### 2.2 `.gitattributes`

```text
* text=auto
```

### 2.3 `.env.example`

```text
# Copia este archivo a .env y completa los valores. Nunca subas .env
API_KEY=
DATABASE_URL=
```

### 2.4 `README.md`

```markdown
# Nombre del proyecto

Una o dos frases: qué es y para qué sirve.

## Demo
Captura o enlace.

## Stack
- Lenguaje / framework / base de datos

## Cómo ejecutarlo
1. Clonar el repositorio
2. Copiar .env.example a .env
3. Instalar dependencias y ejecutar

## Pruebas
Comando para correr los tests.

## Estado y roadmap
- [ ] Pendiente 1

## Licencia
MIT
```

### 2.5 `SECURITY.md`

```markdown
# Política de seguridad

Si encuentras una vulnerabilidad, no abras un issue público.
Reporta de forma privada a: tu-correo@ejemplo.com
(o usa Security > Report a vulnerability en este repositorio).
```

### 2.6 `CONTRIBUTING.md`

```markdown
# Cómo contribuir

1. Crea una rama desde main: feat/descripcion-corta o fix/descripcion-corta
2. Haz commits pequeños siguiendo Conventional Commits (feat, fix, docs, chore...)
3. Abre un Pull Request y completa la plantilla
4. Espera que el CI pase y se apruebe la revisión
```

### 2.7 `.github/CODEOWNERS`

```text
* @TU-USUARIO
```

### 2.8 `.github/pull_request_template.md`

```markdown
## Qué cambia y por qué

## Issue relacionado
Closes #

## Checklist
- [ ] Probé los cambios localmente
- [ ] Actualicé README y documentación si aplica
- [ ] No incluyo secretos ni archivos innecesarios
- [ ] El título sigue Conventional Commits
```

### 2.9 Issue forms

`.github/ISSUE_TEMPLATE/bug_report.yml`:

```yaml
name: Reporte de bug
description: Algo no funciona como se esperaba
labels: [bug]
body:
  - type: textarea
    id: descripcion
    attributes:
      label: Qué ocurre y qué esperabas
    validations:
      required: true
  - type: textarea
    id: pasos
    attributes:
      label: Pasos para reproducirlo
    validations:
      required: true
  - type: input
    id: entorno
    attributes:
      label: Entorno (sistema operativo, versión)
```

`.github/ISSUE_TEMPLATE/feature_request.yml`:

```yaml
name: Solicitud de mejora
description: Propón una nueva funcionalidad
labels: [enhancement]
body:
  - type: textarea
    id: problema
    attributes:
      label: Qué problema resuelve
    validations:
      required: true
  - type: textarea
    id: propuesta
    attributes:
      label: Propuesta de solución
```

`.github/ISSUE_TEMPLATE/config.yml`:

```yaml
blank_issues_enabled: true
```

### 2.10 `.github/dependabot.yml`

```yaml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
  # Descomenta y ajusta según el proyecto (npm, nuget, pip, maven...)
  # - package-ecosystem: npm
  #   directory: /
  #   schedule:
  #     interval: weekly
```

### 2.11 `.github/workflows/ci.yml`

El template no incluye una acción de terceros con un SHA inventado. Al crear un proyecto real, descomenta `actions/checkout` y fíjalo al SHA completo de la versión que elijas (cópialo desde la página de releases/tags del repo de la acción). Dependabot lo mantendrá actualizado.

```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      # - uses: actions/checkout@SHA-COMPLETO-DE-40-CARACTERES # v4.x.x
      #   with:
      #     persist-credentials: false
      - run: echo Reemplaza este paso por el build y los tests del proyecto
```

El job se llama `build`: ese nombre es el *status check* que exigirá el ruleset.

## Paso 3. Ruleset de `main` como JSON

Guarda esto en `.github/rulesets/protect-main.json`. Bloquea el borrado y el *force push* de `main`, exige PR (con 0 aprobaciones, apto para trabajo individual) y exige que el check `build` pase. El rol Admin (id 5) puede saltarse las reglas únicamente mediante un PR.

```json
{
  "name": "protect-main",
  "target": "branch",
  "enforcement": "active",
  "conditions": {
    "ref_name": { "include": ["~DEFAULT_BRANCH"], "exclude": [] }
  },
  "bypass_actors": [
    { "actor_id": 5, "actor_type": "RepositoryRole", "bypass_mode": "pull_request" }
  ],
  "rules": [
    { "type": "deletion" },
    { "type": "non_fast_forward" },
    {
      "type": "pull_request",
      "parameters": {
        "required_approving_review_count": 0,
        "dismiss_stale_reviews_on_push": false,
        "require_code_owner_review": false,
        "require_last_push_approval": false,
        "required_review_thread_resolution": false
      }
    },
    {
      "type": "required_status_checks",
      "parameters": {
        "strict_required_status_checks_policy": false,
        "required_status_checks": [ { "context": "build" } ]
      }
    }
  ]
}
```

Para un nivel **Avanzado**, añade `{ "type": "required_signatures" }` a `rules` y pon `require_code_owner_review` en `true`. Para un equipo, sube `required_approving_review_count` a 1 o más.

También puedes importarlo a mano: Settings > Rules > Rulesets > New ruleset > Import a ruleset.

## Paso 4. Script que aplica los ajustes

Guarda esto en `scripts/apply-settings.sh`. Se ejecuta **desde la raíz del repo nuevo**.

```bash
#!/usr/bin/env bash
set -euo pipefail

REPO=${1:?Uso: bash scripts/apply-settings.sh OWNER/REPO}

echo '1/5 Métodos de merge y limpieza de ramas'
gh repo edit $REPO --enable-squash-merge --enable-merge-commit=false --enable-rebase-merge=false --delete-branch-on-merge

echo '2/5 Alertas y actualizaciones de seguridad de Dependabot'
gh api --method PUT repos/$REPO/vulnerability-alerts
gh api --method PUT repos/$REPO/automated-security-fixes

echo '3/5 Secret scanning y push protection'
gh api --method PATCH repos/$REPO -f 'security_and_analysis[secret_scanning][status]=enabled' -f 'security_and_analysis[secret_scanning_push_protection][status]=enabled' || echo 'No disponible en este repo (plan o visibilidad). Actívalo manualmente si aplica.'

echo '4/5 Permisos de Actions en solo lectura'
gh api --method PUT repos/$REPO/actions/permissions/workflow -f default_workflow_permissions=read -F can_approve_pull_request_reviews=false

echo '5/5 Ruleset de main'
gh api --method POST repos/$REPO/rulesets --input .github/rulesets/protect-main.json

echo Listo. Verifica en Settings del repositorio.
```

Algunos endpoints y nombres de ajustes cambian con el tiempo: si un paso falla, revisa la documentación de la API de GitHub y ajusta el script. Un fallo en el paso 3 es normal en repos privados sin Secret Protection.

## Paso 5. Publicar el template

```bash
git status
git add .
git commit -m 'chore: estructura inicial del template'
git push
```

Revisa `git status` antes de `git add .` (aquí es seguro porque todo el contenido es nuevo y lo acabas de escribir).

## Paso 6. Marcar el repo como template

En GitHub: Settings > General > marca **Template repository**. O desde la terminal:

```bash
gh repo edit TU-USUARIO/repo-template --template
```

## Paso 7. Probar con un repo desechable

```bash
gh repo create prueba-template --template TU-USUARIO/repo-template --private --clone
cd prueba-template
bash scripts/apply-settings.sh TU-USUARIO/prueba-template
```

Verifica:

- [ ] Settings > Rules muestra `protect-main` activo.
- [ ] Un `git push` directo a `main` es rechazado.
- [ ] Un PR de prueba ejecuta el check `build` y se puede mergear con *squash y merge commit*.
- [ ] La rama se borra sola al mergear.
- [ ] Settings > Security muestra las alertas de Dependabot activas.

Si todo funciona, elimina el repo de prueba: `gh repo delete TU-USUARIO/prueba-template --yes` (requiere permiso adicional: `gh auth refresh -s delete_repo`).

## Paso 8. Flujo para cada repo nuevo

```bash
gh repo create mi-proyecto --template TU-USUARIO/repo-template --public --clone
cd mi-proyecto
bash scripts/apply-settings.sh TU-USUARIO/mi-proyecto
```

Después personaliza:

1. `README.md`: nombre, descripción, demo.
2. `.gitignore`: añade la plantilla de tu lenguaje.
3. `dependabot.yml`: descomenta tu ecosistema.
4. `ci.yml`: añade build y tests, y fija las acciones a un SHA.
5. `CODEOWNERS` y `SECURITY.md`: tu usuario y tu correo.
6. `LICENSE`: confirma el año y el titular.

Haz estos cambios en una rama y mergéalos por PR, como en cualquier repo.

## Paso 9. Aplicarlo a repos que ya tienes

Los repos existentes no se actualizan solos. Para cada uno:

```bash
git clone git@github.com:TU-USUARIO/repo-template.git /tmp/repo-template
cd mi-repo-existente
git switch -c chore/adoptar-buenas-practicas
# Copia los archivos que falten (sin sobrescribir los tuyos) desde /tmp/repo-template
bash /tmp/repo-template/scripts/apply-settings.sh TU-USUARIO/mi-repo-existente
```

Revisa el diff antes de commitear y mergea por PR. Ojo: el script exige el check `build`, así que asegúrate de que el repo tenga `ci.yml` o ajusta el ruleset.

## Paso 10. Mantener el template

- Dependabot (ecosistema `github-actions`) mantiene actualizadas las acciones del propio template.
- Cambia el template por PR, como cualquier repo, y etiqueta versiones (`v1.0.0`, `v1.1.0`) para saber desde cuál creaste cada proyecto.
- Revisa el template cada pocos meses: documentación de GitHub, versiones de acciones y nombres de ajustes.
- Opcional: crea un repositorio público llamado `.github` en tu cuenta para que GitHub use ciertos archivos de comunidad (issue forms, `SECURITY.md`) como valores por defecto en tus repos que no los tengan. Confirma el alcance exacto en la documentación oficial.

## Checklist final

- [ ] Template creado y marcado como *Template repository*
- [ ] `apply-settings.sh` probado en un repo desechable
- [ ] Ruleset `protect-main` verificado (push directo bloqueado)
- [ ] CI en verde con el check `build`
- [ ] Repo de prueba eliminado
- [ ] Flujo de 3 comandos memorizado o guardado como alias
