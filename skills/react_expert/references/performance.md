# React: правила производительности

Адаптировано из официального `vercel-labs/agent-skills` → `skills/react-best-practices` (MIT, © Vercel, автор правил @shuding). Каталог сокращён до правил, применимых к React 18–19 в Vite SPA, Next.js и React Router; полный набор с примерами — в официальном скиле `vercel-react-best-practices`.

Справочник к модулю `react_expert`. Базовые правила кодирования — в `../SKILL.md` и `../../react_expert.xml`; настройка версий, компилятора и линтов — в `setup.md`.

## Как применять

- Правила действуют для нового кода и для правок, входящих в задачу. Существующий стиль файла приоритетен.
- Нижние границы API: `use`/Actions/ref-as-prop — React 19, `useEffectEvent`/`&lt;Activity&gt;` — 19.2. API, отсутствующего в `package.json`, не использовать.
- Порядок разделов — порядок приоритета: водопады и размер бандла раньше микрооптимизаций.
- При включённом React Compiler ручная мемоизация не добавляется без измерения. Без компилятора действует то же правило: сначала профиль, потом `memo`/`useMemo`/`useCallback`.
- Next.js-правила (`next/dynamic`, `next/script`, `after`, RSC) применяются только при наличии Next; в Vite SPA их заменяют `React.lazy`, `Suspense`, динамический `import()` и слой запросов.
- Правка без измерения — гипотеза. Сначала React DevTools Profiler, Performance-панель или bundle-анализ, потом изменение кода.

## Приоритеты

| Приоритет | Раздел | Влияние |
| :---: | :--- | :--- |
| 1 | Водопады запросов | CRITICAL |
| 2 | Размер бандла | CRITICAL |
| 3 | Серверная производительность (RSC/Next) | HIGH |
| 4 | Клиентские данные | MEDIUM-HIGH |
| 5 | Ререндеры | MEDIUM |
| 6 | Рендеринг | MEDIUM |
| 7 | JavaScript в горячем пути | LOW-MEDIUM |
| 8 | Продвинутые паттерны | LOW |

## 1. CRITICAL: водопады запросов

### 1.1 Независимые запросы выполняются параллельно

```ts
const user = await fetchUser();
const posts = await fetchPosts();
const comments = await fetchComments();
```

Плохо: три последовательных round trip. Хорошо:

```ts
const [user, posts, comments] = await Promise.all([
  fetchUser(),
  fetchPosts(),
  fetchComments(),
]);
```

В компонентах — несколько независимых `useQuery` или один `queryFn` с `Promise.all`; не соединять независимые запросы в цепочку `then`.

### 1.2 `await` остаётся в ветке, где значение используется

```ts
async function handleRequest(userId: string, skipProcessing: boolean) {
  if (skipProcessing) return { skipped: true };
  const userData = await fetchUserData(userId);
  return processUserData(userData);
}
```

Ранний `return` до `await` убирает ожидание на ветке, которой данные не нужны.

### 1.3 Дешёвая проверка выполняется до асинхронной

```ts
if (someCondition) {
  const flag = await getFlag();
  if (flag) {
    // ...
  }
}
```

Если `someCondition` вычисляется синхронно, платить за сетевой `getFlag()` при ложном условии не нужно.

### 1.4 Частичные зависимости не сериализуются

Сначала запускаются все промисы, затем ожидаются:

```ts
const userPromise = fetchUser();
const profilePromise = userPromise.then((user) => fetchProfile(user.id));

const [user, config, profile] = await Promise.all([
  userPromise,
  fetchConfig(),
  profilePromise,
]);
```

`better-all` — допустимая альтернатива, но не обязательная зависимость: тот же результат достигается связыванием промисов.

### 1.5 Suspense делит страницу на независимые единицы

```tsx
function Page() {
  return (
    <div>
      <Sidebar />
      <Header />
      <Suspense fallback={<Skeleton />}>
        <DataDisplay />
      </Suspense>
      <Footer />
    </div>
  );
}
```

Оболочка показывается сразу, данные стримятся в свою границу. Критичные для раскладки и SEO данные выше первого экрана в Suspense не прячутся.

### 1.6 Вложенные запросы связываются внутри элемента

