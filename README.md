Reusable: Semgrep (code scan en PRs)

Workflow reutilizable para correr Semgrep en Pull Requests.
Incluye reglas community + packs para JS/TS/React, soporta baseline para revisar solo cambios, publica comentario en el PR, genera summary con el “top 50”, adjunta artifact SARIF y falla el job según el umbral que elijas.

¿Qué hace?

(Opcional) Detecta los archivos cambiados del PR respecto a la rama base.

Resuelve baseline (--baseline-ref o --baseline-commit).

Ejecuta semgrep scan con:

tu config central (_shared_semgrep/.semgrep/semgrep.yml por default),

packs: p/ci, p/owasp-top-ten, p/secrets, p/javascript, p/react,

severidad de reporte: INFO (así ves todo en el summary/comentario).

Publica:

Comentario en el PR con los hallazgos,

Summary en la pestaña Checks (top 50),

Artifact semgrep-sarif.

(Si el repo es público o tenés GHAS) sube el SARIF a Code scanning.

Gate del pipeline por umbral (ERROR, WARNING o NONE).

Requisitos

PAT con acceso de lectura al repo de reglas compartidas (Adviters/semgrep).

Guardalo como secreto SEMGREP_READ_TOKEN en el repo/ambiente/organización.

Alcance sugerido del PAT: repo:read.

Este workflow asume que en el repo compartido existe el archivo:

_shared_semgrep/.semgrep/semgrep.yml (puede cambiarse por input).

No necesitás GHAS. Si el repo es privado sin GHAS, el paso “Upload SARIF to GitHub Security” se salta sin romper el pipeline. Igual verás el comentario, summary y el artifact.

Inputs
Input	Tipo	Default	Descripción
config_path	string	_shared_semgrep/.semgrep/semgrep.yml	Ruta a tu config Semgrep (en el workspace del job).
fail_severity	string	ERROR	Umbral que corta el job: ERROR, WARNING, NONE.
baseline_ref	string	""	Rama base para baseline (--baseline-ref origin/<rama>). Si va vacío, usa github.base_ref del PR; si tampoco existe, no usa baseline.
only_changed	boolean	true	Si true, corre solo sobre archivos cambiados; si no hay cambios o es false, hace full scan.

Nota: La decisión final de “solo cambiados vs. full scan” se hace por la existencia de changed_code.txt. Si only_changed: true y no hubo cambios, se hace full scan.

Permisos que requiere el job
permissions:
  contents: read
  actions: read
  pull-requests: write   # para comentar en el PR
  issues: write          # el action usa scope de issues para PRs
  checks: write          # para el summary
  security-events: write # solo tiene efecto si el repo es público o con GHAS

Cómo usarlo en tu repo (caller)

Crea .github/workflows/semgrep.yml en tu repo de aplicación:

name: Semgrep (PRs)

on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]
  # Opcional: filtrar paths que disparan el workflow
  # paths:
  #   - "src/**"
  #   - ".github/workflows/semgrep.yml"

concurrency:
  group: semgrep-${{ github.event.pull_request.head.repo.full_name }}-${{ github.event.pull_request.head.ref }}
  cancel-in-progress: true

jobs:
  semgrep:
    if: ${{ !github.event.pull_request.draft }}
    uses: Adviters/semgrep/.github/workflows/_semgrep.yml@main
    permissions:
      contents: read
      actions: read
      pull-requests: write
      issues: write
      checks: write
      security-events: write
    secrets:
      SEMGREP_READ_TOKEN: ${{ secrets.SEMGREP_READ_TOKEN }}
    with:
      # Valores recomendados “día a día”:
      fail_severity: ERROR
      baseline_ref: ${{ github.base_ref }}
      only_changed: true

      # Para una corrida de diagnóstico / full-scan:
      # fail_severity: WARNING
      # baseline_ref: ""
      # only_changed: false

¿Qué obtengo en cada run?

✅ Summary (Checks → Semgrep): tabla con top 50 findings.

💬 Comentario en el PR con los hallazgos.

📦 Artifact semgrep-sarif descargable.

🛡️ Code scanning alerts (solo público o GHAS).

Personalización de reglas

Mantené tus reglas en Adviters/semgrep (por defecto se usa _shared_semgrep/.semgrep/semgrep.yml).

Podés cambiar la ruta con el input config_path.

Dentro de tu YAML de reglas podés:

subir/bajar severidades,

fijar paths.include / paths.exclude,

añadir reglas para otros lenguajes.

Ejemplo mínimo de reglas JS/TS:

rules:
  - id: no-eval
    message: No uses eval (seguridad/performance).
    severity: ERROR
    languages: [javascript, typescript]
    pattern: eval(...)

  - id: react-dangerously-set-inner-html
    message: Evitá dangerouslySetInnerHTML (XSS).
    severity: ERROR
    languages: [javascript, typescript]
    pattern: |
      <... dangerouslySetInnerHTML={{ __html: ... }} ... />

  - id: no-console-in-src
    message: Evitá console.* en código de producción.
    severity: WARNING
    languages: [javascript, typescript]
    paths:
      include: ["/src/**"]
    pattern-either:
      - pattern: console.log(...)
      - pattern: console.warn(...)
      - pattern: console.error(...)
      - pattern: console.debug(...)


Ignorar puntualmente: // nosemgrep o // nosemgrep: rule-id.
