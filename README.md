# Global Snippets

Useful snippets for React, JavaScript, TypeScript, Python, pytest, and SQL. React snippets are available in JSX and TSX; language-specific snippets are registered for JavaScript, TypeScript, Python, and SQL files.

## Try the snippets

1. Open this folder in VS Code.
2. Press **F5** to launch an Extension Development Host.
3. In a supported file, type a prefix from the lists below and select the snippet from IntelliSense.
4. Press **Tab** to move through placeholders.

Hook snippets insert the hook call only. Add the corresponding React hook import if it is not already in the file. The localStorage snippets use browser APIs and JSON serialization; `storage-state` is browser-only and should not be used during server-side rendering without a client-side guard.

## Prefixes

| Prefix | Snippet |
| --- | --- |
| `comp` | Default-exported function component |
| `comp-arrow` | Named arrow-function component |
| `comp-props` | Component using a prop |
| `form` | Controlled input form |
| `submit` | Form submit handler |
| `state` | `useState` declaration |
| `effect` | `useEffect` hook |
| `effect-cleanup` | `useEffect` hook with cleanup |
| `ref` | `useRef` declaration |
| `memo` | `useMemo` hook |
| `callback` | `useCallback` hook |
| `context` | `useContext` hook |
| `create-context` | Create a React context |
| `context-provider` | Context provider with shared state |
| `use-context` | Context access hook with provider check |
| `reducer` | `useReducer` hook |
| `reducer-fn` | Reducer function scaffold |
| `id` | `useId` hook |
| `custom-hook` | Custom hook scaffold |
| `async` | Async function with error handling |
| `async-handler` | Async event handler |
| `fetch-json` | Fetch JSON and check the response |
| `fetch-effect` | Fetch in an effect with abort cleanup |
| `storage-read` | Read and parse localStorage |
| `storage-write` | Serialize and write localStorage |
| `storage-effect` | Persist state to localStorage |
| `storage-state` | State initialized from and persisted to localStorage |
| `map` | Render an array with `map` |
| `li-key` | List item with a stable key |
| `map-li` | Array rendered as keyed list items |
| `button` | Button with type and click handler |
| `click` | Button click handler |
| `input` | Controlled text input |
| `textarea` | Controlled textarea |
| `checkbox` | Controlled checkbox |
| `select` | Controlled select |
| `loading` | Loading message or content |
| `error-state` | Accessible error message |
| `ternary` | Conditional two-branch JSX |
| `conditional` | Conditional JSX |
| `fragment` | React fragment |
| `class` | JSX `className` attribute |
| `image` | Image with alternative text |

## JavaScript prefixes

| Prefix | Snippet |
| --- | --- |
| `js-function` | Function |
| `js-arrow` | Arrow function |
| `js-async` | Async function with error handling |
| `js-try` | Try/catch |
| `js-fetch` | Fetch JSON with HTTP status check |
| `js-promise` | Promise handlers |
| `js-listener` | DOM event listener |
| `js-debounce` | Debounce function |
| `js-reduce` | Array reduce |
| `js-storage` | JSON localStorage read/write |

## TypeScript prefixes

| Prefix | Snippet |
| --- | --- |
| `ts-function` | Typed function |
| `ts-arrow` | Typed arrow function |
| `ts-interface` | Interface |
| `ts-type` | Type alias |
| `ts-generic` | Generic function |
| `ts-async` | Typed async function |
| `ts-fetch` | Generic JSON fetch helper |
| `ts-guard` | Type guard |
| `ts-record` | Typed Record |
| `ts-satisfies` | `satisfies` type check |
| `ts-union` | Discriminated union |
| `ts-try` | Safe unknown-error handling |

## Python prefixes

| Prefix | Snippet |
| --- | --- |
| `py-def` | Documented function |
| `py-class` | Class with initializer |
| `py-dataclass` | Dataclass |
| `py-main` | Main guard |
| `py-async` | Async function |
| `py-try` | Exception handling with chaining |
| `py-read` | Read UTF-8 file with pathlib |
| `py-write` | Write UTF-8 file with pathlib |
| `py-listcomp` | List comprehension |
| `py-dictcomp` | Dictionary comprehension |
| `py-logging` | Logger setup and log call |
| `py-with` | Context manager |
| `py-enumerate` | Enumerate loop |

## pytest prefixes

| Prefix | Snippet |
| --- | --- |
| `test-function` | Basic test |
| `test-parametrize` | Parametrized test |
| `test-fixture` | Fixture with cleanup |
| `test-raises` | Expected exception |
| `test-tmp-path` | Temporary-file test |
| `test-monkeypatch` | Monkeypatch test |
| `test-caplog` | Captured-log test |
| `test-mock` | Mock dependency |
| `test-async` | Async test (requires pytest-asyncio) |
| `test-class` | Test class |

pytest snippets are registered for Python files alongside the general Python snippets. Some require `import pytest`; async tests also require the `pytest-asyncio` package.

## SQL prefixes

| Prefix | Snippet |
| --- | --- |
| `sql-select` | Select, filter, order, and limit |
| `sql-insert` | Insert |
| `sql-update` | Update with a WHERE clause |
| `sql-delete` | Delete with a WHERE clause |
| `sql-join` | Inner join |
| `sql-left-join` | Left join |
| `sql-group` | Group and count |
| `sql-cte` | Common table expression |
| `sql-create-table` | Create table |
| `sql-case` | CASE expression |
| `sql-exists` | EXISTS filter |
| `sql-transaction` | Transaction scaffold |
| `rtk-slice` | Redux Toolkit slice |
| `rtk-store` | Redux Toolkit store |
| `redux-provider` | React-Redux Provider |
| `selector` | `useSelector` |
| `dispatch` | `useDispatch` and dispatch |
| `rtk-thunk` | `createAsyncThunk` |
| `rtk-extra` | Slice `extraReducers` for a thunk |
| `rtk-query` | RTK Query API service |
| `dom-qs` | `querySelector` with null guard |
| `dom-qsa` | `querySelectorAll` loop |
| `dom-id` | `getElementById` with null guard |
| `dom-listener` | Window listener in an effect with cleanup |
| `dom-on` | `addEventListener` |
| `dom-create` | Create and append an element |
| `dom-class` | `classList` operation |
| `dom-outside` | Click-outside effect |
| `dom-focus` | Focus a ref on mount |
| `rd-root` | React DOM `createRoot` entry |
| `rd-hydrate` | React DOM `hydrateRoot` entry |
| `rd-portal` | `createPortal` |
| `rd-modal` | Portal modal component |
| `rd-flush` | `flushSync` |
| `rr-router` | `createBrowserRouter` routes |
| `rr-provider` | `RouterProvider` |
| `rr-browser` | `BrowserRouter` with `Routes` |
| `rr-route` | `Route` |
| `rr-link` | `Link` |
| `rr-navlink` | `NavLink` with active class |
| `rr-layout` | Layout route with `Outlet` |
| `rr-navigate` | `useNavigate` |
| `rr-params` | `useParams` |
| `rr-search` | `useSearchParams` |
| `rr-location` | `useLocation` |
| `rr-redirect` | `Navigate` redirect |
| `rr-protected` | Protected route guard |
| `rr-loader` | Route loader |
| `rr-action` | Route action |
| `rr-data` | `useLoaderData` |