```ts
const chatAuthors = await Promise.all(
  chatIds.map((id) => getChat(id).then((chat) => getUser(chat.author))),
);
```

Один медленный `getChat` не блокирует авторов остальных чатов.

## 2. CRITICAL: размер бандла

### 2.1 Прямые импорты вместо barrel-файлов

Barrel (`index.ts` с реэкспортами) тянет в чанк весь модуль ради одной функции и ломает tree shaking.

```tsx
import Button from '@mui/material/Button';
import Close from '@mui/icons-material/Close';
```

В Next.js 13.5+ стандартные импорты трансформируются при включённом `optimizePackageImports`; в Vite — только прямые пути. Namespace-импорт (`import * as lib`) запрещён.

### 2.2 Тяжёлые компоненты грузятся по требованию

```tsx
const MonacoEditor = lazy(() => import('./monaco-editor'));
```

```tsx
<Suspense fallback={<EditorSkeleton />}>
  <MonacoEditor value={code} />
</Suspense>
```

Модалки, графики, карты, календари и редакторы не попадают в начальный чанк. В Next — `next/dynamic` с `ssr: false` для клиентских виджетов.

### 2.3 Пути динамических импортов статически анализируемы

```ts
const PAGE_MODULES = {
  home: () => import('./pages/home'),
  settings: () => import('./pages/settings'),
} as const;

const Page = await PAGE_MODULES[pageName]();
```

Вычисляемая строка пути заставляет сборщик включать широкий набор файлов или предупреждать о неанализируемом импорте.

### 2.4 Сторонние скрипты не блокируют гидрацию

Аналитика, логирование и трекеры загружаются после интерактивности: `next/script` со `strategy="afterInteractive"` или динамический импорт в эффекте после монтирования.

### 2.5 Предзагрузка по намерению

```tsx
function EditorButton({ onClick }: { onClick: () => void }) {
  const preload = () => void import('./monaco-editor');
  return (
    <button onMouseEnter={preload} onFocus={preload} onClick={onClick}>
      Открыть редактор
    </button>
  );
}
```

## 3. HIGH: серверная производительность (RSC/Next)

### 3.1 Server Actions аутентифицируются как API

```ts
'use server';

export async function deleteUser(userId: string) {
  const session = await verifySession();
  if (!session) throw unauthorized('Требуется вход');
  if (session.user.role !== 'admin' && session.user.id !== userId) {
    throw unauthorized('Нельзя удалить чужой профиль');
  }
  await db.user.delete({ where: { id: userId } });
}
```

Проверка живёт внутри действия: middleware и layout-гварды можно обойти прямым вызовом.

### 3.2 `React.cache()` дедуплицирует в пределах запроса

```ts
import { cache } from 'react';

export const getCurrentUser = cache(async () => {
  const session = await auth();
  if (!session?.user?.id) return null;
  return db.user.findUnique({ where: { id: session.user.id } });
});
```

Кэш работает по ссылке (`Object.is`): объект-аргумент, созданный заново, всегда даёт промах. В Next.js `fetch` дедуплицируется сам; `React.cache` нужен для БД, файлов и тяжёлых вычислений.

### 3.3 Модульное состояние не хранит данные запроса

```ts
let currentUser: User | null = null;
```

На сервере модуль разделяется между конкурентными запросами: один пользователь может увидеть данные другого. Данные передаются пропсами или читаются из контекста рендера.

### 3.4 RSC-граница сериализует минимум

```tsx
<Profile name={user.name} />
```

Передавать весь объект с 50 полями ради одного поля — лишний payload. Трансформации массивов (`.filter`, `.toSorted`) выполняются на клиенте, если сервер не обязан отдавать результат.

### 3.5 Композиция вместо последовательных fetch

```tsx
function Page() {
  return (
    <Layout>
      <Header />
      <Sidebar />
    </Layout>
  );
}
```

Каждый async-компонент загружает свои данные параллельно; последовательный `await` в родителе создаёт водопад.

### 3.6 `after()` для неблокирующих операций

```ts
import { after } from 'next/server';

export async function POST(request: Request) {
  await updateDatabase(request);
  after(async () => {
    await logUserAction(request);
  });
  return Response.json({ status: 'success' });
}
```

