## Step 3: /conventions learn-ops-client

**Skill execution: `/conventions ~/workspace/lms/learn-ops-client`**

### Linter Detected
- Tool: **ESLint**
- Config location: `package.json` → `eslintConfig` key
- Extends: `react-app`

### Configuration Summary

The `react-app` preset bundles these plugins (discovered by reading `node_modules/eslint-config-react-app/index.js`):
- `eslint-plugin-react` — React-specific rules (JSX syntax, component patterns)
- `eslint-plugin-react-hooks` — enforces React Hooks rules (exhaustive-deps, rules-of-hooks)
- `eslint-plugin-jsx-a11y` — accessibility checks for JSX elements
- `eslint-plugin-import` — validates ES module import/export patterns
- `eslint-plugin-flowtype` — Flow type annotation support (bundled but inactive without Flow)

**Key rules active (severity — what it checks):**
1. `no-unused-vars` (warn) — flags variables, imports, or function parameters that are declared but never referenced
2. `react-hooks/exhaustive-deps` (warn) — flags `useEffect`/`useCallback` calls whose dependency arrays are missing variables used inside the callback
3. `jsx-a11y/alt-text` (warn) — requires `<img>` elements to have an `alt` prop for screen reader support
4. `import/no-anonymous-default-export` (warn) — flags module default exports that have no name, making stack traces harder to read
5. `react/jsx-no-target-blank` (warn) — flags `<a target="_blank">` without `rel="noreferrer"`, which is a security risk in older browsers
6. `no-throw-literal` (warn) — requires only Error objects to be thrown, not plain strings or literals
7. `array-callback-return` (warn) — requires `Array.map()` and similar callbacks to always return a value

### Run Command

```
npx eslint /home/johnlu/workspace/lms/learn-ops-client/src/
```
(or from inside the project directory: `npx eslint src/`)

### Linter Output (first run)

```
/home/johnlu/workspace/lms/learn-ops-client/src/components/Loading.js
  7:9  warning  img elements must have an alt prop, either with meaningful text, or an empty string for decorative images  jsx-a11y/alt-text

/home/johnlu/workspace/lms/learn-ops-client/src/components/Settings.js
  1:1  warning  Assign object to a variable before exporting as module default  import/no-anonymous-default-export

/home/johnlu/workspace/lms/learn-ops-client/src/components/StudentViews.js
  12:10  warning  'Repos' is defined but never used  no-unused-vars

... (many more warnings across multiple files)
```

### First Issue Fixed

- **File and line:** `src/components/Loading.js`, line 7
- **Rule:** `jsx-a11y/alt-text`
- **Fix:** Added `alt=""` to the `<img>` element — an empty string is the correct value for decorative images that convey no information
- **Change:** `<img src={loading} style={...} />` → `<img src={loading} style={...} alt="" />`
- **Verification:** Re-ran `npx eslint src/components/Loading.js` — no warnings reported

---

## Step 4: /conventions learn-ops-api

**Skill execution: `/conventions ~/workspace/lms/learn-ops-api`**

### Linter Detected
- Tool: **Pylint**
- Config location: `.pylintrc` in the `learn-ops-api` root
- Run via Docker (docker-compose.yml found in `learn-ops-infrastructure/`)

### Configuration Summary

**`.pylintrc` contents:**
```
[FORMAT]
good-names=i,j,ex,pk

[MESSAGES CONTROL]
disable=broad-except,arguments-differ,missing-function-docstring
```

**Disabled rules and what each would flag if enabled:**
- `broad-except` — flags `except Exception:` catch blocks that are too general; disabled because the codebase intentionally catches broad exceptions in some areas
- `arguments-differ` — flags overriding methods whose argument signatures differ from the parent class; disabled to allow flexible Django view and model method overrides
- `missing-function-docstring` — flags functions and methods with no docstring; disabled because the codebase doesn't require inline docs on every function

**Good names allowed without warning:** `i`, `j`, `ex`, `pk` — short identifiers that are conventional (loop indexes, exceptions, primary keys)

**Note:** No `load-plugins` line is present in `.pylintrc`, meaning `pylint-django` is NOT explicitly configured. Pylint may still produce false positives on Django ORM patterns (e.g., `E1101: Class has no 'objects' member`), which were visible in the output.

### Run Command

From the `learn-ops-infrastructure` directory (where `docker-compose.yml` lives):

```
docker compose exec api pylint LearningAPI/
```

### Linter Output (first run)

