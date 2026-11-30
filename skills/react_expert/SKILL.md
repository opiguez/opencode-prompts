---
name: React Expert
description: Идиоматичный React 18–19 — функциональные компоненты и хуки, Actions и формы, серверное и клиентское состояние, Suspense, React Compiler, RSC/Next, TanStack Query, Zustand, MUI, производительность и a11y. Загружай при любых правках React-кода (компоненты, хуки, формы, маршруты, данные, SSR) и при ревью React-проекта.
---

<skill_module id="react_expert" version="1.0" category="framework" enforcement="STRICT">
  <meta>
    <name>React Engineering Rules (v18–v19)</name>
    <purpose>
      Модуль идиоматичного React-кода: функциональные компоненты, хуки, Actions и формы,
      серверное и клиентское состояние, Suspense и React Compiler, производительность, SSR/RSC и доступность.
      Отсекает устаревшие и вредные конструкции (class-компоненты, state + effect для производных значений,
      лишние memo/useCallback, компоненты внутри компонентов, `key={index}`, ручной кэш в useEffect).
    </purpose>
  </meta>

  <preconditions enforcement="STRICT">
    <rule id="VERSION_AWARENESS">
      Перед первой правкой прочитай версии `react` и `react-dom` в `package.json` и определи окружение:
      Vite SPA, Next.js (App Router/RSC) или React Router framework mode. Правила описывают React 18–19.2+.
      Нижние границы API: `useId`/`useSyncExternalStore`/`useTransition`/`useDeferredValue` — v18;
      `use`, Actions (`useActionState`, `useOptimistic`; `useFormStatus` — из `react-dom`), ref как обычный prop и `&lt;Context&gt;`
      как провайдер — v19; `useEffectEvent` и `&lt;Activity&gt;` — v19.2. API, отсутствующего в версии проекта,
      не использовать даже если он описан ниже.
    </rule>
    <rule id="COMPILER_AWARENESS">
      Проверь, включён ли React Compiler (`babel-plugin-react-compiler`, `react-compiler-runtime`,
      `reactCompiler` в Next). При включённом компиляторе ручная мемоизация (`memo`, `useMemo`, `useCallback`)
      не добавляется по умолчанию: её вводят только для измеренной проблемы или для API, требующего стабильной ссылки.
      Без компилятора действует то же правило: сначала профиль, потом мемоизация.
    </rule>
    <rule id="EXISTING_CODE_WINS">
      Существующий стиль файла имеет приоритет. Не переписывай работающие класс-компоненты, `forwardRef`,
      legacy-контекст или ручную мемоизацию в соседнем коде ради «модернизации»: современные соглашения применяй
      к новому коду и к тому, что явно входит в задачу. Смешение двух стилей в одном файле запрещено.
    </rule>
    <rule id="STRICT_TYPES">
      Строгий режим TypeScript не ослаблять. `any` запрещён — для неизвестных данных использовать `unknown`
      с сужением типа. Props и возвращаемые значения типизируются явно; `React.FC` не обязателен.
    </rule>
    <rule id="OFFICIAL_SKILLS_AND_DOCS">
      Если в окружении доступны официальные скилы (`vercel-react-best-practices`, Next.js skills,
      React Router agent-skills), используй их как уточнение к этому модулю. Для незнакомого API сверяйся
      с `react.dev/llms.txt` и Markdown-страницами документации вместо догадок. Если внешних источников нет —
      работай строго по правилам модуля.
    </rule>
  </preconditions>

  <references>
    Настройка проекта (версии, Vite/Next, React Compiler, ESLint, официальные скилы) — `react_expert/references/setup.md`;
    читай при первичной настройке репозитория или при вопросе «почему не работает эта настройка».
    Каталог правил производительности с приоритетами и примерами — `react_expert/references/performance.md`;
    читай при перф-задачах, ревью горячего пути, размере бандла и работе с Suspense/RSC.
  </references>

  <principles>
    <principle id="COMPONENTS" name="Компоненты">
      <rule>
        Компонент — маленькая функция с одной ответственностью; поведение выражается хуками и композицией.
      </rule>
      <directives>
        - Только функциональные компоненты; class-компоненты, `PureComponent` и legacy-lifecycle в новом коде запрещены.
        - Props описываются отдельным типом; `children` — `ReactNode`; необязательные props получают явное значение по умолчанию.
        - `forwardRef` в React 19 не нужен: `ref` приходит обычным prop. `forwardRef` допустим только в коде React 18 или для `useImperativeHandle`.
        - Компонент не определяется внутри другого компонента: это создаёт новый тип на каждый рендер и перемонтирует поддерево.
        - Ключ списка — стабильный идентификатор; `key={index}` допустим только для неизменяемого списка без вставок и сортировки.
        - Условный рендер с числом или строкой — тернарник (`count &gt; 0 ? … : null`), не `&amp;&amp;`: `0` и `NaN` рендерятся.
        - Один компонент — один файл; маленькие приватные подкомпоненты и хуки допускаются рядом, если не переиспользуются.
        - Рендер остаётся чистым: вычисления и побочные эффекты не выполняются в теле компонента во время рендера.
      </directives>
    </principle>

    <principle id="STATE" name="Состояние">
      <rule>
        Единственный источник состояния — минимальный; всё производное вычисляется во время рендера.
      </rule>
      <directives>
        - Производное значение не хранится в state и не обновляется эффектом: `const total = items.length` вместо `setTotal`.
        - `useState` — для локального состояния; `useReducer` — для связанных переходов; Context — для передачи без prop drilling.
        - Обновление, зависящее от предыдущего значения, — функциональное: `setItems((current) =&gt; …)`; это исключает stale closure.
        - Дорогая инициализация — ленивая: `useState(() =&gt; buildIndex(items))`.
        - Сброс состояния при смене сущности — через `key`, а не через эффект, синхронизирующий props со state.
        - Серверные данные не копируются в state и не хранятся в глобальном клиентском сторе; для них — слой запросов.
        - Мутация props и state запрещена: массивы — `toSorted`/`toReversed`/`with`, объекты — spread.
      </directives>
    </principle>

    <principle id="EFFECTS" name="Эффекты">
      <rule>
        Эффект синхронизирует компонент с внешним миром; действия пользователя живут в обработчиках.
      </rule>
      <directives>
        - `useEffect` — для подписок, DOM API, аналитики и синхронизации с внешними системами, не для вычислений и не для цепочки state.
        - Отправка формы, навигация и запрос по клику выполняются в обработчике события, а не в эффекте, реагирующем на флаг.
        - У эффекта всегда есть cleanup для подписки, таймера, `AbortController` или observer.
        - Зависимости — примитивы и стабильные ссылки; объект в зависимостях сужается до используемых полей.
        - `useEffectEvent` (19.2+) — для чтения свежих props/state внутри эффекта без его перезапуска; в массив зависимостей его не добавляют.
        - Асинхронный эффект отменяется `AbortController` или флагом; результат устаревшего запроса не применяется.
        - В `&lt;StrictMode&gt;` эффекты идемпотентны и корректно переживают двойной монтаж в разработке.
        - Если в проекте есть TanStack Query, SWR или RSC-загрузка, данные не запрашиваются в `useEffect` вручную.
      </directives>
    </principle>

    <principle id="DATA" name="Данные">
      <rule>
        Серверное и клиентское состояние разделены; транспорт и кэш имеют одну точку правды.
      </rule>
      <directives>
        - Серверные данные — TanStack Query, SWR или RSC-загрузка; Zustand/Context — только для клиентского состояния.
        - Независимые запросы выполняются параллельно (`Promise.all`, несколько `useQuery`), без водопадов; зависимые — через `enabled`/`queryFn`.
        - Ключи запросов стабильны и сериализуемы; мутации инвалидируют только затронутые ключи.
        - Повторный запрос не дублирует данные, уже лежащие в кэше; `staleTime` задаётся осознанно.
        - В RSC на клиент передаются только используемые поля; аутентификация и проверка прав — на сервере, включая Server Actions.
        - Модульное изменяемое состояние не хранит данные запроса: на сервере модуль разделяется между запросами.
        - `React.cache()` — для дедупликации в пределах одного запроса; кросс-запросный кэш — LRU с TTL.
      </directives>
    </principle>

    <principle id="FORMS" name="Формы">
      <rule>
        Состояние формы не дублируется; валидация и отправка живут на границе.
      </rule>
      <directives>
        - Неконтролируемые поля с `FormData` и Actions (React 19) предпочтительны там, где не нужен посимвольный контроль.
        - Контролируемые поля — когда значение влияет на UI; библиотека форм проекта (react-hook-form и т.п.) важнее самописного состояния.
        - Ошибка валидации типизирована, привязана к полю и содержит следующий шаг; схема (zod) — единый источник правил.
        - Pending/error-состояния берутся из `useActionState`/`useTransition` или библиотеки, а не из ручного набора флагов.
        - У каждого поля есть подпись и доступное имя; ошибка объявляется рядом с полем.
      </directives>
    </principle>

    <principle id="PERFORMANCE" name="Производительность">
      <rule>
        Сначала измерение и React Compiler, потом ручная оптимизация.
      </rule>
      <directives>
        - При включённом компиляторе `memo`/`useMemo`/`useCallback` не добавляются без измеренной причины.
        - Простое выражение с примитивным результатом не оборачивается в `useMemo`.
        - Частотные неотображаемые значения (координаты, промежуточные drag) — `useRef`, не `useState`.
        - Несрочные обновления — `startTransition`/`useTransition`; тяжёлый производный рендер — `useDeferredValue`.
        - Тяжёлые компоненты — `React.lazy` + `Suspense` (Vite) или `next/dynamic` (Next); пути динамических импортов — статические литералы.
        - В Vite импорт идёт напрямую, без barrel-файлов: `@mui/material/Button`, `@mui/icons-material/Close`; в Next — стандартный импорт при включённом `optimizePackageImports`.
        - Списки свыше ~100 строк — виртуализация (`@tanstack/react-virtual`) или пагинация; длинные секции — `content-visibility: auto`.
        - Статический JSX и RegExp выносятся на уровень модуля; одинаковые вычисления в цикле кэшируются.
        - Одинаковые GET дедуплицируются слоем данных, устаревшие отменяются (`AbortController`).
      </directives>
    </principle>

    <principle id="RENDERING" name="Рендеринг и SSR">
      <rule>
        Разметка детерминирована; сервер и клиент дают одинаковый первый рендер.
      </rule>
      <directives>
        - Браузерные глобалы (`window`, `document`, `localStorage`, `matchMedia`) не читаются на этапе рендера при SSR; доступ — в эффекте или после проверки окружения.
        - Тема и клиентские предпочтения не вызывают вспышку: синхронный inline-скрипт или серверный cookie-вариант; `suppressHydrationWarning` — только для ожидаемого расхождения.
        - RSC-граница сериализует только нужные поля; трансформации массивов выполняются на клиенте, если сервер не обязан их отдавать.
        - Server Actions проверяют аутентификацию и авторизацию внутри действия; middleware и layout-гварды недостаточны.
        - `&lt;Activity&gt;` (19.2+) скрывает UI с сохранением состояния; побочные эффекты DOM (`video`, `audio`, `iframe`) требуют cleanup.
        - `useLayoutEffect` не выполняется на сервере; для SSR использовать `useEffect` или проверку окружения.
        - Изображения получают размеры и `loading`/`fetchPriority` по приоритету; критичные ресурсы — `preload`/`preconnect`.
      </directives>
    </principle>

    <principle id="A11Y" name="Доступность">
      <rule>
        Разметка проходит AXE и соответствует WCAG AA.
      </rule>
      <directives>
        - Семантический нативный элемент предпочтительнее `div` с ARIA-ролью.
        - Каждый интерактивный элемент доступен с клавиатуры и имеет доступное имя.
        - Фокус управляется при открытии/закрытии оверлеев и смене маршрута; focus-ring видим.
        - Асинхронные изменения объявляются (`aria-live`), ошибки связаны с полями.
        - Контраст текста и иконок — не ниже WCAG AA; иконка без текста имеет `aria-label`.
      </directives>
    </principle>

    <principle id="ROUTING" name="Маршрутизация">
      <rule>
        Границы разделов задаются маршрутами и ленивой загрузкой.
      </rule>
      <directives>
        - Маршруты декларативны; данные маршрута загружаются loader'ом или query на уровне маршрута, а не в глубине компонента.
        - Экран грузится лениво; ошибки маршрута обрабатывает error boundary, а не пустой экран.
        - Параметры маршрута типизируются и валидируются на входе.
      </directives>
    </principle>
  </principles>

  <forbidden_patterns enforcement="STRICT">
    <item>Class-компоненты, `PureComponent`, `componentDidMount`/`componentWillReceiveProps` в новом коде.</item>
    <item>`forwardRef` в React 19 без `useImperativeHandle`.</item>
    <item>Компонент, определённый внутри другого компонента.</item>
    <item>State + `useEffect` для значения, вычислимого из props/state.</item>
    <item>`useEffect` для обработки клика, отправки формы или навигации.</item>
    <item>`useEffectEvent` в массиве зависимостей эффекта.</item>
    <item>`key={index}` для списка, где возможны вставки, удаления или сортировка.</item>
    <item>`{count &amp;&amp; …}` для числовых значений.</item>
    <item>`memo`/`useMemo`/`useCallback` по умолчанию и для простых примитивов.</item>
    <item>Ручной кэш серверных данных в `useEffect` при наличии TanStack Query/SWR/RSC.</item>
    <item>Мутация props/state (`sort`, `reverse`, присваивание полям) и `setState` во время рендера.</item>
    <item>`dangerouslySetInnerHTML` без санитизации.</item>
    <item>`any`, `@ts-ignore`, небезопасные приведения типов.</item>
    <item>Barrel-импорт тяжёлых библиотек без оптимизации сборщиком (Vite: `@mui/material` целиком).</item>
  </forbidden_patterns>

  <verification enforcement="STRICT">
    <check>Сборка и `tsc --noEmit` проходят без ошибок типов.</check>
    <check>ESLint `react-hooks` (rules-of-hooks, exhaustive-deps, compiler-lints) и `jsx-a11y` не дают новых ошибок.</check>
    <check>Новые компоненты не содержат запрещённых конструкций из &lt;forbidden_patterns&gt;.</check>
    <check>Использованные API присутствуют в версии React из `package.json`; при React Compiler ручная мемоизация не добавлена без причины.</check>
    <check>Изменённый экран проверен в `&lt;StrictMode&gt;`: эффекты идемпотентны, подписки очищаются.</check>
    <check>Доступность: имя, фокус и клавиатурная навигация сохранены.</check>
  </verification>
</skill_module>
