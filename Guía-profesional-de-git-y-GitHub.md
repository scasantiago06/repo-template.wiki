<html>
<body>
<!--StartFragment--><!-- obsidian --><p><em>Versión 1.0 · diciembre 2026 · Buenas prácticas para repositorios personales y de equipo</em></p>
<p>Esta guía está pensada para <strong>consultarse</strong>, no para leerse de corrido. Se organiza en cuatro partes según <em>cuándo</em> haces cada cosa: una vez por máquina, una vez por repositorio, cada día, y cuando algo sale mal.</p>
<h2 data-heading="Cómo usar esta guía">Cómo usar esta guía</h2>
<p>Cada práctica tiene un nivel para que un repo de portafolio no cargue con procesos de empresa:</p>

Nivel | Cuándo aplicarlo
-- | --
Básico | Todos los repos, incluso un portafolio
Estándar | Proyectos que quieres mantener o mostrar con seriedad
Avanzado | Equipos, repos con despliegues o secretos, o máximo rigor


<p><strong>Resumen de <code>git reset</code></strong>: <code>--soft</code> conserva los cambios en staging, <code>--mixed</code> (por defecto) los deja sin preparar y <code>--hard</code> descarta cambios y commits. Prefiere <code>git revert</code> en historial público.</p>
<hr>
<h2 data-heading="Apéndice A. macOS: llavero para SSH">Apéndice A. macOS: llavero para SSH</h2>
<p>Crea o edita <code>~/.ssh/config</code>:</p>
<pre><code class="language-text">Host github.com
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_ed25519
</code></pre>
<p>Y registra la clave con <code>ssh-add --apple-use-keychain ~/.ssh/id_ed25519</code>.</p>
<h2 data-heading="Apéndice B. Fuentes oficiales y de referencia">Apéndice B. Fuentes oficiales y de referencia</h2>
<ul>
<li>Rulesets: <a href="https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets" class="external-link" target="_blank" rel="noopener nofollow">https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets</a></li>
<li>Seguridad de GitHub Actions: <a href="https://docs.github.com/en/enterprise-cloud@latest/actions/reference/security/secure-use" class="external-link" target="_blank" rel="noopener nofollow">https://docs.github.com/en/enterprise-cloud@latest/actions/reference/security/secure-use</a></li>
<li>Funciones de seguridad por plan: <a href="https://docs.github.com/en/code-security/getting-started/github-security-features" class="external-link" target="_blank" rel="noopener nofollow">https://docs.github.com/en/code-security/getting-started/github-security-features</a></li>
<li>Políticas de PAT: <a href="https://docs.github.com/en/organizations/managing-programmatic-access-to-your-organization/setting-a-personal-access-token-policy-for-your-organization" class="external-link" target="_blank" rel="noopener nofollow">https://docs.github.com/en/organizations/managing-programmatic-access-to-your-organization/setting-a-personal-access-token-policy-for-your-organization</a></li>
<li>Conventional Commits: <a href="https://conventionalcommits.org/en/v1.0.0" class="external-link" target="_blank" rel="noopener nofollow">https://conventionalcommits.org/en/v1.0.0</a></li>
<li>Documentación de Git: <a href="https://git-scm.com/docs" class="external-link" target="_blank" rel="noopener nofollow">https://git-scm.com/docs</a></li>
<li>Plantillas de <code>.gitignore</code>: <a href="https://github.com/github/gitignore" class="external-link" target="_blank" rel="noopener nofollow">https://github.com/github/gitignore</a></li>
</ul><!--EndFragment-->
</body>
</html>*Versión 1.0 · diciembre 2026 · Buenas prácticas para repositorios personales y de equipo*

Esta guía está pensada para **consultarse**, no para leerse de corrido. Se organiza en cuatro partes según *cuándo* haces cada cosa: una vez por máquina, una vez por repositorio, cada día, y cuando algo sale mal.

## Cómo usar esta guía

Cada práctica tiene un nivel para que un repo de portafolio no cargue con procesos de empresa:

| Nivel | Cuándo aplicarlo |
| --- | --- |
| **Básico** | Todos los repos, incluso un portafolio |
| **Estándar** | Proyectos que quieres mantener o mostrar con seriedad |
| **Avanzado** | Equipos, repos con despliegues o secretos, o máximo rigor |

Para no repetir la Parte 2 en cada repo, usa el **repositorio template** descrito en la guía complementaria.