Логирование, аналитика и уведомления не задерживают ответ. Только Next.js; в Vite SPA аналог — очередь/воркер.

### 3.7 Кросс-запросный кэш — LRU с TTL

`React.cache()` живёт один запрос. Для данных, повторно нужных через секунды, — LRU (`lru-cache`) с ограничением размера и TTL; в традиционном serverless — внешний кэш (Redis).

### 3.8 Статические ресурсы поднимаются на уровень модуля

Шрифты, логотипы, шаблоны писем и неизменяемые конфиги читаются один раз при импорте модуля, а не на каждом запросе:

```ts
const fontPromise = readFile(fontPath);
const templatePromise = readFile(templatePath);

export async function GET() {
  const [font, template] = await Promise.all([fontPromise, templatePromise]);
  return render(template, font);
}
```

Не поднимать на уровень модуля данные, зависящие от пользователя или запроса, и большие файлы, которые не должны постоянно жить в памяти.

## 4. MEDIUM-HIGH: клиентские данные

### 4.1 Слой запросов дедуплицирует и кэширует

```tsx
const { data: users } = useQuery({
  queryKey: ['users'],
  queryFn: fetchUsers,
});
```

Несколько компонентов с одним ключом используют один запрос. Ручной `fetch` в `useEffect` с локальным state дублирует запросы и не отменяет устаревшие. SWR — эквивалент, если он уже принят в проекте.

### 4.2 `passive` для scroll и touch

```ts
document.addEventListener('touchstart', handleTouch, { passive: true });
```

Слушатель без `preventDefault()` не должен блокировать прокрутку.

### 4.3 `localStorage` версионируется и минимизируется

Ключ содержит версию схемы, значение — только нужные поля; чтение и запись обёрнуты в `try/catch` (приватный режим, квота). Синхронные обращения к storage в горячем пути кэшируются в памяти.

### 4.4 Устаревшие запросы отменяются

```ts
useEffect(() => {
  const controller = new AbortController();
  void load(id, controller.signal);
  return () => controller.abort();
}, [id]);
```

`AbortController` или флаг актуальности обязателен: результат старого запроса не должен перезаписать новый.

### 4.5 Глобальные слушатели не дублируются

Один слушатель на приложение с реестром подписчиков дешевле N слушателей от N компонентов. Подписка живёт в модуле или контексте, компонент добавляет и удаляет свой колбэк; для внешних источников — `useSyncExternalStore`.

## 5. MEDIUM: ререндеры

### 5.1 Производное состояние вычисляется во время рендера

```tsx
const [firstName, setFirstName] = useState('Иван');
const [lastName, setLastName] = useState('Петров');
const fullName = `${firstName} ${lastName}`;
```

State + эффект для `fullName` даёт лишний рендер и рассинхронизацию.

### 5.2 Подписка только на то, что нужно рендеру

Если значение читается только в обработчике, не подписываться на него в рендере: `useSearchParams`/`useSelector` в колбэке заменяются чтением по требованию или `useRef`.

### 5.3 Функциональное обновление state

```ts
setItems((current) => [...current, item]);
```

Убирает зависимость от `items` в `useCallback`, исключает stale closure и лишние пересоздания колбэка.

### 5.4 Ленивая инициализация

```ts
const [index, setIndex] = useState(() => buildIndex(items));
```

Без функции `buildIndex(items)` выполняется на каждом рендере, хотя значение нужно один раз.

### 5.5 Независимые вычисления разделяются

```ts
const filtered = useMemo(() => filterProducts(products, category), [products, category]);
const sorted = useMemo(() => filtered.toSorted(byPrice), [filtered, sortOrder]);
```

Общий `useMemo` пересчитывает фильтрацию при смене сортировки. То же для эффектов с независимыми зависимостями.

### 5.6 Логика взаимодействия — в обработчике

```tsx
function handleSubmit() {
  post('/api/register');
  showToast('Готово');
}
```

Флаг `submitted` + эффект запускают действие повторно при несвязанных изменениях и усложняют отмену.

### 5.7 Несрочные обновления — transitions

```ts
startTransition(() => setFilter(value));
```

Для ввода, фильтрации и навигации, где UI не должен блокироваться. `useTransition` даёт `isPending` вместо ручного `isLoading`.