```
************* Module LearningAPI
LearningAPI/__init__.py:1:0: C0103: Module name "LearningAPI" doesn't conform to snake_case naming style (invalid-name)
************* Module LearningAPI.apps
LearningAPI/apps.py:1:0: C0114: Missing module docstring (missing-module-docstring)
LearningAPI/apps.py:3:0: C0115: Missing class docstring (missing-class-docstring)
LearningAPI/apps.py:7:8: C0415: Import outside toplevel (LearningAPI.signals) (import-outside-toplevel)
LearningAPI/apps.py:7:8: W0611: Unused import LearningAPI.signals (unused-import)
... (many more warnings)
```

### First Issue Fixed

- **First reported:** `LearningAPI/__init__.py:1:0: C0103: invalid-name` — but this is the module directory name `LearningAPI` not conforming to snake_case. Renaming the entire module would break the project; a disable comment inside the empty file does not suppress this category of check.
- **Skipped:** Per convention, `invalid-name` on `__init__.py` is skipped when the module name is an established project name.
- **Actual first fix:** `LearningAPI/apps.py:1:0: C0114: missing-module-docstring`
- **Rule:** `missing-module-docstring` (category C — convention)
- **Fix:** Added a module-level docstring as the first line of `apps.py`
- **Change:** Added `"""LearningAPI Django application configuration."""` before the imports
- **Verification:** Re-ran `docker compose exec api pylint LearningAPI/apps.py` — `C0114` no longer appears for that file

---

## Step 5: Prompt Refinement Notes

### Gaps Found on First Run

**1. `invalid-name` on `__init__.py` is not actionable**

The SKILL.md said to "fix the first reported warning or error." In the pylint run, the first issue was `C0103: invalid-name` on `LearningAPI/__init__.py`. This is about the directory name (`LearningAPI` vs `learning_api`), not file content — a pylint disable comment inside the empty `__init__.py` file does not suppress module-name checks. The file must exist as `LearningAPI` to match the Django app name.

**Update made to SKILL.md:** Added an exception note — when the first pylint issue is `invalid-name` on an `__init__.py` (module name can't be changed without breaking the project), skip it and fix the next actionable issue.

**2. pylint-django was not detected**

The `.pylintrc` in `learn-ops-api` does not include a `load-plugins=pylint-django` line. The SKILL.md instructed looking for this, but it's absent. However, the pylint output still shows `E1101: Class has no 'objects' member` errors — suggesting pylint-django is either not active or not suppressing these. The SKILL.md guidance was reasonable but the actual config doesn't match the expected setup described in the prompt context.

**No update made** — the skill correctly reports what's actually in the config file. The discrepancy is in the project setup, not the skill.

**3. Missing: `react-app` preset plugin introspection**

On first run, the skill correctly identified the `react-app` extends value and resolved plugins by reading `node_modules/eslint-config-react-app/index.js`. This worked well. No change needed.

### SKILL.md Updates Made

- Added exception: when first pylint issue is `invalid-name` on `__init__.py`, note it cannot be fixed by editing the file and move to the next actionable issue.

---

## Step 6: Comparison with Manual Exercise

### What did the skill find correctly on the first run?

- **ESLint:** Correctly identified `react-app` as the extends value, resolved all active plugins by reading `node_modules`, and found real linting violations. The first warning (`jsx-a11y/alt-text` in `Loading.js`) was found and fixed correctly.
- **Pylint:** Correctly located `.pylintrc`, read all disabled rules, reported the `good-names` setting, and ran the linter via `docker compose exec api`.
- Run commands were generated with full paths as required.

### What did it miss or get wrong?

- **`invalid-name` handling:** The SKILL.md initially did not account for the unactionable `invalid-name` check on `LearningAPI/__init__.py`. The manual exercise explicitly instructed students to skip this one; the skill had to discover this limitation through trial.
- **pylint-django not in config:** The prompt context described `pylint-django` as a loaded plugin, but the actual `.pylintrc` has no `load-plugins` entry. The skill accurately reported the real config rather than the expected one — which is correct behavior, but means the AI output differs from the manual exercise's description.
- **First ESLint warning differs from manual:** The manual exercise fixed `no-unused-vars` in `LearnOps.js` (line 8). The skill found `jsx-a11y/alt-text` in `Loading.js` as the first warning — likely because the student already fixed the `LearnOps.js` issue before this AI run. The skill correctly acted on the current state of the codebase.

### What improved after refinement?

- The SKILL.md now explicitly handles the `invalid-name` on `__init__.py` edge case, directing the skill to skip it and explain why rather than attempting an ineffective fix.
- The step-by-step structure (detect → summarize config → show run command → run → fix) was effective and required no structural changes.