---

## Parte 1. Una vez por máquina

### 1.1 Identidad y configuración global \[Básico\]

```bash
git config --global user.name 'Nombre Apellido'
git config --global user.email 'ID+usuario@users.noreply.github.com'
git config --global init.defaultBranch main
git config --global color.ui auto
git config --global pull.ff only
git config --global fetch.prune true
git config --global push.autoSetupRemote true
git config --list --show-origin
```

- **Correo**: en GitHub > Settings > Emails activa *Keep my email addresses private* y *Block command line pushes that expose my email*, y usa el correo noreply de arriba. En un entorno laboral usa el correo corporativo.
- **`pull.ff only`**: `git pull` falla si las ramas divergieron, en lugar de crear merges accidentales. Entonces decides conscientemente (`git pull --rebase` o merge). Alternativa popular: `pull.rebase true`.
- **`fetch.prune`**: elimina referencias a ramas remotas ya borradas.
- **`push.autoSetupRemote`**: el primer `git push` de una rama crea y vincula la rama remota (Git 2.37 o superior).
- Si trabajas en Windows, macOS y Linux, usa un `.gitattributes` con `* text=auto` en cada repo (Parte 2) en lugar de depender de `core.autocrlf`.

### 1.2 Autenticación \[Básico\]

Orden de preferencia: **SSH** para el uso diario, **GitHub CLI** (`gh auth login`) para operaciones de la plataforma y **PAT** solo para automatizaciones.

**Configurar SSH (Ed25519):**

```bash
ssh-keygen -t ed25519 -C 'tu-correo@ejemplo.com'
eval $(ssh-agent -s)
ssh-add ~/.ssh/id_ed25519
```

1. Usa una *passphrase* al generar la clave.
2. Copia el contenido de `~/.ssh/id_ed25519.pub` en GitHub > Settings > SSH and GPG keys > New SSH key (tipo *Authentication Key*).
3. Verifica con `ssh -T git@github.com`.
4. Clona siempre por SSH: `git clone git@github.com:usuario/repo.git`.

En macOS, para guardar la clave en el llavero, ver el Apéndice A.

**2FA \[Básico\]**: es obligatoria. Prefiere *passkeys* o una app TOTP y guarda los códigos de recuperación en un gestor de contraseñas cifrado.

**Tokens de acceso personal (PAT) \[Estándar\]**:

- Usa *fine-grained tokens*: un solo repositorio y permisos mínimos.
- Expiración corta. Recomendado: 30 a 90 días. Ojo: no es un límite de la plataforma; en organizaciones el máximo por defecto para fine-grained es 366 días y los tokens classic pueden no expirar.
- Nunca los pegues en código ni en el README; guárdalos en *Secrets* de GitHub o en un gestor.
- Revisa y revoca los que no uses en Settings > Developer settings.

> Todo lo anterior funciona en Git Bash o en WSL (ya que en PowerShell no existe `eval`), el problema es que te pedirá passphrase por cada sesión que inicies. En windows el agente queda corriendo en segundo plano y ya no pedirá passphrase por cada sesión, a continuación se explica:
#### 1.2.1 Cómo hacerlo en Windows

**Paso 1.** Abre PowerShell **como administrador** (clic derecho > _Ejecutar como administrador_), porque cambiar servicios lo requiere:

```powershell
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
Get-Service ssh-agent
```

La última línea debe mostrar `Running`. Con `Automatic`, el servicio arrancará con Windows y no tendrás que repetir esto.

**Paso 2.** En un PowerShell normal, añade tu clave (te pedirá el passphrase una sola vez):

```powershell
ssh-add $env:USERPROFILE\.ssh\id_ed25519
```

**Paso 3.** Verifica que quedó cargada:

```powershell
ssh-add -l
```

Muestra la huella de cada clave en el agente. Debe coincidir con la tuya (la de `ssh-keygen -lf ~/.ssh/id_ed25519.pub`), así que es un buen ejercicio para comprobar lo que vimos antes. El agente de Windows normalmente conserva las claves añadidas incluso después de reiniciar.

**Paso 4.** Prueba de nuevo `ssh -T git@github.com`. Si ya registraste la clave pública en GitHub, ahora no debería pedirte el passphrase.

Hay dos programas `ssh` en tu PC y no hablan igual con el agente:

