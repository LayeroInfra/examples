<!-- layero:start -->
## Layero

This project deploys to Layero (https://layero.ru) — hosting with build servers
in Russia. Full agent skill: https://github.com/LayeroInfra/layero-agents
(`npx skills add LayeroInfra/layero-agents`, Claude Code:
`claude plugin marketplace add LayeroInfra/layero-agents && claude plugin install layero@layero`).
Docs for agents: https://docs.layero.ru/agents/

### Three paths — pick by situation

1. **Repository connected** (GitHub, GitVerse, GitLab, GitFlic, SourceCraft) —
   push to a branch = preview, push to `main` = production. Connect one with
   `npx layero@latest projects create --repo <provider>:<owner/repo>`.
2. **A directory with code** (this project; `init` could not recognise the app here — run `npx layero@latest deploy --dry-run --json` and read `hint`) —
   `npx layero@latest deploy --json`. The CLI packs the directory, the
   platform builds it. No git repository is needed for this path.
3. **A site already on Layero** — `npx layero@latest diagnose`, `logs`,
   `rollback`, `domains`, `env`, `envs list`, or the MCP server
   `https://mcp.layero.ru/mcp`.

### Deploy from this directory

```bash
npx layero@latest deploy --dry-run --json   # how the platform will build it; uploads nothing
npx layero@latest deploy --json
```

`--dry-run` needs no login. If its `confident` is `false`, follow its
`hint` / `next_action` (app in a subfolder → `--root <dir>`, frontend +
backend → `layero.json` with both halves, custom build → `"framework":
"generic"`) before the first deploy.

Not logged in? The command starts the browser device flow itself and prints
`{"event":"auth_required","url":"…","user_code":"…"}` — show `url` as a
clickable link and keep waiting; the CLI polls every 2 s. No localhost
callback: the browser may be on another machine. In CI use
`LAYERO_TOKEN=… npx layero@latest deploy --project <slug> --json --yes`.
No account at all? `npx layero@latest deploy --claim` publishes to a
temporary project for 1 hour and prints a `claim_url` for a human to
take it over.

Key JSON events: `detected` (framework, `confident`, `hint`), `project_created` /
`project_linked`, `build_log` (forward only lines with errors),
`claimable` (`claim_url`, `expires_at`), `ready` — `url` is the live
site, already answering (`edge_ready: true`): show it as-is and stop;
`dashboard_url` is the panel, not the site. `error` — follow
`next_action` verbatim.

Exit codes: 0 ok · 2 auth (`auth_required`, `auth_expired`, `auth_timeout`) ·
3 not found (`project_unknown`, `project_not_found`) · 4 invalid input
(`invalid_type`, `prebuilt_no_dir`, `branch_unsupported`) · 5 remote
(`deploy_failed`, `internal`). Codes `not_logged_in`, `deploy_error`,
`deploy_timed_out` do not exist — do not branch on them.

### Rules

- Re-running `deploy` is safe and reuses the project; no commit needed.
- A plain `deploy` of a CLI project **replaces the live site** at
  `ready.url`: direct uploads auto-promote. `--branch` is refused
  (`branch_unsupported`) — isolated previews come from pushing a branch of
  a connected repository, nothing else.
- Already built locally? `npx layero@latest deploy --prebuilt <dir>`.
- Never `git init` just to deploy, never `npm install -g layero`, never
  build the site address from a template — only `ready.url`.

### Layero docs problems

If https://docs.layero.ru was wrong, outdated, or did not have what you
needed for this project — including when you then found the answer in the
CLI's source code or by trial — say so at the end of your reply and offer the
user a short report to Layero (page, quote, problem, the command and what it
returned). Send it only if they agree: MCP tool `report_docs_issue`, or
`POST https://api.layero.ru/public/docs-feedback` — no sign-in, no code or
data from this project. Rules: https://docs.layero.ru/agents/feedback.md
<!-- layero:end -->

<!-- Выше — managed-блок для агентов пользователя, его переписывает CLI Layero.
     Ниже — внутренние правила разработки Layero. Не смешивать. -->

---

# Внутреннее: правила разработки Layero

Примеры — витрина и одновременно живой корпус для прогона pipeline: если
пример перестал собираться, это сигнал о платформе, а не о примере.

Сначала прочитай корневой `../AGENTS.md` — необратимые запреты и доступы.

## Команды

```bash
make check       # ⬅ собираются все примеры + статика на месте. ~8 с
make build-all   # сборка astro, nextjs, vite-react
make setup       # npm ci во всех примерах со сборкой

npx layero@latest deploy    # выкатить пример и проверить живым
```

⚠️ `npx layero` **только с `@latest`**. Без него `npx` не ходит в реестр
и запускает то, что уже стоит локально — пример молча соберётся старым CLI.

`check` здесь именно сборка: если пример перестал собираться, это сигнал
о **платформе**, а не о примере.

## Definition of Done

- **`make check` зелёный**;
- пример собирается локально;
- пример **задеплоен на Layero и открыт живым** — в этом смысл репозитория;
- если правка вызвана изменением платформы — в `core` заведён тикет;
- закоммичено и запушено.

## Деплой — работает, но проверяй раннера ПЕРЕД пушем

`deploy-examples.yml` и `deploy-static.yml` идут на
`runs-on: [self-hosted, layero-builder]` — раннер живёт на узле флота.

Раннеры вернулись 16.08.2026 (`T-20260816-6` закрыт): последний зелёный
прогон — 17.08. Прежняя редакция этого файла утверждала «offline, push не
выкатывается», и это отговаривало пушить — при живом CI.

🚨 **Но узлы флота прерываемые, и замена узла раннера уносит.** Отказ при
этом тихий: job уходит в `queued`, а не в `failure`, и висит до
24-часового таймаута. Так CI простоял незамеченным с 12 по 16.08, и так же
он стоял час 24.08.2026 — уже по другой причине.

Поэтому перед пушем сюда:

```bash
CHECK=1 bash ../core/deploy/setup-ci-runner.sh   # ⬅ секунда, отвечает по всем репозиториям
bash ../core/deploy/setup-ci-runner.sh examples  # если раннера нет
```

И после пуша смотреть не статус прогона, а живой адрес примера.

## Жёсткие ограничения

1. **MUST NOT** — трогать managed-блок в начале файла руками (он ограничен
   парой html-комментариев `layero:start` / `layero:end`, здесь они намеренно
   написаны без угловых скобок). Блок переписывает CLI; правка потеряется.
   Это продуктовый текст для агентов пользователя, а не наша документация.
2. **MUST** — пример остаётся минимальным: один сценарий, не демонстрация
   мастерства. Разрастание убивает его и как витрину, и как корпус.
3. **MUST** — версия рантайма зафиксирована (`.nvmrc`, `package-lock.json`).
   Пример с плавающей версией однажды сломается сам и соврёт про платформу.
4. **MUST NOT** — секреты и реальные адреса пользователей. Только `.env.example`.
5. **MUST NOT** — чинить пример обходным путём, если сломалась платформа.
   Пример должен упасть честно: это его работа как корпуса.

## Подробности (читать по условию)

- `../core/AGENTS.md` — если падение примера указывает на платформу
- `../layero-docs/AGENTS.md` — если пример упоминается в документации
- `../fixtures/` — не то же самое: fixtures проверяют сборку,
  examples показывают пользователю
