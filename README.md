# ♻️ Reusable · Semgrep (escaneo de código en PRs)

Workflow reutilizable para correr **Semgrep** en Pull Requests.  
Incluye reglas community + packs para **JS/TS/React**, soporta **baseline** (revisar solo cambios), publica **comentario en el PR**, genera **summary** (top 50), adjunta **artifact SARIF** y corta el job según el **umbral** que elijas.

---

## 🚀 Qué hace

- Detecta los **archivos cambiados** del PR (opcional).
- Resuelve **baseline** (`--baseline-ref` o `--baseline-commit`).
- Ejecuta `semgrep scan` con:
  - tu config central (default: `_shared_semgrep/.semgrep/semgrep.yml`);
  - packs: `p/ci`, `p/owasp-top-ten`, `p/secrets`, `p/javascript`, `p/react`;
  - severidad de **reporte**: `INFO` (para ver todo en el summary/comentario).
- Publica resultados:
  - 💬 **Comentario** en el PR,
  - ✅ **Summary** en *Checks* (top 50),
  - 📦 **Artifact** `semgrep-sarif`,
  - 🛡️ (si aplica) **Code scanning** en *Security*.
- 🔒 **Gate** del pipeline por umbral (`ERROR`, `WARNING`, `NONE`).

---

## ✅ Requisitos

- El repo de reglas compartidas (`Adviters/semgrep`) tiene que ser **público** para que el job pueda clonarlo sin PAT.
- Archivo de reglas por defecto en el repo compartido:
  - `_shared_semgrep/.semgrep/semgrep.yml` (personalizable vía `config_path`).
- `SEMGREP_READ_TOKEN` ya no se usa. Si un caller todavía lo envía, el workflow lo acepta y lo ignora.

> En repos **privados** sin GHAS, el upload a *Code scanning* se salta sin romper el pipeline. Igual tendrás comentario, summary y artifact.

---

## 🔧 Inputs

| Input           | Tipo    | Default                                | Descripción |
|-----------------|---------|----------------------------------------|-------------|
| `config_path`   | string  | `_shared_semgrep/.semgrep/semgrep.yml` | Ruta a la config de Semgrep (en el workspace del job). |
| `fail_severity` | string  | `ERROR`                                 | Umbral que **frena** el job: `ERROR`, `WARNING`, `NONE`. |
| `baseline_ref`  | string  | `""`                                    | Rama base para baseline (`--baseline-ref origin/<rama>`). Si vacío, usa `github.base_ref`; si tampoco existe, no usa baseline. |
| `only_changed`  | boolean | `true`                                  | Si `true`, corre solo archivos cambiados; si no hay cambios o es `false`, hace **full scan**. |

> La decisión final “solo cambios vs full scan” se basa en la **existencia de `changed_code.txt`**. Si `only_changed: true` pero no hubo cambios, corre **full scan**.

---

## 🔐 Permisos requeridos

```yaml
permissions:
  contents: read
  actions: read
  pull-requests: write   # para comentar en el PR
  issues: write          # el action usa scope de issues para PRs
  checks: write          # para el summary
  security-events: write # solo tiene efecto si el repo es público / GHAS
```

---

## 🧩 Cómo usarlo (caller)

Creá `.github/workflows/semgrep.yml` en tu repo **de aplicación**:

```yaml
name: Semgrep (PRs)

on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]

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
    with:
      # Uso diario (ruido bajo)
      fail_severity: ERROR
      baseline_ref: ${{ github.base_ref }}
      only_changed: true

      # — Diagnóstico / full scan (temporal) —
      # fail_severity: WARNING
      # baseline_ref: ""
      # only_changed: false
```

---

## 📦 Qué obtengo en cada run

- ✅ **Summary** (Checks → *Semgrep findings (top 50)*).
- 💬 **Comentario** con los hallazgos en el PR.
- 📦 **Artifact** `semgrep-sarif` descargable.
- 🛡️ **Code scanning alerts** (solo público/GHAS).

---

## 🛠️ Personalización de reglas

- Mantené tus reglas en el repo compartido (default `/_shared_semgrep/.semgrep/semgrep.yml`).
- Podés cambiar la ruta con `config_path`.
- Dentro del YAML podés:
  - ajustar severidades,
  - `paths.include` / `paths.exclude`,
  - sumar reglas para otros lenguajes.

Ejemplo mini (JS/TS):

```yaml
rules:
  - id: no-eval
    message: No uses eval.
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
```

Ignorar puntual: `// nosemgrep` o `// nosemgrep: rule-id`.

---

## 🧪 Prueba rápida (smoke test)

Agregá un archivo nuevo en el PR: `src/SemgrepDemo.tsx`

```tsx
export function SemgrepDemo({ html }: { html: string }) {
  console.log('debug');             // WARNING
  fetch('http://example.com');      // WARNING (HTTP)
  // @ts-ignore
  eval('2 + 2');                    // ERROR
  const el = document.getElementById('app');
  if (el) el.innerHTML = html;      // ERROR
  return <div dangerouslySetInnerHTML={{ __html: html }} />; // ERROR
}
```

Con `only_changed: true` debería reportarlo; si no, corré una vez en **full scan** (ver inputs).

---

## 🧭 Tips

- **Solo cambios + baseline** reduce ruido en PRs.  
  Si ves “Rules run: 1 / Targets: 1” aun con cambios, probá una corrida **full scan** temporal.
- ¿Mucho ruido? Dejá `fail_severity: ERROR` o ajustá reglas/paths.
- ¿Infra (Docker/K8s/Terraform)? Sumá packs en la config central.

---

## ❗ Problemas comunes

- **`Resource not accessible by integration`** al subir SARIF:  
  Repo privado sin GHAS → es esperado; el paso se ignora. El resto funciona (summary/comentario/artifact).

- **“Rules run: 1 / Targets: 1”** aun con el archivo de prueba:  
  Forzá:
  ```yaml
  with:
    fail_severity: WARNING
    baseline_ref: ""
    only_changed: false
  ```
  y confirmá que el log diga **“Running on full repo…”** con **>160 rules**.

- **`--validate` falla (no encuentra config)**:  
  Revisá `config_path` y que el checkout de `Adviters/semgrep` haya podido clonar el repo (tiene que ser público).

---

## 🧰 Mantenimiento

- Semgrep se instala con `pip` (`semgrep>=1.73.0`).  
  Si querés fijar una versión exacta, ajustá esa línea del workflow.
- Packs incluidos por defecto: `p/ci`, `p/owasp-top-ten`, `p/secrets`, `p/javascript`, `p/react`.  
  Podés sumar/quitar packs en el step de escaneo del reusable.
