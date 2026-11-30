# React: настройка окружения

Справочник к модулю `react_expert`. Содержит только то, что зависит от проекта и версии фреймворка; сами правила кодирования — в `../SKILL.md` (нативный скил) и `../../react_expert.xml` (профиль `system`).

## Версия фреймворка

Модуль описывает React 18–19.2+. Нижние границы API:

| API | Минимальная версия |
| :--- | :--- |
| `useId`, `useSyncExternalStore`, `useTransition`, `useDeferredValue` | 18 |
| Автоматический батчинг и concurrent rendering | 18 |
| `use`, Actions (`useActionState`, `useOptimistic`), `ref` как обычный prop, `&lt;Context&gt;` как провайдер | 19 |
| `useFormStatus` (`react-dom`) | 19 |
| `useEffectEvent` | 19.2 |
| `&lt;Activity&gt;` | 19.2 |
| `&lt;ViewTransition&gt;` | экспериментальный API, сверять release notes |
| React Compiler | отдельный пакет `babel-plugin-react-compiler` 1.0+; для React 18 — `react-compiler-runtime` |

Источник истины — `package.json` (`react`, `react-dom`, `@types/react`, `@types/react-dom`) и конфиг сборщика. API, отсутствующего в версии проекта, не использовать.

## Окружение

| Признак | Что учитывать |
| :--- | :--- |
| Vite + `react` | SPA, `React.lazy` + `Suspense`, `import.meta.env`, без RSC |
| Next.js App Router | RSC, Server Actions, `next/dynamic`, `next/script`, `after()`, `optimizePackageImports` |
| React Router framework mode | loaders/actions, data APIs `react-router`, официальный скил `react-router-framework-mode` |
| React Router library mode | `<BrowserRouter>`, ленивые маршруты через `React.lazy` |
| SSR без фреймворка | `hydrateRoot`, `renderToPipeableStream`, передача данных без повторного запроса |

В монорепозитории версия и окружение определяются по `package.json` ближайшего пакета, который входит в задачу.

## React Compiler

- Next.js: `reactCompiler: true` в `next.config`.
- Vite: `babel-plugin-react-compiler` в конфиге Babel или плагина React; для React 18 — `react-compiler-runtime`.
- Проверка: `eslint-plugin-react-hooks` с `recommended-latest` включает правила компилятора; ошибки `purity`, `immutability`, `set-state-in-render`, `static-components` — блокирующие.
- При включённом компиляторе `memo`/`useMemo`/`useCallback` не добавляются без измеренной причины. Директивы `"use memo"` и `"use no memo"` применяются точечно, а не как способ обойти ошибку.

## ESLint и TypeScript

```jsonc
{
  "extends": [
    "plugin:react-hooks/recommended-latest",
    "plugin:jsx-a11y/recommended"
  ]
}
```

- `eslint-plugin-react-hooks` — `rules-of-hooks`, `exhaustive-deps`, `purity`, `immutability`, `set-state-in-effect`, `set-state-in-render`, `static-components`, `preserve-manual-memoization`.
- `eslint-plugin-jsx-a11y` — доступность на уровне разметки.
- TypeScript: `strict: true`; `@types/react` и `@types/react-dom` соответствуют версии React; `noUncheckedIndexedAccess` — по возможности.

## Вызов скила

- Автоматически: модель сопоставляет задачу с `description` и загружает скил инструментом `skill`.
- Принудительно: упомянуть `@react_expert` в промпте.
- Только вручную: добавить в frontmatter `metadata: { opencode/autoinvoke: false }` — скил исчезнет из авто-списка, но останется доступен по ID.
- Всегда в контексте: подключить `{file:.../skills/react_expert.xml}` в `system` агента.

## Официальные источники и скилы

- `vercel-labs/agent-skills` → `react-best-practices` (MIT, © Vercel): 70 правил производительности React/Next. Установка: `npx skills add vercel-labs/agent-skills --skill react-best-practices`.
- `vercel/next.js` → `next-dev-loop`, `next-bundle-optimizer`, `next-cache-components-*`, `next-partial-prefetching-*` — официальные Next.js-скилы; подключать только в Next-проекте.
- `remix-run/agent-skills` → `react-router-framework-mode` — официальный скил React Router; подключать только в framework mode.
- `react.dev/llms.txt` — индекс документации в Markdown; страницы `react.dev/reference/react/*.md` и `react.dev/reference/react-dom/*.md` — версионные API.
- `react-devtools-cdt-mcp` — экспериментальные React DevTools для агентов через Chrome DevTools MCP; только dev-сборка и только для отладки.

Модуль не дублирует официальные скилы: он задаёт рамки в существующем коде, а официальные источники дают полный каталог правил и версионную документацию.

## React DevTools MCP (опционально)

`react-devtools-cdt-mcp` — не MCP-сервер, а браузерная библиотека. MCP-сервер один — Chrome DevTools MCP с включёнными сторонними инструментами.

1. `npm install --save-dev react-devtools-cdt-mcp`.
2. Импортировать `react-devtools-cdt-mcp/register` первой строкой клиентского entry-файла, до `react-dom`.
3. Подключить Chrome DevTools MCP и включить сторонние инструменты.
4. Агент получает инструменты `react_find_components`, `react_get_component_by_uid`, `react_get_component_by_dom_element`, `react_start_profiling`, `react_get_commit_report` и другие.

Библиотека замедляет приложение и работает только в development; в production-сборку не попадает. UID компонентов не переживают перезагрузку страницы.

## Смежные официальные ресурсы

- `npx @next/codemod@canary agents-md` — версионно-совместимая документация Next.js для агентов.
- `react.dev/learn/you-might-not-need-an-effect` — первоисточник правил о производном состоянии и эффектах.
- `react.dev/reference/rules` — правила чистоты компонентов и хуков.
- `react.dev/reference/eslint-plugin-react-hooks` — актуальный набор линтов и их назначение.
