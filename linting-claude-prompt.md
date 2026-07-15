# Task: Build the /conventions Skill and Document Results

## Goal
Build a claude skill that does linting rule checking, linting test run(if any) to show errors or warnings, and fix the first issue. Please note: the skill should be able to be run in any project, so don't be rigid about the repo structure or specific file name when creating the skill. 


## Context

My manual exploration results are already recorded in contribute-notes.md in the learn-ops-infrastructure directory. Reference it when writing the comparison section.

Project context:
- learn-ops-client: frontend repo using ESLint
- learn-ops-api: backend repo using pylint + pylint-django, must be run via docker compose exec api
- learn-ops-infrastructure: where contribute-ai.md should be created
- manual process context is at the end this file

## Step 1

Check that ~/.claude/skills/conventions/SKILL.md exists and read its contents.

## Step 2

Create the file ~/workspace/lms/learn-ops-infrastructure/contribute-ai.md with these four sections:
- ## Step 3: /conventions learn-ops-client
- ## Step 4: /conventions learn-ops-api
- ## Step 5: Prompt Refinement Notes
- ## Step 6: Comparison with Manual Exercise

## Step 3

Run: /conventions ~/workspace/lms/learn-ops-client
Paste full output into Step 3 of contribute-ai.md.
Verify it finds ESLint, reports plugins and rules, and shows the correct run command with full path.

## Step 4

Run: /conventions ~/workspace/lms/learn-ops-api
Paste full output into Step 4 of contribute-ai.md.
Verify it finds pylint-django, explains disabled rules, and shows the docker compose exec api run command.

## Step 5

Compare skill output against contribute-notes.md.
If anything is missing or inaccurate, update ~/.claude/skills/conventions/SKILL.md and rerun both commands.
Document what changed and why in the Step 5 section of contribute-ai.md.

## Step 6

Read contribute-notes.md and write a short comparison in the Step 6 section:
- What did the skill find correctly on the first run?
- What did it miss or get wrong?
- What improved after refinement?

## Final Step

Run:
git add contribute-ai.md
git commit -m "add /conventions skill notes and comparison"
git push

# Manual Process Context for Claude

This file contains everything Claude needs to know about what was done manually in the Linting Exercise so it can write an accurate SKILL.md and populate contribute-ai.md.

---

## What the Manual Exercise Required

The student manually explored two codebases to find linting configurations, fixed one real violation in each, and documented findings in contribute-notes.md saved to learn-ops-infrastructure.

---

## Repo 1: learn-ops-client (JavaScript / ESLint)

### How to run the linter

From inside the learn-ops-client directory:
  npx eslint src/

Each output line reports: file path, line number, severity (warning or error), message, and rule name in parentheses.

### Where the config lives

Inside package.json, find the "eslintConfig" section near the bottom of the file.

### What the config contains

- extends: "react-app"
- The react-app preset bundles several plugins together
- Key plugins included: eslint-plugin-react, eslint-plugin-react-hooks, eslint-plugin-jsx-a11y, eslint-plugin-import
- Rules to document: at least 5 specific rules with severity and what each checks

### What the student fixed

- Found the first warning in the ESLint output
- Made the smallest change that resolves the violation without changing program behavior
- Re-ran npx eslint src/ to confirm the warning was gone
- Documented in contribute-notes.md: file and line, rule name, what was changed

### contribute-notes.md template section for JavaScript

## JavaScript Linter (learn-ops-client)
### Configuration
Extends:
Plugins active:
### Rules I found (at least 5)
Write each rule name, its severity, and what it enforces as a plain sentence.
### First warning fixed
File and line:
Rule:
Fix:

---

## Repo 2: learn-ops-api (Python / pylint)

### How to run the linter

From the learn-ops-infrastructure directory:
  docker compose exec api pylint LearningAPI/

Pylint organizes messages by category:
  C = convention
  R = refactoring
  W = warning
  E = error
  F = fatal

Each line includes: file path, line number, category code, rule name, and message.

### Where the config lives

.pylintrc file in the learn-ops-api directory root.

### What the config contains

- Several rules are explicitly disabled in the [MESSAGES CONTROL] section
- A good-names setting that allows certain short variable names without flagging them
- pylint-django plugin is loaded, which adds Django-aware checks

### Key disabled rules and what each would have flagged if enabled

- missing-module-docstring: flags Python files that have no module-level docstring
- missing-class-docstring: flags classes with no docstring
- missing-function-docstring: flags functions/methods with no docstring
- too-many-ancestors: flags classes that inherit from too many parent classes (common in Django models)
- too-few-public-methods: flags classes that expose very few public methods

### What pylint-django adds

Django-specific awareness: understands Django model fields, ORM patterns, and app structure so pylint does not false-positive on normal Django code.

### What the student fixed

- Found the first warning or convention message in pylint output
- Skipped invalid-name on LearningAPI/__init__.py if that was first (per instructions)
- Made the smallest change that resolves the violation without changing behavior
- Re-ran docker compose exec api pylint LearningAPI/ to confirm it was gone
- Documented in contribute-notes.md: file and line, rule name and category, what was changed

### contribute-notes.md template section for Python

## Python Linter (learn-ops-api)
### Configuration
Disabled rules and what each would flag:
Good names allowed:
What pylint-django likely adds:
### First warning fixed
File and line:
Rule and category:
Fix:

---

## Repo structure paths

- ~/workspace/lms/learn-ops-client
- ~/workspace/lms/learn-ops-api
- ~/workspace/lms/learn-ops-infrastructure

## Output files

- contribute-notes.md in learn-ops-infrastructure (manual exercise output, already written by student)
- contribute-ai.md in learn-ops-infrastructure (AI exercise output, Claude must create this)

## Git commits done in manual exercise

1. git add contribute-notes.md in learn-ops-infrastructure, commit message: "add linting notes for code conventions exercise"
2. One ESLint fix committed to learn-ops-client, commit message: "fix eslint warning: [rule name]"
3. One pylint fix committed to learn-ops-api, commit message: "fix pylint warning: [rule name]"