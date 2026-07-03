# React — Interview Q&A

> Every concept a recruiter/technical interviewer can ask about React, for a Senior Full-Stack role. Each question should be answerable out loud in under 2 minutes, with a code example if it helps.

---

## Index

- [Github repositories](#github-repositories)
- [Component Model & JSX](#component-model--jsx) (Q1–5)
- [Component Types: Function vs Class](#component-types-function-vs-class) (Q6–8)
- [Props & Component Composition](#props--component-composition) (Q9–13)
- [State — `useState`](#state--usestate) (Q14–19)
- [`useEffect`](#useeffect) (Q20–24)
- [Other Core Hooks](#other-core-hooks) (Q25–30)
- [Custom Hooks](#custom-hooks) (Q31–34)
- [Rendering & Reconciliation](#rendering--reconciliation) (Q35–39)
- [Performance Optimization](#performance-optimization) (Q40–45)
- [Context API](#context-api) (Q46–48)
- [State Management (Redux, Zustand, Recoil/Jotai)](#state-management-redux-zustand-recoiljotai) (Q49–55)
- [Forms](#forms) (Q56–59)
- [Routing (React Router)](#routing-react-router) (Q60–63)
- [Error Boundaries](#error-boundaries) (Q64–66)
- [React 18/19 Features](#react-1819-features) (Q67–73)
- [Data Fetching Patterns](#data-fetching-patterns) (Q74–76)
- [Testing React (React Testing Library)](#testing-react-react-testing-library) (Q77–81)
- ["Explain the Output" Trick Questions](#explain-the-output-trick-questions) (Q82–87)
- [Accessibility & Semantic HTML](#accessibility--semantic-html) (Q88–95)
- [System Design / Architecture](#system-design--architecture) (Q96–101)
- [Must-Know Questions Checklist](#must-know-questions-checklist)

---

## Github repositories

### React

- https://github.com/sudheerj/reactjs-interview-questions
- https://github.com/greatfrontend/top-reactjs-interview-questions
- https://github.com/Devinterview-io/react-interview-questions

---

## Component Model & JSX

### 1. What is JSX, and what does it compile to?

JSX is syntactic sugar that compiles to `React.createElement(type, props, ...children)` calls (or the newer automatic `jsx()` runtime in React 17+). It's not HTML — it's an expression that produces a plain JS object (a "React element").

```jsx
const el = <h1 className="title">Hi {name}</h1>;
// compiles to (classic runtime):
const el = React.createElement('h1', { className: 'title' }, 'Hi ', name);
// new JSX transform (React 17+, no need to import React):
import { jsx as _jsx } from 'react/jsx-runtime';
```

### 2. Can you use `if`/`for` statements directly inside JSX braces?

No — `{}` only embeds JS **expressions**, not statements. Use ternaries, `&&`, or extract a variable/function instead.

```jsx
{isLoggedIn ? <Dashboard /> : <Login />}
{items.length > 0 && <List items={items} />}   // renders 0 if items.length is 0! see trap below
{items.length > 0 ? <List items={items} /> : null}
```

### 3. What's the common trap with `&&` in conditional rendering?

`{count && <Badge count={count} />}` — if `count` is `0`, React renders the literal `0` on screen (`0` is falsy but not `null`/`undefined`/`boolean`, so it's still a valid renderable node). Fix: `{count > 0 && ...}` or `{Boolean(count) && ...}`.

### 4. Why does the `key` prop matter, and why shouldn't you use array index as key?

`key` is required for elements in arrays/lists — it helps React's reconciler identify which items changed/added/removed between renders. **Never use array index as key** if the list can reorder, filter, or have items inserted/removed — it causes state to attach to the wrong item.

```jsx
{users.map(user => <UserRow key={user.id} user={user} />)}  // good — stable, unique id
{users.map((user, i) => <UserRow key={i} user={user} />)}   // bad — breaks on reorder
```

### 5. What are Fragments, and when do you need a keyed fragment?

Fragments (`<>...</>` or `React.Fragment`) group children without adding an extra DOM node. Use `<React.Fragment key={id}>` (not `<>`) when you need a `key` in a list.

```jsx
function Row() {
  return (
    <>
      <td>Name</td>
      <td>Age</td>
    </>
  );
}
```

---

## Component Types: Function vs Class

### 6. What's the difference between function and class components?

| | Function Components | Class Components |
|---|---|---|
| State | `useState`/`useReducer` hooks | `this.state` + `this.setState()` |
| Lifecycle | `useEffect` (unified) | `componentDidMount`, `componentDidUpdate`, `componentWillUnmount` |
| `this` binding | none needed | must bind handlers in constructor or use arrow class fields |
| Boilerplate | minimal | more verbose |
| Error boundaries | **cannot** (no hook equivalent) | only way to implement them |
| Modern default | yes — used almost everywhere new | legacy codebases, error boundaries |

```jsx
class Counter extends React.Component {
  state = { count: 0 };
  increment = () => this.setState(prev => ({ count: prev.count + 1 }));
  componentDidMount() { console.log('mounted'); }
  componentWillUnmount() { console.log('cleanup'); }
  render() {
    return <button onClick={this.increment}>{this.state.count}</button>;
  }
}
```

### 7. What can only class components still do?

Error boundaries (`componentDidCatch`/`getDerivedStateFromError` have no hook equivalent as of React 18/19). Beyond that, class components mostly matter for reading/maintaining legacy code.

### 8. Why did React move to hooks?

Reusing stateful logic between components required HOCs/render props (wrapper hell), `this` binding footguns, and splitting related logic across multiple lifecycle methods (e.g. subscribe in `componentDidMount`, unsubscribe in `componentWillUnmount`) instead of colocating it. Hooks fixed all three.

---

## Props & Component Composition

### 9. What are props, and why must they be read-only?

Props are the data passed into a component from its parent. They're **read-only** — a component must never mutate its own props, since a component should be a pure function of its props (same props in → same UI out).

### 10. What is prop drilling, and how do you avoid it?

Prop drilling is passing props through many intermediate layers that don't themselves use them, just to reach a deeply nested child. Solved with Context, composition, or a state management library.

```jsx
// Composition instead of drilling — pass JSX via props.children
function Layout({ children }) {
  return <div className="layout"><Sidebar />{children}</div>;
}
<Layout><Dashboard /></Layout>
```

### 11. What is the `children` prop?

Any JSX nested between a component's opening and closing tags is passed as `props.children`. It lets a parent inject arbitrary content without the child needing to know its shape.

### 12. What are render props?

A render prop is a prop whose value is a function that returns JSX — it lets a component share logic while letting the consumer control rendering. Mostly superseded by hooks, but still appears in some libraries.

```jsx
<DataProvider render={data => <List items={data} />} />
```

### 13. What are compound components?

Components that implicitly share state via Context, exposed as a family (e.g. `<Select><Select.Option /></Select>`) — a flexible API that encapsulates coordination logic.

```jsx
function Tabs({ children }) {
  const [active, setActive] = useState(0);
  return <TabsContext.Provider value={{ active, setActive }}>{children}</TabsContext.Provider>;
}
Tabs.Tab = function Tab({ index, children }) {
  const { active, setActive } = useContext(TabsContext);
  return <button onClick={() => setActive(index)} style={{ fontWeight: active === index ? 'bold' : 'normal' }}>{children}</button>;
};
```

---

## State — `useState`

### 14. How does `useState` work, and what's the difference between a direct update and a functional update?

```jsx
const [count, setCount] = useState(0);
setCount(count + 1);          // direct — can read stale value in closures
setCount(prev => prev + 1);   // functional update — always correct, use when new state depends on old
```

Use the functional form whenever the new state depends on the previous state, especially across multiple updates or inside closures (effects, timers, callbacks) where the captured value might be stale.

### 15. Why is state considered asynchronous/batched?

Calling `setCount` doesn't update `count` immediately within the current render — it schedules a re-render. State updates inside the same event handler are batched into a single re-render, even across multiple `setState` calls.

### 16. Walk through this stale closure bug.

```jsx
function handleClick() {
  setCount(count + 1); // count is 0 here
  setCount(count + 1); // still 0 here (stale closure) → final count = 1, not 2!
}
function handleClickFixed() {
  setCount(c => c + 1); // 0 → 1
  setCount(c => c + 1); // 1 → 2  → final count = 2, correct
}
```

Both calls in `handleClick` close over the same `count` value from the render that created the handler, so both compute `0 + 1`. The functional form always receives the latest pending state, avoiding the bug.

### 17. What is React 18 automatic batching?

Before React 18, batching only happened inside React event handlers — updates inside `setTimeout`, promises, or native event handlers each triggered a separate re-render. React 18's `createRoot` batches updates **everywhere** by default (opt out with `ReactDOM.flushSync`).

```jsx
// React 18 — both batched into ONE re-render, even in a setTimeout
setTimeout(() => {
  setCount(c => c + 1);
  setFlag(f => !f);
}, 1000);
```

### 18. What is lazy initial state in `useState`?

Passing a function (instead of a value) to `useState` avoids recomputing an expensive initial state on every render — React only calls it once, on mount.

```jsx
const [state, setState] = useState(() => expensiveComputation()); // called once, not every render
```

### 19. Why doesn't mutating state directly trigger a re-render?

```jsx
state.items.push(x); setState(state); // BAD — same reference, no re-render
```

React compares state by reference (`Object.is`), so mutating an object/array in place and passing back the same reference doesn't look like a change. Always create new objects/arrays: `setState([...state.items, x])`.

---

## `useEffect`

### 20. How does the dependency array in `useEffect` work?

```jsx
useEffect(() => {
  const subscription = subscribeToSomething(id, handleUpdate);
  return () => subscription.unsubscribe(); // cleanup — runs before next effect and on unmount
}, [id]); // dependency array
```

- No array → runs after **every** render.
- `[]` → runs once after mount (cleanup runs on unmount only).
- `[dep1, dep2]` → runs after mount and whenever any dependency changes (shallow comparison).

### 21. What does the cleanup function do?

It runs before the effect re-runs (with new deps) and when the component unmounts — critical for subscriptions, timers, event listeners, and aborting in-flight fetches.

### 22. Walk through common `useEffect` bugs.

```jsx
// 1. Stale closure — missing dependency
useEffect(() => {
  const id = setInterval(() => setCount(count + 1), 1000); // count is captured at effect-creation time, always stale
  return () => clearInterval(id);
}, []); // count omitted — bug! interval always adds 1 to the ORIGINAL count value

// Fix: functional update (no dependency on count needed)
useEffect(() => {
  const id = setInterval(() => setCount(c => c + 1), 1000);
  return () => clearInterval(id);
}, []);

// 2. Missing deps causing stale data
useEffect(() => {
  fetchUser(userId).then(setUser); // if userId is used but omitted from deps, stale userId fetched on re-render
}, []); // should be [userId]

// 3. Infinite loop — object/array literal as dependency (new reference every render)
useEffect(() => {
  doSomething(options);
}, [options]); // if options = {} is recreated inline in the parent every render → infinite loop

// 4. Infinite loop — setting state unconditionally inside effect with that state as a dep
useEffect(() => {
  setCount(count + 1); // runs → re-render → effect runs again → infinite loop
}, [count]);
```

### 23. What does the ESLint rule `react-hooks/exhaustive-deps` do?

It flags missing dependencies in a hook's dependency array. Don't blindly silence it — it usually catches real stale-closure bugs like the ones above.

### 24. `useEffect` vs `useLayoutEffect` — what's the difference, and when do you use each?

| | `useEffect` | `useLayoutEffect` |
|---|---|---|
| Timing | asynchronous, **after** paint | synchronous, **before** browser paints |
| Use case | data fetching, subscriptions, logging | DOM measurements (`getBoundingClientRect`), preventing visual flicker |
| Blocks paint | no | yes (can hurt performance if overused) |
| SSR | fine | warns ("no-op on the server") — code accessing `window`/DOM will error |

Use `useLayoutEffect` when you need to measure/mutate the DOM and apply a visual change before the user sees a flicker (e.g. positioning a tooltip based on measured element size).

---

## Other Core Hooks

### 25. What is `useRef` used for, and what's a common mistake?

`useRef` holds a mutable value that persists across renders **without** triggering a re-render; it's also used for DOM refs. Common mistake: using it for values that should trigger a re-render (those should be state instead).

```jsx
function TextInput() {
  const inputRef = useRef(null);
  useEffect(() => { inputRef.current.focus(); }, []);
  return <input ref={inputRef} />;
}

const renderCount = useRef(0);
renderCount.current++; // doesn't cause re-render, unlike state
```

### 26. What is `useMemo` used for, and what's a common mistake?

`useMemo` memoizes an expensive **computed value**, recomputing only when its dependencies change. Common mistake: memoizing cheap computations, which adds overhead for no benefit.

```jsx
const sortedList = useMemo(() => expensiveSort(list), [list]);
```

### 27. What is `useCallback` used for, and what's a common mistake?

`useCallback` memoizes a **function reference** — useful for preventing child re-renders when the function is passed as a prop, or for stabilizing an effect's dependency array. Common mistake: wrapping every function "just in case," which is premature optimization.

```jsx
const handleClick = useCallback(() => doSomething(id), [id]);
```

### 28. What is `useContext`, and what's a common mistake?

`useContext` subscribes a component to the nearest Context Provider's value. Common mistake: forgetting that **any** value change re-renders **all** consumers, not just the ones that care about the part that changed.

### 29. What is `useReducer`, and when should you use it over `useState`?

`useReducer` manages complex state logic with multiple sub-values and clear transitions, similar to a mini-Redux inside a component. Use it when state transitions are non-trivial; using it for trivial state adds ceremony compared to `useState`.

```jsx
function reducer(state, action) {
  switch (action.type) {
    case 'increment': return { count: state.count + 1 };
    case 'reset': return { count: 0 };
    default: throw new Error('unknown action');
  }
}
const [state, dispatch] = useReducer(reducer, { count: 0 });
dispatch({ type: 'increment' });
```

### 30. What's the risk of over-memoizing vs under-memoizing?

**Over-memoizing:** wrapping every value in `useMemo`/`useCallback` adds comparison overhead and complexity; only worth it when (a) passed to a memoized child (`React.memo`) that would otherwise re-render, (b) it's an expensive computation, or (c) it's a dependency of another hook (like `useEffect`).

**Under-memoizing:** passing a new inline function/object as a prop to a `React.memo`-wrapped child every render defeats the memoization (`onClick={() => foo()}` creates a new function reference each time).

---

## Custom Hooks

### 31. What is a custom hook?

A function whose name starts with `use` and that calls other hooks — a mechanism for **extracting and reusing stateful logic** between components (replaces most HOC/render-prop use cases).

### 32. What are the Rules of Hooks, and why do they exist?

1. Only call hooks at the **top level** — never inside loops, conditions, or nested functions (React relies on **call order** to associate state between renders).
2. Only call hooks from **React function components** or other **custom hooks** — not plain JS functions.

They exist because React doesn't use names or keys to match hook calls between renders — it relies purely on the order they're called in, so that order must stay identical every render.

### 33. Show an example custom hook, and explain why it's useful.

```jsx
// Custom hook: reusable data-fetching logic
function useFetch(url) {
  const [data, setData] = useState(null);
  const [error, setError] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const controller = new AbortController();
    setLoading(true);
    fetch(url, { signal: controller.signal })
      .then(res => res.json())
      .then(setData)
      .catch(err => { if (err.name !== 'AbortError') setError(err); })
      .finally(() => setLoading(false));
    return () => controller.abort();
  }, [url]);

  return { data, error, loading };
}

function UserProfile({ id }) {
  const { data, error, loading } = useFetch(`/api/users/${id}`);
  if (loading) return <Spinner />;
  if (error) return <ErrorMessage error={error} />;
  return <div>{data.name}</div>;
}
```

It centralizes fetch/loading/error/cleanup logic once, instead of re-implementing it in every component that needs to fetch data.

### 34. Why can't you call a hook conditionally?

```jsx
if (isLoggedIn) {
  const [user, setUser] = useState(null); // BAD — breaks the hooks call order between renders
}
```

React matches hook state to hook calls purely by the order they execute in. If a hook is sometimes called and sometimes not, the call order shifts between renders, and React attaches the wrong stored state to the wrong hook call.

---

## Rendering & Reconciliation

### 35. What is the Virtual DOM?

A lightweight JS object tree representing the UI. React re-renders components to produce a new virtual tree, then **diffs** it against the previous one, computing the minimal set of real DOM mutations needed.

### 36. How does React's reconciliation algorithm work?

It uses heuristics to stay O(n) instead of the theoretical O(n³) for general tree diffing:
1. **Different element types** at the same position → tear down the old subtree entirely, build a new one (state is lost).
2. **Same element type** → keep the DOM node, update only changed attributes/props.
3. **Lists** → matched by `key`, not position — this is why stable, unique keys matter (mismatched/duplicate keys cause React to reuse the wrong DOM node/state).

### 37. When does a component re-render?

1. Its own state changes (`useState`/`useReducer` setter called with a new value).
2. Its parent re-renders (**by default, all children re-render too**, regardless of whether their props changed) — unless wrapped in `React.memo`.
3. A subscribed Context value changes.

### 38. What's the difference between the render phase and the commit phase?

The **render phase** computes what should change — it's pure and can be interrupted in concurrent mode. The **commit phase** applies changes to the real DOM — it's synchronous, and runs effects/refs.

### 39. What happens if you change a component's `key`?

```jsx
// Changing key forces React to unmount/remount instead of updating in place
<Comment key={comment.id} comment={comment} />       // updates in place, preserves internal state (e.g. edit mode)
<Comment key={Math.random()} comment={comment} />    // BAD — remounts every render, loses all internal state
```

Conversely, deliberately **changing** a `key` is a valid trick to force-reset a component's internal state (e.g. `<Form key={userId} />` to reset a form when switching users).

---

## Performance Optimization

### 40. What does `React.memo` do, and when should you use it?

`React.memo(Component)` skips re-rendering a component if its props are shallow-equal to the previous render's props. Use it for pure components that receive the same props often, especially children of frequently-updating parents.

```jsx
const ExpensiveChild = React.memo(function ExpensiveChild({ data }) {
  return <div>{data}</div>;
});
```

### 41. How do `useMemo`, `useCallback`, and `React.memo` work together?

| Technique | What it does | When to use |
|---|---|---|
| `React.memo(Component)` | skips re-render if props are shallow-equal to previous render | pure components receiving the same props often |
| `useMemo` | caches a computed value between renders | expensive calculations, or referential stability for deps/props |
| `useCallback` | caches a function reference | passing callbacks to memoized children, stabilizing effect deps |

`React.memo` alone isn't enough if the parent passes a new object/array/function reference on every render — `useMemo`/`useCallback` in the parent keep those references stable so `React.memo`'s shallow comparison actually succeeds.

### 42. What is code-splitting with `React.lazy` + `Suspense`?

It loads a component's code chunk on demand instead of in the initial bundle — useful for large components/routes not needed on initial load.

```jsx
const Settings = React.lazy(() => import('./Settings'));
function App() {
  return (
    <Suspense fallback={<Spinner />}>
      <Settings />
    </Suspense>
  );
}
```

### 43. What is windowing/virtualization, and when do you need it?

Rendering only the currently visible list items instead of the entire list (via libraries like `react-window`, `react-virtualized`, `@tanstack/virtual`). Needed for long lists/tables (thousands of rows) where rendering every row would be slow.

### 44. What's a checklist for avoiding unnecessary re-renders?

- Don't create new object/array/function literals inline as props to memoized children.
- Lift state down (colocate state as close as possible to where it's used) instead of up, to limit re-render scope.
- Split large components so unrelated state doesn't force unrelated UI to re-render.
- Use the **React DevTools Profiler** to actually measure before optimizing — premature memoization adds complexity without proven benefit.

### 45. Why does `React.memo` sometimes fail to prevent re-renders?

`React.memo` does a **shallow** prop comparison — passing a new object/array/function reference each render (even with identical contents) defeats it, since shallow equality checks references, not deep content. Pair it with `useMemo`/`useCallback` in the parent.

---

## Context API

### 46. What problem does Context solve?

It solves prop drilling by letting any descendant read a value without it being passed through every intermediate component.

```jsx
const ThemeContext = createContext('light');

function App() {
  const [theme, setTheme] = useState('light');
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      <Toolbar />
    </ThemeContext.Provider>
  );
}

function Toolbar() {
  const { theme, setTheme } = useContext(ThemeContext);
  return <button onClick={() => setTheme('dark')}>{theme}</button>;
}
```

### 47. When should you use Context, and when should you avoid it?

Use it for low-frequency global data: theme, auth/current user, locale, feature flags — not as a general state management replacement. Avoid it for high-frequency updates (form input on every keystroke), large/complex state with derived values, or when you need middleware/devtools/time-travel debugging.

### 48. What is the Context re-render pitfall, and how do you fix it?

**Every** component consuming a Context re-renders whenever the Provider's `value` changes — even if the consumer only cares about part of it. Combined with an inline object literal as `value`, this causes re-renders on every parent render even if the "real" data didn't change.

```jsx
// BAD — new object every render, ALL consumers re-render every time App renders
<ThemeContext.Provider value={{ theme, setTheme }}>

// BETTER — memoize the value
const value = useMemo(() => ({ theme, setTheme }), [theme]);
<ThemeContext.Provider value={value}>
```

For fine-grained subscriptions, split into multiple contexts, or reach for a selector-based state library (Zustand, Redux + `useSelector`) which only re-renders components whose selected slice changed.

---

## State Management (Redux, Zustand, Recoil/Jotai)

### 49. How does Redux's unidirectional data flow work?

`Component → dispatch(action) → reducer → new state → store → re-render subscribed components`. The **store** is a single source of truth (one tree, though it can be split via `combineReducers`).

### 50. What are actions and reducers in Redux?

**Actions** are plain objects describing "what happened" (`{ type: 'INCREMENT', payload: 1 }`). **Reducers** are pure functions `(state, action) => newState` — they never mutate state directly (Redux Toolkit's `createSlice` uses Immer under the hood so you *can* write "mutating" syntax safely).

```jsx
// Redux Toolkit (modern standard)
const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    increment: (state) => { state.value += 1; }, // "mutation" is safe — Immer produces new state under the hood
  },
});

function Counter() {
  const count = useSelector(state => state.counter.value); // only re-renders if this slice changes
  const dispatch = useDispatch();
  return <button onClick={() => dispatch(counterSlice.actions.increment())}>{count}</button>;
}
```

### 51. What is Redux middleware used for?

Middleware intercepts actions before they reach the reducer — used for async logic (`redux-thunk` for promises/async functions, `redux-saga` for complex async flows via generators), logging, etc.

### 52. How does Zustand differ from Redux?

Zustand is minimal, hook-based, has no boilerplate, and requires no Provider — the store is just a hook.

```jsx
const useStore = create((set) => ({
  count: 0,
  increment: () => set(state => ({ count: state.count + 1 })),
}));

function Counter() {
  const count = useStore(state => state.count); // selector — only re-renders on this slice changing
  const increment = useStore(state => state.increment);
  return <button onClick={increment}>{count}</button>;
}
```

### 53. What is the atomic state model used by Recoil/Jotai?

State is split into small independent units ("atoms"); components subscribe only to the atoms they read — giving fine-grained re-renders without manual selector memoization. Jotai is the more actively maintained/lighter-weight of the two.

### 54. When should you NOT reach for global state?

- Local UI state (form input, toggle, hover) → `useState` in the component.
- State only shared between a parent and its direct children → lift state up, pass as props.
- Server data (fetched from an API) → use React Query/SWR instead of stuffing it into Redux — it's not really "app state," it's a cache with its own lifecycle (staleness, refetching).

### 55. When would you choose Redux over Context?

Context re-renders all consumers on any value change and has no built-in selectors/middleware/devtools; Redux (with `useSelector`) only re-renders components whose selected slice changed, plus offers time-travel debugging, middleware, and a more predictable pattern at scale.

---

## Forms

### 56. Controlled vs uncontrolled inputs — what's the difference?

| | Controlled | Uncontrolled |
|---|---|---|
| Source of truth | React state (`value` + `onChange`) | DOM itself (accessed via `ref`) |
| Re-renders | on every keystroke | none, until submit |
| Validation | easy, per-keystroke | typically on submit/blur |
| Use case | most forms, dynamic validation | simple forms, file inputs (`<input type="file">` must be uncontrolled), integrating with non-React code |

```jsx
// Controlled
function ControlledForm() {
  const [value, setValue] = useState('');
  return <input value={value} onChange={e => setValue(e.target.value)} />;
}

// Uncontrolled
function UncontrolledForm() {
  const inputRef = useRef();
  const handleSubmit = () => console.log(inputRef.current.value);
  return <input ref={inputRef} defaultValue="" />;
}
```

### 57. What is React Hook Form, and why is it often preferred for large forms?

It's uncontrolled-by-default (uses refs), which minimizes re-renders, and it integrates schema validation (Zod/Yup) via resolvers — generally preferred for performance on large forms.

```jsx
const { register, handleSubmit, formState: { errors } } = useForm();
<form onSubmit={handleSubmit(onSubmit)}>
  <input {...register('email', { required: true })} />
  {errors.email && <span>Required</span>}
</form>
```

### 58. What is Formik, and how does it differ from React Hook Form?

Formik is controlled, older/more established, and causes more re-renders by default, but has a very explicit API (`<Field>`, `<Form>`, `validationSchema`).

### 59. What's the common trap when switching an input between controlled and uncontrolled?

Switching an input between controlled and uncontrolled during its lifetime (e.g. `value={someVar}` where `someVar` starts `undefined` then becomes a string) triggers a React warning: *"a component is changing an uncontrolled input to be controlled."* Always initialize controlled state to `''`/`0`, never `undefined`.

---

## Routing (React Router)

### 60. How do you set up basic routing with React Router?

```jsx
import { BrowserRouter, Routes, Route, Link, Outlet, Navigate, useParams, useNavigate } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/users/:id" element={<UserProfile />} />       {/* dynamic route */}
        <Route path="/admin" element={<ProtectedRoute><AdminLayout /></ProtectedRoute>}>
          <Route path="settings" element={<Settings />} />           {/* nested route, renders into <Outlet /> */}
        </Route>
        <Route path="*" element={<NotFound />} />                    {/* catch-all */}
      </Routes>
    </BrowserRouter>
  );
}

function UserProfile() {
  const { id } = useParams();        // read dynamic segment
  const navigate = useNavigate();    // imperative navigation
  return <button onClick={() => navigate('/')}>Back</button>;
}
```

### 61. What are nested routes, and how does `Outlet` work?

Child `<Route>`s render inside the parent's `<Outlet />` — this enables shared layouts, where the parent renders common chrome (nav, sidebar) once and swaps only the nested content.

### 62. How do you implement a protected route?

A wrapper component that checks auth state and either renders `children`/`<Outlet />` or redirects with `<Navigate to="/login" />`.

```jsx
function ProtectedRoute({ children }) {
  const { user } = useAuth();
  return user ? children : <Navigate to="/login" replace />;
}
```

### 63. What's the difference between `<Link>` and `<a>`?

`Link` prevents a full page reload and instead uses client-side navigation via the History API (`pushState`), keeping the SPA's in-memory state intact.

---

## Error Boundaries

### 64. What is an error boundary, and how do you implement one?

A **class component only** (no hook equivalent) that catches JS errors thrown during rendering in its child tree, logs them, and renders a fallback UI instead of crashing the whole app.

```jsx
class ErrorBoundary extends React.Component {
  state = { hasError: false };
  static getDerivedStateFromError(error) {
    return { hasError: true }; // update state to trigger fallback render
  }
  componentDidCatch(error, info) {
    logErrorToService(error, info.componentStack); // side effect: logging
  }
  render() {
    if (this.state.hasError) return <FallbackUI />;
    return this.props.children;
  }
}

<ErrorBoundary><Widget /></ErrorBoundary>
```

### 65. What do error boundaries NOT catch?

- Errors in **event handlers** (use regular `try/catch` there — React doesn't need to protect rendering since the error doesn't happen during render).
- Errors in **asynchronous code** (`setTimeout`, promises, `async/await` — same reasoning, happens outside the render call stack).
- Errors during **server-side rendering**.
- Errors thrown in the **error boundary itself** (need a parent boundary to catch that).

### 66. Where would you place error boundaries in an app?

Around independently-failable sections (e.g. one per route, or around a risky third-party widget) rather than a single global one, so one broken widget doesn't take down the whole page.

---

## React 18/19 Features

### 67. What is automatic batching in React 18?

State updates are batched into a single re-render inside promises, `setTimeout`, and native event handlers — not just inside React event handlers as in React 17. Opt out with `flushSync`.

### 68. What is concurrent rendering?

React can start rendering an update, pause it, and abandon or resume it without blocking the main thread — this enables interruptible rendering, so urgent updates (typing) aren't blocked by non-urgent ones (a large list re-render). Requires `createRoot` instead of the legacy `ReactDOM.render`.

### 69. What does `useTransition` do?

It marks a state update as **non-urgent** ("transition") — React can interrupt it to handle more urgent updates first, and it exposes `isPending` for a loading indicator without blocking the UI.

```jsx
const [isPending, startTransition] = useTransition();
function handleChange(e) {
  setQuery(e.target.value);          // urgent — updates input immediately
  startTransition(() => {
    setResults(filterHugeList(e.target.value)); // non-urgent — can be interrupted
  });
}
```

### 70. What does `useDeferredValue` do?

Similar goal to `useTransition`, but for deferring a *value* instead of wrapping a setter — it lets you keep rendering the previous (stale) value for an expensive subtree while a new one is computed in the background.

```jsx
const deferredQuery = useDeferredValue(query);
const results = useMemo(() => expensiveSearch(deferredQuery), [deferredQuery]);
```

### 71. What is Suspense for data fetching?

It lets a component "suspend" (throw a promise) while waiting for data, showing the nearest `<Suspense fallback>` — natively supported by frameworks like Relay/Next.js App Router; raw `useEffect` fetching does not integrate with Suspense out of the box.

### 72. What are React Server Components (RSC)?

Components that render **only on the server**, sending serialized output (not JS) to the client — zero client-side bundle cost, direct backend/DB access, but no hooks/state/browser APIs (those require `"use client"` boundary components). Powers Next.js App Router.

Distinguish from SSR: SSR renders client components to HTML on the server *once* per request and then hydrates; RSC components never ship their JS to the client at all.

### 73. What's new in React 19?

The `use()` hook (reads promises/context conditionally, integrates with Suspense), Actions (`useActionState`, `useFormStatus` for form submissions with pending/error state built in), and automatic ref as a prop (no more `forwardRef` needed in most cases).

---

## Data Fetching Patterns

### 74. What's wrong with fetching data directly in `useEffect` for a production app?

```jsx
// Manual useEffect fetching — verbose, error-prone
function UserProfile({ id }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    let ignore = false; // race-condition guard
    setLoading(true);
    fetch(`/api/users/${id}`)
      .then(res => res.json())
      .then(data => { if (!ignore) setUser(data); })
      .catch(err => { if (!ignore) setError(err); })
      .finally(() => { if (!ignore) setLoading(false); });
    return () => { ignore = true; }; // cleanup — ignore stale response if id changes before fetch resolves
  }, [id]);
}
```

No caching (refetches on every mount), no dedup (multiple components fetching the same data means multiple requests), manual race-condition handling, no automatic retry/refetch-on-focus, and it doesn't integrate with Suspense.

### 75. What is the race condition bug in data fetching, and how do you fix it?

If `id` changes quickly (e.g. a user clicks profile A then B fast), the fetch for A might resolve *after* the fetch for B, overwriting B's data with stale A data. Fix with an `ignore` flag (as in the example above) or an `AbortController`.

### 76. Why prefer React Query/SWR over raw `useEffect` fetching?

```jsx
// React Query — handles caching, dedup, race conditions, retries, background refetch out of the box
function UserProfile({ id }) {
  const { data, isLoading, error } = useQuery({
    queryKey: ['user', id],
    queryFn: () => fetch(`/api/users/${id}`).then(res => res.json()),
  });
}
```

Automatic caching + deduplication of identical requests, background refetching (on window focus/reconnect), built-in loading/error states, request cancellation, retry logic, and pagination/infinite scroll helpers — reimplementing all of this manually is a common interview red flag ("don't roll your own data-fetching layer for a real app").

---

## Testing React (React Testing Library)

### 77. What's the core philosophy of React Testing Library?

*"The more your tests resemble the way your software is used, the more confidence they can give you."* Test **behavior**, not **implementation details** — avoid testing state variables or internal method calls directly; interact with the DOM the way a user would.

```jsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

test('increments counter on click', async () => {
  render(<Counter />);
  const button = screen.getByRole('button', { name: /increment/i }); // query by accessible role, not implementation
  await userEvent.click(button);
  expect(screen.getByText('1')).toBeInTheDocument();
});
```

### 78. What's RTL's recommended query priority?

1. `getByRole` (best — matches how assistive tech finds elements)
2. `getByLabelText`, `getByPlaceholderText`, `getByText`
3. `getByTestId` (escape hatch, last resort — `data-testid` has no relation to how a real user finds the element)

### 79. `getBy` vs `queryBy` vs `findBy` — when do you use each?

`getBy*` throws if not found (use for elements that should exist synchronously); `queryBy*` returns `null` if not found (use to assert something is **absent**); `findBy*` returns a promise and retries until found or timeout (use for elements that appear asynchronously).

### 80. How do you mock API calls in RTL tests, and why prefer MSW?

Use `jest.mock()` for modules/API calls, or **MSW (Mock Service Worker)** to intercept network requests at the network level — MSW is preferred over mocking `fetch` directly since it doesn't couple tests to implementation details (axios vs fetch, etc).

### 81. What's the common trap of testing implementation details?

Asserting a component's internal state directly (e.g. `wrapper.state()` from Enzyme-style testing) is brittle and breaks on refactors that don't change user-facing behavior. RTL deliberately makes this hard/impossible by design.

---

## "Explain the Output" Trick Questions

### 82. Walk through this stale closure bug in `useEffect`.

```jsx
function Timer() {
  const [count, setCount] = useState(0);
  useEffect(() => {
    const id = setInterval(() => {
      console.log(count);      // always logs 0 — closure captured count from the first render
      setCount(count + 1);     // always sets to 1 — same reason
    }, 1000);
    return () => clearInterval(id);
  }, []); // empty deps — effect (and its closure over `count`) never re-created
}
// Fix: setCount(c => c + 1), or add `count` to deps (recreates interval each tick — usually not desired)
```

### 83. Explain the output of this `useState` batching example.

```jsx
function handleClick() {
  console.log(count);   // e.g. 0
  setCount(count + 1);  // scheduled, not immediate
  console.log(count);   // still 0 — state doesn't update until after re-render
}
```

### 84. Why does this click handler only increment by 1, not 2?

```jsx
function handleClick() {
  setCount(count + 1); // count=0 → schedules 1
  setCount(count + 1); // count=0 (same stale closure) → schedules 1 again
}
// final count after click: 1, not 2 (both reads saw count=0)
```

### 85. What happens when the `key` prop changes here?

```jsx
function Parent({ userId }) {
  return <Profile key={userId} />; // changing userId remounts Profile entirely — all its internal state resets
}
```

### 86. Why can this effect cause an infinite loop?

```jsx
function Component({ }) {
  const options = { limit: 10 };       // NEW reference every render
  useEffect(() => {
    fetchData(options);
  }, [options]);                       // "changes" every render → effect re-runs every render → potential infinite loop if it also sets state
}
```

### 87. Derived state computed during render vs in an effect — which is correct here?

```jsx
function List({ items }) {
  const sorted = items.slice().sort(); // fine — pure computation during render, no effect needed
  // vs the anti-pattern:
  const [sortedState, setSortedState] = useState([]);
  useEffect(() => { setSortedState(items.slice().sort()); }, [items]); // unnecessary extra render + effect
}
```

Computing `sorted` directly during render is correct and simpler — the `useEffect` version adds an unnecessary extra render and effect for something that doesn't need to be stored as state at all.

---

## Accessibility & Semantic HTML

### 88. Why use semantic HTML elements instead of `<div onClick>`?

Semantic elements (`<button>`, `<nav>`, `<main>`, `<header>`, `<ul>/<li>`) get keyboard focus, screen-reader roles, and native behavior for free. A `<div>` isn't focusable or keyboard-activatable by default — it needs manual `tabIndex`, `onKeyDown` for Enter/Space, and `role="button"` to match what `<button>` gives you natively.

### 89. When should you use ARIA attributes?

Only when semantic HTML can't express the pattern. Common ones: `aria-label`, `aria-labelledby`, `aria-describedby`, `aria-live` (announce dynamic content changes, e.g. form errors or toast notifications), `aria-expanded`/`aria-hidden` for disclosure widgets.

### 90. What is focus management, and why does it matter?

Moving focus programmatically after route changes or modal open/close (`ref.current.focus()`), and trapping focus inside modals (so Tab doesn't escape to the page behind it) — without it, keyboard and screen-reader users lose track of where they are in the page.

### 91. Why do form inputs need labels?

Every form input needs an associated `<label htmlFor="id">` (or `aria-label`) — screen readers and click-to-focus behavior both depend on it.

### 92. What's the rule for `alt` text on images?

Descriptive `alt` text for meaningful images; `alt=""` (empty, but present, not omitted) for purely decorative ones — omitting `alt` entirely makes screen readers announce the file name instead.

### 93. What's the WCAG color contrast requirement?

WCAG AA requires a 4.5:1 contrast ratio for normal text. Don't convey information (errors, required fields) by color alone — pair it with text or an icon.

### 94. How do you test accessibility?

`eslint-plugin-jsx-a11y` for static analysis, `axe-core`/`jest-axe` for automated accessibility testing, and RTL's `getByRole` query naturally nudges you toward accessible markup since inaccessible elements are hard to query.

### 95. How would you make a custom dropdown accessible?

`role="listbox"`/`role="option"`, keyboard support (arrow keys, Enter, Escape), `aria-expanded` on the trigger, focus management, and `aria-activedescendant` or moving actual focus between options.

---

## System Design / Architecture

### 96. Feature-based vs type-based folder structure — what are the trade-offs?

Type-based (`components/`, `hooks/`, `utils/`) is simple, but related files scatter across the tree as the app grows. Feature-based (`features/checkout/{components,hooks,api}.ts`) colocates everything for a feature — scales better for large apps and makes it easier to delete or extract a feature.

### 97. When should you split a component?

When it does more than one thing (violates single responsibility), it's re-rendering for unrelated reasons (state colocation would fix it), it's reused or needs to be reused, or it's grown too large to reason about — a rough rule of thumb, not a hard rule.

### 98. What's the presentational/container pattern, and how do hooks change it?

The older pattern split components into **presentational** (pure UI) and **container** (data/logic) — this is largely replaced by hooks, where the "container" logic lives in a custom hook that any component can consume, blurring the old line. The modern equivalent is "smart hooks + dumb components": push data-fetching/business logic into custom hooks, keep components focused on rendering.

### 99. SSR vs CSR vs SSG — what are the trade-offs?

| | SSR (Server-Side Rendering) | CSR (Client-Side Rendering) | SSG (Static Site Generation) |
|---|---|---|---|
| HTML generated | per-request, on the server | in the browser, after JS loads | at build time |
| Time to first paint | fast (HTML ready immediately) | slow (blank until JS loads + runs) | fastest (pure static file, CDN-cacheable) |
| SEO | good | poor without extra work | good |
| Server load | higher (renders per request) | low (serves static bundle) | lowest (pre-built, cached) |
| Data freshness | always fresh | always fresh | stale until rebuild (or ISR/revalidation) |
| Use case | personalized/dynamic pages | dashboards/apps behind auth | marketing pages, blogs |

### 100. What is hydration, and what causes a hydration mismatch?

Hydration is the process of React "attaching" event listeners and internal state to server-rendered HTML on the client, making static markup interactive — without it, SSR output is just non-interactive HTML. A **hydration mismatch** (server HTML ≠ client's first render output, e.g. from `Date.now()` or `window` checks) causes React warnings and can force a full re-render, negating SSR's benefit.

### 101. How would you architect a large-scale React app from scratch?

Feature-based folder structure, a design system/shared component library, colocated state (avoid a single global store for everything), a data-fetching layer (React Query) separate from client UI state (Zustand/Context), route-based code splitting, TypeScript for contract safety across teams, and a clear boundary between server and client components if using a framework like Next.js.

---

## Must-Know Questions Checklist

### 1. Explain what JSX compiles to, and why `key` matters in lists

### 2. Function vs class components — why did hooks replace most class usage? What can ONLY class components still do?

### 3. Walk through a stale closure bug in `useEffect` and how to fix it

### 4. `useEffect` vs `useLayoutEffect` — when would you reach for each?

### 5. Explain React 18 automatic batching with a `setTimeout` example

### 6. `useMemo` vs `useCallback` vs `React.memo` — how do they work together, and when do you NOT need them?

### 7. Rules of Hooks — why can't hooks be called conditionally?

### 8. What triggers a re-render? Does a parent re-rendering always re-render its children?

### 9. Explain reconciliation and why array index as `key` is risky

### 10. Context re-render pitfalls — how do you avoid over-triggering consumers?

### 11. Redux (or Zustand) data flow — when would you reach for global state vs local state?

### 12. Controlled vs uncontrolled form inputs — trade-offs

### 13. What do error boundaries NOT catch, and why?

### 14. `useTransition`/`useDeferredValue` — what problem do they solve?

### 15. Why prefer React Query/SWR over fetching in `useEffect`? What race condition can raw `useEffect` fetching hit?

### 16. React Testing Library philosophy — why avoid testing implementation details?

### 17. SSR vs CSR vs SSG trade-offs, and what hydration is

### 18. How would you architect a large-scale React app (folder structure, state layers, code splitting)?