### 5.8 Тяжёлый производный рендер — `useDeferredValue`

```tsx
const deferredQuery = useDeferredValue(query);
const filtered = useMemo(
  () => items.filter((item) => matches(item, deferredQuery)),
  [items, deferredQuery],
);
```

Ввод остаётся отзывчивым, список догоняет. Вычисление оборачивается в `useMemo`, иначе оно выполняется на каждом рендере.

### 5.9 Частотные значения — `useRef`

Координаты указателя, промежуточные drag-состояния и счётчики кадров не должны вызывать рендер. Реактивным остаётся только то, что видно в UI.

### 5.10 Компонент не определяется внутри компонента

Внутренний компонент получает новый тип на каждом рендере родителя: React перемонтирует поддерево, теряет state, повторно запускает эффекты и сбрасывает фокус. Выносить наружу и передавать props.

### 5.11 `memo` — только по измерению

`memo` оправдан, когда профиль показывает дорогой рендер, а props стабильны. При включённом React Compiler ручной `memo` не нужен. `memo` с нестабильным объектом или функцией в props бесполезен.

### 5.12 Простое выражение не оборачивается в `useMemo`

```tsx
const isLoading = user.isLoading || notifications.isLoading;
```

Сравнение зависимостей дороже самого выражения. `useMemo` — для тяжёлых вычислений и стабильных ссылок, не для булевых флагов.

### 5.13 Значения по умолчанию для мемоизированных компонентов стабильны

```tsx
const NOOP = () => {};

const UserAvatar = memo(function UserAvatar({ onClick = NOOP }: Props) {
  // ...
});
```

Новый массив/объект/функция по умолчанию ломает сравнение `memo` на каждом рендере.

### 5.14 Зависимости эффекта узкие

```ts
useEffect(() => {
  log(user.id);
}, [user.id]);
```

Объект `user` перезапускает эффект при любом изменении поля. Производный булев флаг (`isMobile`) стабильнее непрерывного значения (`width`).

### 5.15 Подписка на производное состояние

Вместо `width` (рендер на каждый пиксель) — `isMobile` из media query. Внешние стора — через `useSyncExternalStore`, а не самописную подписку с `useState`.

## 6. MEDIUM: рендеринг

### 6.1 `content-visibility` для длинных секций

```css
.report-section {
  content-visibility: auto;
  contain-intrinsic-size: 0 320px;
}
```

Секция вне вьюпорта не раскладывается до прокрутки.

### 6.2 Статический JSX выносится на уровень модуля

```tsx
const loadingSkeleton = <div className="skeleton" />;
```

Особенно заметно на больших статических SVG: элемент не пересоздаётся на каждом рендере. При React Compiler компилятор делает это сам.

### 6.3 Анимируется обёртка, а не SVG

`transform` и `opacity` на `div` компонуются GPU; анимация атрибутов SVG или `filter` вызывает перерисовку.

### 6.4 Гидрация без вспышки

Клиентские предпочтения (тема, локаль) применяются синхронным inline-скриптом до гидрации либо приходят с сервера cookie. `useEffect` + `setState` после гидрации даёт видимую вспышку.

### 6.5 `suppressHydrationWarning` — только для ожидаемого расхождения

Даты, случайные ID и локальные форматы, которые заведомо различаются на сервере и клиенте, помечаются точечно. Скрывать реальные ошибки гидрации запрещено.

### 6.6 `<Activity>` сохраняет состояние скрытого UI (19.2+)

```tsx
<Activity mode={isOpen ? 'visible' : 'hidden'}>
  <ExpensivePanel />
</Activity>
```

Скрытый UI сохраняет state и DOM, эффекты очищаются. Для `video`/`audio`/`iframe` нужен cleanup, иначе побочный эффект DOM продолжает работать.

### 6.7 Явный условный рендер

```tsx
{count > 0 ? <span className="badge">{count}</span> : null}
```

`count && …` при `count = 0` рендерит `0`.

### 6.8 Resource hints для критичных ресурсов

`preconnect` для домена API и шрифтов, `preload` для шрифта первого экрана, `preloadModule` для вероятного следующего маршрута. В Next — `next/font` и компонент `<Link prefetch>`.

### 6.9 `useTransition` вместо ручного loading