|      | ssh.exe windows                | ssh.exe git                     |
| ---- | ------------------------------ | ------------------------------- |
| ruta | `C:\Windows\System32\OpenSSH\` | `C:\Program Files\Git\usr\bin\` |
Si Git usa el suyo, desde Git Bash (donde ese es el `ssh` por defecto) no verá tu clave cargada en el servicio y te pedirá el passphrase cada vez, aunque en PowerShell todo funcione.

#### Cómo dejarlo funcionando en cualquier terminal

Hay que decirle a **Git** que use siempre el `ssh` de Windows:

```powershell
git config --global core.sshCommand 'C:/Windows/System32/OpenSSH/ssh.exe'
```

Esto se guarda en tu `.gitconfig` y vale para `git push`, `git pull` y `git clone` desde PowerShell, Git Bash, VS Code o cualquier otra terminal. No tendrás que ejecutar `eval` en ninguna.
### 1.3 Commits firmados con SSH \[Avanzado\]

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
```

Registra la misma clave pública en GitHub como *Signing Key* (tipo distinto a Authentication). Tus commits mostrarán la insignia **Verified**, y un ruleset puede exigir firmas.

---

## Parte 2. Una vez por repositorio

### 2.0 Checklist para un repo nuevo

| Práctica | Nivel |
| --- | --- |
| README, `.gitignore`, `LICENSE`, `.gitattributes` | Básico |
| Ruleset de `main` (repos públicos, o privados con plan Pro/Team) | Básico |
| Secret scanning y push protection | Básico |
| Dependabot (alertas y actualizaciones) | Estándar |
| CI con permisos mínimos y acciones fijadas a SHA | Estándar |
| Plantillas de PR e issues, `SECURITY.md`, `CONTRIBUTING.md` | Estándar |
| `CODEOWNERS` | Avanzado |
| Commits firmados obligatorios | Avanzado |
| Hook pre-commit con gitleaks | Avanzado |

### 2.1 Estructura base

```text
mi-proyecto/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.yml
│   │   ├── feature_request.yml
│   │   └── config.yml
│   ├── workflows/
│   │   └── ci.yml
│   ├── CODEOWNERS
│   ├── dependabot.yml
│   └── pull_request_template.md
├── .env.example
├── .gitattributes
├── .gitignore
├── CONTRIBUTING.md
├── LICENSE
├── README.md
└── SECURITY.md
```

### 2.2 `.gitignore` y manejo de secretos \[Básico\]

