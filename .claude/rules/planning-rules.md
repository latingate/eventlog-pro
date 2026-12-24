# Planning Rules

Owner: Gal Sarig ~ Last updated: 15/08/2026

## Purpose

- Define how plans are created, reviewed, and executed in this repository.

## Plan Location and Lifecycle

- Treat `.claude/plans/` at the repository root as the source of truth for plans.
- For any plan-related request, fir3st read existing `.claude/plans/*.md` plans, even when no specific plan file is
  referenced.
- Save every new or updated implementation plan as a Markdown file in `.claude/plans/`.
- If `.claude/plans/` does not exist, create it before writing plan files.

## File Naming

- Use this filename format for new plans: `001-YYYY-MM-DD-<topic>.md`.
- Use sequential numeric prefixes: `001`, `002`, `003`, and so on.

## Collaboration Rules

- Ask all plan questions directly in the plan file.
- Make questions easy to respond to, and include a recommended answer when possible.
- After answers are provided, update the plan accordingly.
- Request approval before executing the plan.
- Whenever a plan file is named in a reply (created, updated, or referenced), write it as a Markdown link to a
  `file:///` URL with the absolute path in forward slashes, and the file name as the link text, e.g.
  `[077-2026-10-10-logo-env-variables.md](file:///C:/Users/<user>/PycharmProjects/DjangoTest4/.plan/077-2026-10-10-logo-env-variables.md)`.
  The PyCharm terminal does not detect plain file paths (relative or absolute, with or without `:1`) as links;
  `file:///` links are clickable. Do not wrap the link in backticks or bold. (This applies to replies only; plan
  content itself keeps repository-relative paths.)
    - On macOS (PyCharm terminal) a Markdown link is not clickable - write the bare `file:///` URL on its own instead,
      e.g. `file:///Users/<user>/PycharmProjects/Django_project_4/.plan/077-2026-10-10-logo-env-variables.md`
      (Cmd+click opens it). Not in backticks or bold, and not inside a Markdown link. The Windows format above is
      unchanged.

## Content Rules

- Use repository-relative paths in plan content.
- Do not use machine-specific absolute paths.

## Required Plan Metadata

- Include these fields near the top of each plan:
    - `Status:` `draft|active|done|superseded`
    - `Owner:`
    - `Last updated:` `YYYY-MM-DD`

## Required Plan Sections

- Every plan must include:
    - `Goal`
    - `Scope`
    - `Assumptions`
    - `Open Questions`
    - `Steps`
    - `Validation`
    - `Risks`
    - `Rollout Order`
    - `Rollback`

### Open Questions section

- After the header `## Open Questions` and in the same line add the number of questions in parentheses, e.g.,
  `## Open Questions (3)`.
- Use this format for questions:
    - `**Question #<question-number>:** <question>` - if question is not an open question and have multiple answers to
      choose from, put every
      answer in a separate line, starting with a number in this format `1. <answer>`  `2. <answer>` and the user can
      simply reply with that number. You can only add another answer such as "Other. Enter your own answer or follow up
      question."
    - `Recommendation: <recommendation>`
    - `Answer: <answer>` - this should be placed in the last line of each open question, if there is no answer yet – put
      one space instead of <answer>, do not put `_pending_` or any other text or symbol instead
    - Do not use empty lines inside a question (between its question, answers, recommendation and answer lines).
    - Separate consecutive questions with exactly one empty line (after one question's `Answer:` line, before the
      next `**Question #…**` line).

## Supersession Rule

- If a plan is replaced, mark the old plan `Status: superseded` and add a link to the replacing plan.

## After Implementation

- This section applies to **every** finished change: an implemented plan, a new or changed feature, or any other change
  (bug fix, refactor, small edit), with or without a plan file.
- If the change requires `migrate` and/or `collectstatic`, the CLI reply that reports it as done must say so explicitly,
  in a clearly visible place (not buried in the text). The deploy runs neither of them: `start.sh` only starts Gunicorn.
- **`migrate` required** - the change adds or alters a migration. State:
    - the migration name(s) and the exact command, with the app label: `python manage.py migrate <app>`;
    - whether it was already applied, and to which database (running locally uses the external Railway DB, i.e. the live
      data);
    - whether it must run before or after the deploy.
- **`collectstatic` required** - the change adds or alters a static file (CSS, JS, images, fonts under an app's `static`
  folder). State:
    - the changed static files and the command, run from the repository root:
      `python -m poetry.utils.collectstatic_ignore`;
    - that static files are served from Backblaze, so the live site keeps the old file until the command is run, and a
      `?v=` bump alone is not enough;
    - if a changed file matches `IGNORE_PATTERNS` in `poetry/utils/collectstatic_ignore.py` (e.g. `poetry/fonts/*`,
      `vendor/*`), that the script skips it and it must be uploaded another way.
- If both are required, list both, in the order they should be run.

## Environment Variables

- Start the name of every new env variable with the name of the app it belongs to, in capitals, e.g.
  `JOB_BOARD_NOTIFY_EMAILS` for the `job_board` app. If it is shared by several apps or by the whole project, start it
  with the project name instead, e.g. `PEL_AUTOMATION_REDIS_URL`. Existing variables keep their names.
- If a plan introduces new env variables (or changes the meaning of existing ones), the plan must say so explicitly:
  add an `## Environment Variables` section to the plan that lists each variable, its purpose, its default, and
  whether it is required in dev / prod. The feature doc (see `features-rules.md`) must carry the same list.
- When implementing such a plan, add every new variable to both the root `../../.env` and the sample env file (e.g.
  `.env.example` / `.env.sample`) if one exists. Put a commented line describing the variable directly above it:
  ```
  # Max number of AI pictures generated per poem (integer, default 3)
  POETRY_MAX_AI_PICTURES=3
  ```
  Never commit `../../.env` itself (see `versioning-rules.md`); only the sample file is tracked.
- In the CLI reply that reports the implementation as done, emphasize the new env variables: list each one with its
  description, state that it was added to `.env` (and the sample file), and remind that it must also be set on the
  Railway service (s) (web, worker, beat as applicable) before deploying, otherwise the feature will fall back to its
  default or fail at startup.