```tsx
const [isPending, startTransition] = useTransition();

const handleSearch = (value: string) => {
  setQuery(value);
  startTransition(async () => {
    setResults(await fetchResults(value));
  });
};
```

Pending сбрасывается корректно даже при ошибке; новые переходы отменяют предыдущие.

### 6.10 `defer`/`async` для сторонних скриптов

`defer` сохраняет порядок и выполняется после разбора HTML; `async` — сразу по готовности. Без атрибута скрипт блокирует парсинг и откладывает FCP.

### 6.11 Точность координат SVG снижается

Лишние знаки после запятой в `path` увеличивают разметку без визуальной разницы. `npx svgo --precision=1 --multipass icon.svg` — автоматическая нормализация.

## 7. LOW-MEDIUM: JavaScript в горячем пути

Применяются там, где профиль показал проблему. В холодном коде читаемость важнее.

| Правило | Действие |
| :--- | :--- |
| Layout thrashing | Сначала все записи стилей, потом одно чтение layout |
| Повторные поиски по ключу | `Map` строится один раз, дальше O(1) |
| Свойство объекта в цикле | Кэшируется в локальную переменную |
| Повторный вызов чистой функции | Module-level `Map` с ограничением размера |
| Чтение `localStorage` | Кэш в памяти, инвалидация по `storage` |
| Несколько проходов по массиву | Один цикл вместо `filter().map().filter()` |
| Отображение с отбраковкой | `flatMap` вместо `map().filter()` |
| Минимум и максимум | Один проход, не `sort()` |
| Проверка вхождения | `Set`/`Map` вместо `includes` в цикле |
| Иммутабельная сортировка | `toSorted()` вместо `sort()` на общем массиве |
| Регулярное выражение | Создаётся на уровне модуля, не в цикле |
| Сравнение массивов | Проверка `length` до дорогого сравнения |
| Некритичная работа | `requestIdleCallback` с fallback на `setTimeout` |

Ранний выход из функции через guard clauses задан модулем `dry_kiss_clean` и здесь не дублируется.

## 8. LOW: продвинутые паттерны

### 8.1 `useEffectEvent` не попадает в зависимости

```ts
const onConnected = useEffectEvent(() => showNotification(theme));

useEffect(() => {
  const connection = createConnection(roomId);
  connection.on('connected', onConnected);
  connection.connect();
  return () => connection.disconnect();
}, [roomId]);
```

Идентичность Effect Event намеренно меняется каждый рендер; добавление его в зависимости перезапускает эффект и вызывает ошибку линтера. `useEffectEvent` — только для событий из эффектов, не для обхода зависимостей.

### 8.2 Инициализация приложения — один раз

```ts
let didInit = false;

function App() {
  useEffect(() => {
    if (didInit) return;
    didInit = true;
    loadSession();
  }, []);
}
```

Инициализация в `useEffect([])` компонента выполняется повторно при remount и дважды в dev-режиме StrictMode. Для приложения — module-level guard или entry-модуль.

### 8.3 Обработчики в refs для стабильной подписки

Подписка, которая не должна пересоздаваться при смене колбэка, хранит обработчик в `useRef` или `useEffectEvent` (19.2+), а в зависимостях держит только реально реактивные значения.

### 8.4 `useLatest` для стабильных колбэков

Пользовательский хук с ref на последнее значение применяется в библиотеках и интеграциях; в прикладном коде предпочтительнее `useEffectEvent`, если версия React позволяет.

## Что не переносится

- Next.js-специфика (`next/dynamic`, `next/script`, `after`, `optimizePackageImports`, RSC-границы) применяется только в Next-проекте; в Vite SPA используются `React.lazy`, `Suspense`, динамический `import()` и слой запросов.
- `React.cache`, Server Actions и RSC-сериализация не существуют в клиентском SPA; не добавлять их в Vite-проект.
- SWR-правила применяются, если SWR уже выбран; в проекте на TanStack Query эквивалент — `useQuery` с общим ключом.
- `<Activity>` и `useEffectEvent` требуют React 19.2+; на React 18 остаются `useRef`-паттерны и обычные зависимости эффекта.
- `better-all` и `lru-cache` — допустимые, но не обязательные зависимости; встроенных промисов и слоя запросов достаточно для большинства задач.