- **No mantengas una tabla a mano**: parte de las plantillas oficiales del repo `github/gitignore` (GitHub las ofrece al crear el repo o buscarlas en el repo oficial [[gitignores](https://github.com/github/gitignore)](https://github.com/github/gitignore)) y añade tus reglas: `.env`, `.env.*`, `*.log`, `secrets.json`, `.DS_Store`.
- Versiona un `.env.example` con los nombres de las variables y **sin valores reales**.
- **.NET**: `appsettings.json` normalmente se versiona (sin secretos). Las credenciales van en *User Secrets* (`dotnet user-secrets`) o variables de entorno; ignora solo los archivos locales con datos propios.
- `.gitignore` **no afecta archivos que ya están rastreados**. Para dejar de rastrear uno: `git rm --cached archivo` y haz commit.
- Antes de cada push revisa `git status` y `git diff --staged`.
- **Si un secreto llegó a un commit**: (1) revócalo y rótalo de inmediato; (2) límpialo del historial con `git filter-repo` si el repo es público o importante; (3) asume que ya está comprometido. Borrarlo en un commit posterior no basta.
- \[Avanzado\]: Instala un hook pre-commit con **gitleaks** como primera barrera local.

#### 2.2.1 Cómo configurar gitleaks
##### Paso 1. Instalar gitleaks en Windows

Hay dos caminos:
- **winget** (el gestor de paquetes de Windows). En PowerShell:

```powershell
winget install gitleaks
gitleaks version
```

Si `gitleaks version` responde con un número, está listo. Si PowerShell no lo reconoce justo tras instalar, cierra y abre la terminal.
##### Paso 2. Probarlo a mano (sin hook)

Ya sirve para escanear tus repos existentes, que es muy útil para auditar los que tienes. Desde la carpeta de un repo:

```powershell
gitleaks git -v
```

Revisa **todo el historial**. En versiones antiguas el equivalente es `gitleaks detect -v` Si encuentra algo, te muestra el archivo, la línea y el commit.
##### Paso 3. Conectarlo como hook pre-commit

Framework `pre-commit` (la que documenta gitleaks)

Necesita Python (para `pip`).
1. Instala el framework: `pip install pre-commit` y comprueba con `pre-commit --version`.
2. En la raíz del repo crea `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.0.0
    hooks:
      - id: gitleaks
```

El `rev` de arriba es un marcador. Ejecuta `pre-commit autoupdate` para que lo cambie por la última versión.

3. Activa el hook en ese repo: `pre-commit install`.

Nota: cada clon debe ejecutar `pre-commit install` de nuevo.
##### Paso 4. Comprobar que funciona

En un repo **de prueba**, crea un archivo con un secreto **falso** con forma de token, por ejemplo una línea como `token = ghp_` seguida de 36 caracteres aleatorios, y haz `git add` y `git commit`.

##### Posibles errores
###### El `WARNING`: No incluido en el path

```powershell
WARNING: The scripts pip.exe, pip3.15.exe and pip3.exe are installed in
'C:\Users\scasa\AppData\Local\Python\pythoncore-3.15-64\Scripts' which is not on PATH.
```

Los programas que se instalan con pip (como `pip.exe`, y también el `pre-commit.exe`) quedan en esa carpeta `Scripts`. Windows solo ejecuta por su nombre los programas que están en carpetas listadas en el **`PATH`**, y esa carpeta no está.

*Solución: Tecla Windows, escribe `variables de entorno`, entra en `Editar las variables de entorno del sistema` > `Variables de entorno`, selecciona `Path` en la sección de **tu usuario**, pulsa `Editar` > `Nuevo` y pega esa ruta.*
##### Siguiente paso

Activa el hook en ese repo y haz una prueba completa sobre todos los archivos, como recomienda la documentación de pre-commit al añadir un hook nuevo:

```powershell
pre-commit install
pre-commit run --all-files
```

- `pre-commit install` crea el hook en `.git/hooks/pre-commit`.
- `pre-commit run --all-files` lo ejecuta ya mismo sobre todo el repo, sin esperar a un commit. La primera vez descarga e instala gitleaks en un entorno propio, así que tarda un poco.
##### Cómo verificar si un repo ya lo tiene

```powershell
Test-Path .git/hooks/pre-commit
```
### 2.3 README y licencia \[Básico\]

**README** (en un portafolio es lo más importante): qué es y para qué sirve, captura o demo, stack, cómo ejecutarlo, cómo correr las pruebas, estado o roadmap y licencia.

**Licencia**: sin `LICENSE`, por defecto nadie puede reutilizar tu código. MIT es la opción permisiva más común; elígela desde GitHub al crear el repo.

### 2.4 Seguridad en GitHub \[Básico\]

| Función | Repo público | Repo privado |
| --- | --- | --- |
| Secret scanning y push protection | Gratis; push protection activo por defecto | Requiere GitHub Secret Protection |
| Code scanning (CodeQL) | Gratis | Requiere GitHub Code Security |
| Alertas de Dependabot | Disponibles | Disponibles |
| Rulesets | Plan Free | Plan Pro o Team |

Activa en Settings > Security (los nombres del menú cambian con frecuencia; verifícalos): alertas y actualizaciones de seguridad de Dependabot, secret scanning, push protection y, si aplica, CodeQL.

### 2.5 Rulesets para `main` \[Básico\]

Settings > Rules > Rulesets > New ruleset, apuntando a la rama por defecto. Reglas recomendadas:

- Restringir eliminación y bloquear *force push* \[Básico\].
- Exigir pull request antes de mergear \[Básico\]. En un repo personal, 0 aprobaciones requeridas: tú puedes mergear, pero nada llega a `main` sin PR.
- Exigir que el CI (status check) pase \[Estándar\].
- Historial lineal, compatible con squash o rebase \[Estándar\].
- Exigir commits firmados \[Avanzado\].
- Exigir revisión de code owners \[Avanzado\].

Los rulesets se pueden exportar e importar como JSON; ver la guía del template.

### 2.6 Métodos de merge \[Estándar\]

Settings > General > Pull Requests: permite **solo squash merge** y activa *Automatically delete head branches*.

| Método | Resultado | Cuándo usarlo |
| --- | --- | --- |
| Merge commit | Conserva todo el historial con un commit de fusión | Equipos que valoran la trazabilidad exacta |
| **Squash** | Un commit limpio por PR | Recomendado por defecto; el título del PR se convierte en el mensaje |
| Rebase and merge | Historial lineal con los commits originales | Solo si cada commit de la rama ya es limpio |

No confundas esto con `pull.ff` o `pull.rebase`: esas opciones controlan cómo se comporta **tu** `git pull` local, no cómo se fusiona un PR en GitHub.

### 2.7 Dependabot \[Estándar\]

Son tres cosas distintas: **alertas** (avisan de vulnerabilidades), **security updates** (abren PRs de corrección) y **version updates** (actualizaciones periódicas, definidas en `dependabot.yml`).

```yaml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
  # Cambia npm por nuget, pip, maven, etc. según tu proyecto
  - package-ecosystem: npm
    directory: /
    schedule:
      interval: weekly
```

### 2.8 GitHub Actions seguro \[Estándar\]

- Define permisos mínimos: en Settings > Actions > General deja *Workflow permissions* en solo lectura y declara `permissions:` en cada workflow.
- **Fija cada acción de terceros a un SHA completo** (40 caracteres) con la versión en un comentario. Un tag puede moverse si la cuenta del mantenedor se compromete. El ecosistema `github-actions` de Dependabot actualiza esos SHA con PRs revisables.
- Usa `persist-credentials: false` en `actions/checkout`.
- No uses `pull_request_target` con código de forks salvo que entiendas bien el riesgo.
- Los secretos solo en *Secrets*, nunca en el YAML.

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
      - uses: actions/checkout@SHA-COMPLETO-DE-40-CARACTERES # v4.x.x
        with:
          persist-credentials: false
      - run: echo Aquí van tu build y tus tests
```

### 2.9 Plantillas y archivos de comunidad \[Estándar\]

- **Pull request template**: checklist con pruebas locales, documentación actualizada, issue vinculado y sin secretos.
- **Issue forms**: formularios en YAML dentro de `.github/ISSUE_TEMPLATE/`, más estructurados que los `.md` clásicos.
- **`SECURITY.md`**: cómo reportar vulnerabilidades (correo o *Private vulnerability reporting*).
- **`CONTRIBUTING.md`**: cómo clonar, ramas, convención de commits y cómo abrir un PR.
- **`CODEOWNERS`** \[Avanzado\]: por ejemplo `* @tu-usuario`.
- Para tus repos personales, un repositorio público llamado `.github` en tu cuenta puede aportar estos archivos como valores por defecto. Verifica los detalles en la documentación oficial.

---

## Parte 3. Rutina diaria

### 3.1 Flujo completo \[Básico\]

1. **Sincroniza**: `git switch main && git pull`
2. **Crea una rama**: `git switch -c feat/descripcion-corta`
3. **Trabaja en commits pequeños**, cada uno con un solo cambio lógico.
4. **Revisa**: `git status` y `git diff`.
5. **Prepara con cuidado**: `git add -p` (o archivos concretos) y luego `git diff --staged`. Evita `git add .` a ciegas.
6. **Commit**: `git commit -m 'feat(auth): agregar login con token'`
7. **Mantén la rama al día** (si es solo tuya): `git fetch origin` y `git rebase origin/main`.
8. **Publica**: `git push`
9. **Abre el PR**: `gh pr create --fill`, con `Closes #17` en la descripción. Revisa tu propio diff antes de pedir revisión.
10. **Espera el CI en verde** y haz *squash merge*.
11. **Limpia**:

```bash
git switch main
git pull
git branch -d feat/descripcion-corta
```

Tras un *squash merge*, `git branch -d` suele fallar porque Git no reconoce la rama como fusionada. Confirma en GitHub que el PR se mergeó y usa `git branch -D`.

### 3.2 Nombres de ramas

Prefijo por tipo y *kebab-case*: `feat/`, `fix/`, `docs/`, `refactor/`, `chore/`. Con issue: `fix/17-error-login`. Ramas de vida corta (días, no semanas) y `main` siempre estable.

### 3.3 Mensajes de commit \[Estándar\]

Usa **Conventional Commits**: `tipo(alcance opcional): descripción`.

| Tipo | Uso | Efecto en SemVer |
| --- | --- | --- |
| `feat` | Nueva funcionalidad | MINOR |
| `fix` | Corrección de un error | PATCH |
| `feat!` o `BREAKING CHANGE:` en el pie | Cambio incompatible | MAJOR |
| `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore` | El resto | Ninguno |

Reglas prácticas de redacción (muy extendidas):

- Asunto de unas 50 caracteres, en imperativo y sin punto final.
- Línea en blanco y cuerpo (\~72 columnas) que explique el **por qué**, no el qué.
- Referencias en el pie: `Refs: #17`.

```text
fix(api): evitar doble envío del formulario

El botón seguía activo mientras la petición estaba en curso, lo que
generaba registros duplicados. Se deshabilita hasta recibir respuesta.

Closes #17
```

Con squash merge solo importa que el **título del PR** siga la convención.

### 3.4 Trabajo interrumpido (stash)

```bash
git stash push -u -m 'wip: descripción'
git stash list
git stash pop
```

La opción `-u` incluye archivos nuevos sin rastrear, que `git stash` solo ignora.

### 3.5 Versiones y releases \[Estándar\]

Usa **SemVer** (`MAJOR.MINOR.PATCH`):

```bash
git tag -a v1.0.0 -m 'Primera versión estable'
git push origin v1.0.0
```

Luego crea un *Release* en GitHub con notas (pueden generarse automáticamente).

### 3.6 Checklist antes de pedir revisión

- El PR hace una sola cosa y es pequeño.
- El CI pasa y lo probé localmente.
- README y documentación actualizados.
- Sin secretos, archivos binarios ni basura (`git diff --staged`).
- Vinculado al issue (`Closes #n`).

---

## Parte 4. Rescate: si algo sale mal

| Situación | Solución | Ojo |
| --- | --- | --- |
| Agregué un archivo a staging por error | `git restore --staged archivo` | Antes del primer commit usa `git rm --cached archivo` |
| Quiero descartar cambios sin commit | `git restore archivo` | Irreversible |
| Error en el último commit, no publicado | `git commit --amend` | Nunca si ya hiciste push |
| Autor o correo equivocado, no publicado | `git commit --amend --reset-author` | Igual: solo antes de publicar |
| Hice commit en `main` por error, sin publicar | `git switch -c nueva-rama`, luego `git switch main` y `git reset --hard origin/main` | La rama nueva conserva tu commit |
| Deshacer un commit ya publicado | `git revert <hash>` | Para un merge commit: `git revert -m 1 <hash>` |
| Hice un reset o borré algo que necesitaba | `git reflog` y luego `git switch -c recuperada <hash>` | El reflog conserva el historial local por un tiempo limitado |
| Mi rama divergió del remoto | `git pull --rebase` | Resuelve conflictos y `git rebase --continue` |
| Reescribí una rama mía ya publicada | `git push --force-with-lease` | Jamás en `main` ni en ramas compartidas |
| Conflicto de merge | Edita las marcas `<<<<<<<`, `git add`, y continúa | Cancelar: `git merge --abort` o `git rebase --abort` |
| Un archivo rastreado debía ignorarse | `git rm --cached archivo` y commit | Agrégalo también a `.gitignore` |
| Subí un secreto | **Rótalo primero**, luego limpia el historial con `git filter-repo` | Asume que ya está comprometido |

**Resumen de `git reset`**: `--soft` conserva los cambios en staging, `--mixed` (por defecto) los deja sin preparar y `--hard` descarta cambios y commits. Prefiere `git revert` en historial público.

---

## Apéndice A. macOS: llavero para SSH

Crea o edita `~/.ssh/config`:

```text
Host github.com
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_ed25519
```

Y registra la clave con `ssh-add --apple-use-keychain ~/.ssh/id_ed25519`.

## Apéndice B. Fuentes oficiales y de referencia

- Rulesets: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets
- Seguridad de GitHub Actions: https://docs.github.com/en/enterprise-cloud@latest/actions/reference/security/secure-use
- Funciones de seguridad por plan: https://docs.github.com/en/code-security/getting-started/github-security-features
- Políticas de PAT: https://docs.github.com/en/organizations/managing-programmatic-access-to-your-organization/setting-a-personal-access-token-policy-for-your-organization
- Conventional Commits: https://conventionalcommits.org/en/v1.0.0
- Documentación de Git: https://git-scm.com/docs
- Plantillas de `.gitignore`: https://github.com/github/gitignore