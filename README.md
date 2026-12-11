# Layero Examples

[![Deploy examples](https://github.com/LayeroInfra/examples/actions/workflows/deploy-examples.yml/badge.svg)](https://github.com/LayeroInfra/examples/actions/workflows/deploy-examples.yml)

> **Layero** — российская платформа хостинга и деплоя сайтов и приложений.
> Деплой одной командой `npx layero@latest deploy`, серверы в России,
> **Next.js / Vite / Astro / SvelteKit / Nuxt**, бэкенды на **Node.js и Python**
> и **свой Dockerfile** на любом языке. Приложение засыпает при простое или
> работает без перерывов в режиме **«Всегда включено»** — для ботов и воркеров.
> Деплой прямо из AI-агентов (**Cursor, Claude Code**).

🌐 **Сайт:** <https://layero.ru>  ·  📚 **Документация:** <https://docs.layero.ru>  ·  📦 **npm:** <https://www.npmjs.com/package/layero>  ·  🧩 **Плагин для Claude Code:** <https://github.com/LayeroInfra/layero-agents>

Готовые минимальные примеры — клонируй, зайди в папку и задеплой одной командой.

| Пример | Стек | Папка | Живой сайт |
|---|---|---|---|
| Vite + React | SPA | [`vite-react/`](./vite-react) | [vite-react-example.layero.app](https://vite-react-example.layero.app/) |
| Next.js | SSR / App Router | [`nextjs/`](./nextjs) | [nextjs-example-4672fd.layero.app](https://nextjs-example-4672fd.layero.app/) |
| Astro | статика | [`astro/`](./astro) | [astro-example.layero.app](https://astro-example.layero.app/) |
| Plain HTML | статика без сборки | [`static-html/`](./static-html) | [static-html-example.layero.app](https://static-html-example.layero.app/) |
| **Полка** — файлы | Vite + React, **Layero Storage** | [`storage-shelf/`](./storage-shelf) | [storage-shelf.layero.app](https://storage-shelf.layero.app/) |
| **Большая игра** — квиз | HTML без сборки, **Layero Data API** | [`quiz-bigshow/`](./quiz-bigshow) | [quiz-bigshow.layero.app](https://quiz-bigshow.layero.app/) |
| **Layero Uptime** — монитор сайтов | Go, свой Dockerfile, Postgres, **«Всегда включено»** | [отдельный репозиторий](https://github.com/LayeroInfra/layero-uptime) | [uptime.layero.app](https://uptime.layero.app/) |
| **Layero Inbox** — обратная связь и заявки | Postgres, **Data API**, вход, файлы | [отдельный репозиторий](https://github.com/LayeroInfra/layero-inbox) | [inbox.layero.app](https://inbox.layero.app/) |

Все сайты выше — не скриншоты и не макеты: они собираются и публикуются из
этого репозитория, нашим же
[GitHub Action](https://github.com/LayeroInfra/deploy-action).

Первые четыре — минимальные заготовки: один файл, одна страница, взять и
начать. **Полка** стоит особняком: это работающее приложение с базой,
входом и файлами. Она показывает не «как задеплоить», а «как на этом жить».

**Большая игра** — квиз «темы × номиналы»: ведущий открывает клетку, участники
видят вопрос одновременно, счёт считает база. Бэкенда нет вовсе — только
функции в базе и один `index.html`. Она отвечает на вопрос, который задают
чаще всего: можно ли на Data API сделать что-то живое, а не карточки товаров.

**Layero Uptime** — противоположный случай: процесс на Go, который работает
без посетителей. Раз в минуту проверяет адреса и пишет в Телеграм, когда сайт
падает. Показывает, зачем нужен режим «Всегда включено» и как задеплоить
свой Dockerfile. Разбор по шагам — в
[документации](https://docs.layero.ru/runtime/example-uptime).

## Деплой любого примера

```bash
cd vite-react        # или nextjs / astro / static-html / storage-shelf
npx layero@latest deploy
```

В первый раз CLI попросит войти (кодом из письма или через Яндекс ID — аккаунт
создаётся автоматически), после чего напечатает публичный адрес вида
`<проект>.layero.app`. Берите его из вывода как есть, а не собирайте по шаблону.
Git и заранее настроенный CI не нужны — `npx layero@latest deploy` упаковывает
локальную папку и собирает проект на стороне платформы.

Подробнее про CLI и деплой из AI-агентов: <https://docs.layero.ru>.

## Деплой из GitHub Actions

Так же, как публикуются примеры в этом репозитории:

```yaml
- uses: LayeroInfra/deploy-action@v1
  with:
    token: ${{ secrets.LAYERO_TOKEN }}
    prod: true
```

Токен создаётся на [app.layero.ru/settings/cli](https://app.layero.ru/settings/cli)
и кладётся в секреты репозитория. Он бессрочный — в отличие от обычной сессии
входа не протухает через неделю.

Полное описание параметров — в [README самого Action](https://github.com/LayeroInfra/deploy-action).

---

> ℹ️ Не путать с `layero.com` (магазин WordPress-тем — другая компания).
> Эта платформа — **layero.ru**.
