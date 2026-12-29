# Final React Tutorial — Core React Learning & Revision Guide

![React](https://img.shields.io/badge/React-18%20%2F%2019-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Setup-Vite-646CFF?logo=vite&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

> A beginner-friendly, **100% Core React** tutorial and revision guide.
> Every core React concept is explained in plain English (**What is it?**), followed by a **short, easy example**, **key rules**, and **what changed from older React** so you never get confused by outdated tutorials.

---

## How to Use This Guide

* **Learning React?** Read straight from **Section 1 → Section 21**. Every example is intentionally short so you can grasp one idea at a time.
* **Revising fast?** Read the **What is it?** box of each section, scan **Section 22 (Old vs. Modern React)**, and finish with **Section 23 (Ultimate Revision Cheat Sheet)**.

---

## Table of Contents

### Part 1: React Core Basics
1. [What Is React & How It Works](#1-what-is-react--how-it-works)
2. [Project Setup with Vite](#2-project-setup-with-vite)
3. [JSX (JavaScript XML)](#3-jsx-javascript-xml)
4. [Components & Composition](#4-components--composition)
5. [Props & One-Way Data Flow](#5-props--one-way-data-flow)
6. [Conditional Rendering](#6-conditional-rendering)
7. [Lists & Keys](#7-lists--keys)
8. [Event Handling](#8-event-handling)

### Part 2: React Hooks & State (The Heart of React)
9. [What Are Hooks? (Start Here!)](#9-what-are-hooks-start-here)
10. [`useState` — Component Memory & Immutability](#10-usestate--component-memory--immutability)
11. [Lifting State Up & Single Source of Truth](#11-lifting-state-up--single-source-of-truth)
12. [Forms: Controlled vs. Uncontrolled Inputs](#12-forms-controlled-vs-uncontrolled-inputs)
13. [Component Lifecycle & `useEffect`](#13-component-lifecycle--useeffect)
14. [`useRef` — DOM Access & Silent Values](#14-useref--dom-access--silent-values)
15. [`useContext` — Sharing Data Without Prop Drilling](#15-usecontext--sharing-data-without-prop-drilling)
16. [`useReducer` — Managing Complex State](#16-usereducer--managing-complex-state)
17. [Performance Hooks: `React.memo`, `useMemo` & `useCallback`](#17-performance-hooks-reactmemo-usememo--usecallback)
18. [Other Core Hooks: `useId`, `useLayoutEffect`, `useTransition`, `useDeferredValue`](#18-other-core-hooks-useid-uselayouteffect-usetransition-usedeferredvalue)
19. [Custom Hooks — Reusing Stateful Logic](#19-custom-hooks--reusing-stateful-logic)

### Part 3: Built-in React Architecture & Modern React 19
20. [Core React Features: Fragments, Portals, `lazy` + `Suspense` & Error Boundaries](#20-core-react-features-fragments-portals-lazy--suspense--error-boundaries)
21. [Modern React 19 Core Features](#21-modern-react-19-core-features)

### Part 4: Evolution & Fast Revision
22. [How React Changed: Old Way vs. Modern Way](#22-how-react-changed-old-way-vs-modern-way)
23. [Ultimate Core React Revision Cheat Sheet](#23-ultimate-core-react-revision-cheat-sheet)

---

# Part 1: React Core Basics

---

## 1. What Is React & How It Works

**What is it?**
React is a JavaScript library for building user interfaces out of small, reusable pieces called **components**.

### Core Concepts
* **Declarative UI:** Instead of manually editing the DOM (`document.querySelector`, `.innerHTML`), you describe *what* the UI should look like for the current state. When state changes, React updates the screen automatically.
* **Component-Based:** Every piece of UI (button, navbar, card, modal) is an independent function that can be reused anywhere.
* **Virtual DOM & Reconciliation (Diffing):** React keeps a lightweight UI tree in memory. When state changes, React builds a new tree, compares it with the old one (**diffing**), and updates **only** the parts of the real browser DOM that actually changed.

### React's 3-Step Render Cycle
Every screen update in React follows three steps:

```mermaid
flowchart LR
    T["1. Trigger<br/>Initial load or state updates"] --> R["2. Render<br/>React calls your component functions<br/>and compares Virtual DOM trees"] --> C["3. Commit<br/>React applies only the needed<br/>changes to the Real DOM"]
```

### Entry Point (`createRoot`) & `<StrictMode>`
React mounts your entire app into a single HTML element (usually `<div id="root"></div>`):

```jsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import App from './App.jsx';

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

* **`<StrictMode>`:** A development-only helper that intentionally runs renders and effects twice to help catch bugs (like missing cleanups or impure logic). It does nothing in production.

> **What Changed in React:**
> * **React 18+:** Replaced the old `ReactDOM.render(<App />, rootEl)` with `createRoot(rootEl).render(<App />)` to enable concurrent rendering features.

---

## 2. Project Setup with Vite

**What is it?**
**Vite** is the fast, modern build tool and local development server used to create and run React projects. It starts almost instantly and updates your browser live as soon as you save a file (**Hot Module Replacement**).

### Prerequisite
Make sure **Node.js (v20+)** is installed. Check in your terminal:
```bash
node -v
npm -v
```

### Step-by-Step: Create & Run a React App

```bash
# 1. Create a new React project (use --template react-ts for TypeScript)
npm create vite@latest my-react-app -- --template react

# 2. Move into the project folder
cd my-react-app

# 3. Install dependencies
npm install

# 4. Start the development server
npm run dev
```

After running `npm run dev`, open the local URL shown in your terminal (usually **`http://localhost:5173`**). Edit `src/App.jsx`, hit save, and your browser updates immediately!

### Useful Commands

| Command | What It Does |
| :--- | :--- |
| `npm run dev` | Starts the local dev server with instant live reload |
| `npm run build` | Creates an optimized production bundle inside the `dist/` folder |
| `npm run preview` | Previews the production `dist/` build locally before deploying |

### Project Folder Structure (The Files That Matter)

```text
my-react-app/
├── index.html          # The single HTML page containing <div id="root"></div>
├── public/             # Static assets served as-is (e.g., /favicon.ico)
├── src/
│   ├── main.jsx        # Entry point: mounts <App /> into #root
│   ├── App.jsx         # Your main root component (start editing here!)
│   ├── index.css       # Global CSS styles
│   └── components/     # Create this folder for your reusable components
├── package.json        # Project dependencies & npm scripts
└── vite.config.js      # Vite configuration
```

> **What Changed in React:**
> * **Old Way:** Tutorials used `npx create-react-app my-app` (CRA), which is now **deprecated** and slow to start.
> * **Modern Way:** Use **Vite** (`npm create vite@latest`) for standalone React apps, or a full-stack React framework like **Next.js** when you need server-side rendering.

---

## 3. JSX (JavaScript XML)

**What is it?**
**JSX** is a syntax extension that lets you write HTML-like tags inside JavaScript. Behind the scenes, React compiles JSX into plain JavaScript objects describing the UI.

### Short Example

```jsx
function Greeting() {
  const name = 'Sara';
  return (
    <div className="box">
      <h1>Hello, {name.toUpperCase()}!</h1>
      <p>2 + 2 = {2 + 2}</p>
    </div>
  );
}
```

### The 6 Rules of JSX
1. **Return ONE root element:** Wrap sibling tags in a parent element or a Fragment (`<>...</>`).
2. **Close every tag:** Self-closing tags must end with `/>` (`<img />`, `<input />`, `<br />`).
3. **Use `camelCase` & avoid JS reserved words:** `class` → `className`, `for` → `htmlFor`, `onclick` → `onClick`.
4. **Embed JS expressions with `{}`:** Variables, math, ternaries, and `.map()` work inside `{}`. Statements (`if`, `for`) do not.
5. **Comments:** `{/* This is a JSX comment */}`.
6. **Ignored values:** `true`, `false`, `null`, and `undefined` render nothing — **except `0`**, which renders `"0"` on screen!

> **What Changed in React:**
> * **React 17+:** You no longer need `import React from 'react'` at the top of every file just to write JSX (the modern JSX transform handles it automatically).

---

## 4. Components & Composition

**What is it?**
A **Component** is a JavaScript function that starts with a **Capital Letter** (`PascalCase`), takes `props` as input, and returns JSX.

### Short Example

```jsx
function WelcomeButton() {
  return <button>Click Me</button>;
}

function App() {
  return (
    <div>
      <h1>My App</h1>
      <WelcomeButton />
      <WelcomeButton />
    </div>
  );
}
```

### Component Composition (`children` prop)
Anything you put *between* a component's opening and closing tags is automatically passed in as the special **`children`** prop. This lets you create reusable wrappers (cards, modals, layouts):

```jsx
function Card({ title, children }) {
  return (
    <div className="card">
      <h3>{title}</h3>
      {children}
    </div>
  );
}

// Usage:
<Card title="Notice">
  <p>This paragraph is passed as children!</p>
</Card>
```

### Key Rules
* Always name components in **`PascalCase`** (`UserCard`). Lowercase tags (`<div>`) are treated as native HTML.
* **Keep components pure:** Given the same props and state, a component should always return the same JSX and never modify outside variables during render.

> **What Changed in React:**
> * **Before React 16.8:** Interactive components had to be written as ES6 **Class Components** (`class App extends React.Component { render() { ... } }`). Today, **Function Components** are the standard for everything.

---

## 5. Props & One-Way Data Flow

**What is it?**
**Props** (*properties*) are read-only inputs passed from a **parent** component down to a **child** component—just like function arguments.

### Short Example

```jsx
// Child receives props (destructured with a default value)
function UserBadge({ name, role = 'Member', onSelect }) {
  return (
    <button onClick={() => onSelect(name)}>
      {name} ({role})
    </button>
  );
}

// Parent passes data DOWN and a callback function to receive events UP
function App() {
  return <UserBadge name="Ali" onSelect={(n) => alert(`Selected ${n}`)} />;
}
```

### Key Rules
* **One-Way Data Flow:** Data flows **Parent → Child**.
* **Read-Only (Immutable):** A child must **never** change its own props (`props.name = 'X'` ❌).
* **Child → Parent Communication:** Pass a **callback function** as a prop; the child calls it to notify the parent.
* **Forwarding extra props:** `function MyButton({ children, ...rest }) { return <button {...rest}>{children}</button>; }`

> **What Changed in React:**
> * **React 19:** `Component.defaultProps` and runtime `PropTypes` were removed for function components. Use standard JavaScript default parameters (`role = 'Member'`) instead.

---

## 6. Conditional Rendering

**What is it?**
Showing different UI depending on a condition using standard JavaScript.

### 4 Short Patterns

```jsx
// 1. Early return (best for loading / auth guards)
function Profile({ user }) {
  if (!user) return <p>Please log in.</p>;
  return <h1>Hello, {user.name}</h1>;
}

// 2. Ternary (? :) — choose between two elements
<button>{isOnline ? 'Go Offline' : 'Go Online'}</button>

// 3. Logical AND (&&) — show something or nothing
// ✅ Always use a boolean (> 0) so React doesn't print "0"!
{notifications.length > 0 && <span>{notifications.length} new</span>}

// 4. Returning null — renders nothing cleanly
if (!isVisible) return null;
```

---

## 7. Lists & Keys

**What is it?**
Use JavaScript's `.map()` to turn an array of data into a list of React elements. Every item in that list needs a unique **`key`** prop.

### Short Example

```jsx
const fruits = [
  { id: 'f1', name: 'Apple' },
  { id: 'f2', name: 'Mango' }
];

function FruitList() {
  return (
    <ul>
      {fruits.map((fruit) => (
        <li key={fruit.id}>{fruit.name}</li>
      ))}
    </ul>
  );
}
```

### Key Rules for `key`
* **Why `key` exists:** Keys tell React which item matches which DOM node across re-renders (so deleting or sorting doesn't break animations, focus, or local state).
* **Put `key` on the outermost element** returned directly inside `.map()`.
* **Use a stable, unique ID** (database ID or `crypto.randomUUID()` created when adding the item).
* **Avoid `key={index}`** on lists that can add, delete, or reorder items (indices shift and confuse React).
* **Never use `key={Math.random()}`** (destroys and recreates the component on every render).
* `key` is reserved by React—it is **not** readable inside the child via `props.key`.

---

## 8. Event Handling

**What is it?**
React lets you respond to user actions using `camelCase` event props (`onClick`, `onChange`, `onSubmit`, `onKeyDown`). React passes a cross-browser **SyntheticEvent** object (`e`) to your handler.

### Short Example

```jsx
function ActionButtons() {
  function handleSave() {
    console.log('Saved!');
  }

  function handleDelete(id) {
    console.log('Deleted:', id);
  }

  return (
    <div>
      {/* ✅ Pass function reference (do NOT call handleSave() here!) */}
      <button onClick={handleSave}>Save</button>

      {/* ✅ Wrap in arrow function when passing arguments */}
      <button onClick={() => handleDelete(7)}>Delete #7</button>
    </div>
  );
}
```

### Key Event Methods
* **`e.preventDefault()`:** Stops the browser's default action (e.g., prevents `<form>` submit from reloading the page).
* **`e.stopPropagation()`:** Stops a click event from bubbling up to a parent element's `onClick`.

---

# Part 2: React Hooks & State (The Heart of React)

---

## 9. What Are Hooks? (Start Here!)

**What is a Hook?**
A **Hook** is a special built-in React function (always starting with **`use`**, like `useState`, `useEffect`, `useRef`) that lets a function component **"hook into"** React features such as memory (state), lifecycle events, DOM references, and shared context.

### Why Do Hooks Exist?
Before **React 16.8**, function components could only display props—they had **no state** and **no lifecycle**. If you needed interactivity, you had to convert your function into a verbose **Class Component** (`this.state`, `this.setState`, `this.handleClick.bind(this)`). Hooks made function components able to do *everything* cleanly and made stateful logic easy to reuse.

### Short Example of a Hook in Action

```jsx
import { useState } from 'react'; // 1. Import a Hook

function LikeButton() {
  const [likes, setLikes] = useState(0); // 2. Call the Hook at the top level

  return <button onClick={() => setLikes(likes + 1)}>❤️ {likes}</button>;
}
```
Here, `useState(0)` hooks into React's memory so `likes` survives re-renders and updates the screen whenever `setLikes` is called.

### The Two Rules of Hooks (Mandatory!)
1. **Only call Hooks at the top level** — never inside `if`, `for`, or nested functions. *(React tracks hooks by the exact order they are called on every render.)*
2. **Only call Hooks inside React function components or Custom Hooks** — never inside normal JS utility functions.

---

## 10. `useState` — Component Memory & Immutability

**What is it?**
`useState` gives a component **private state (memory)**. Unlike normal local variables (which reset on every render), changing state with its setter function tells React to **re-render** the component with the new value.

### Short Example

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount((prev) => prev + 1)}>+1</button>
    </div>
  );
}
```

### State vs. Props vs. Regular Variables

| Feature | Regular Variable (`let x`) | Props | State (`useState`) |
| :--- | :--- | :--- | :--- |
| Owned by | Current render only | Parent component | This component |
| Survives re-renders? | No (resets every render) | Yes (from parent) | **Yes** |
| Can component change it? | Yes (but won't update UI) | **No** (read-only) | **Yes** (via setter → updates UI) |

### 4 Essential `useState` Rules

1. **Updates Are Batched Snapshots — Use `(prev) => ...` When Depending on Previous State:**
   ```jsx
   // ❌ Adds only 1 (all read the same snapshot)
   setCount(count + 1);
   setCount(count + 1);

   // ✅ Adds 2 (each receives the latest queued value)
   setCount((prev) => prev + 1);
   setCount((prev) => prev + 1);
   ```

2. **Never Mutate Objects or Arrays Directly (Immutability):**
   React checks if state changed using `Object.is` (reference equality). Mutating an array/object in place (`arr.push(x)`) keeps the exact same memory reference, so React **skips re-rendering**! Always pass a **new copy**:
   ```jsx
   // Object update
   setUser((prev) => ({ ...prev, name: 'Nadia' }));

   // Array add / delete / update
   setItems((prev) => [...prev, newItem]);
   setItems((prev) => prev.filter((item) => item.id !== id));
   setItems((prev) => prev.map((item) => item.id === id ? { ...item, done: true } : item));
   ```

3. **Lazy Initial State:** If computing the initial value is expensive (e.g., reading `localStorage`), pass a function so it runs only once on mount:
   ```jsx
   const [theme, setTheme] = useState(() => localStorage.getItem('theme') || 'light');
   ```

4. **Don't Store Derived State:** If a value can be calculated from existing state/props, compute it directly during render instead of adding extra `useState`:
   ```jsx
   const [items, setItems] = useState([]);
   const total = items.length; // ✅ Computed directly — never out of sync
   ```

---

## 11. Lifting State Up & Single Source of Truth

**What is it?**
When two sibling components need to stay in sync on the same data, **move ("lift") the `useState` up** to their closest common parent. The parent owns the **Single Source of Truth**, passes data **down** via props, and receives change requests **up** via callback props.

```mermaid
flowchart TB
    P["Parent Component<br/>Owns State: text"]
    C1["Child A (Input)"]
    C2["Child B (Preview)"]
    P -->|"prop: text & onChange"| C1
    P -->|"prop: text"| C2
    C1 -.->|"calls onChange(newText)"| P
```

### Short Example

```jsx
function SearchInput({ text, onChange }) {
  return <input value={text} onChange={(e) => onChange(e.target.value)} />;
}

function SearchPreview({ text }) {
  return <p>Searching for: {text}</p>;
}

function App() {
  const [text, setText] = useState(''); // Lifted to common parent
  return (
    <>
      <SearchInput text={text} onChange={setText} />
      <SearchPreview text={text} />
    </>
  );
}
```

> **Mistake to Avoid:** Do **not** copy a prop into a child's local `useState(props.value)`. If the parent updates the value later, the child's copy goes out of sync!

---

## 12. Forms: Controlled vs. Uncontrolled Inputs

**What is it?**
React has two ways to handle form inputs:
* **Controlled:** React `useState` controls the input's value (`value` + `onChange`).
* **Uncontrolled:** The browser DOM holds the value, and you read it on submit (`FormData` or `useRef`).

### Short Examples

```jsx
// 1. Controlled Input (recommended when you need live validation or instant UI sync)
function ControlledForm() {
  const [email, setEmail] = useState('');
  return (
    <input
      value={email}
      onChange={(e) => setEmail(e.target.value)}
      placeholder="Email"
    />
  );
}

// 2. Uncontrolled Form (simpler for basic submit-only forms; required for <input type="file" />)
function UncontrolledForm() {
  function handleSubmit(e) {
    e.preventDefault();
    const data = new FormData(e.currentTarget);
    console.log(data.get('query'));
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="query" defaultValue="" />
      <button type="submit">Search</button>
    </form>
  );
}
```

---

## 13. Component Lifecycle & `useEffect`

**What is it?**
Every React component has a **3-phase lifecycle** (just like a human life):

```mermaid
flowchart LR
    M["1. Mount<br/>Component appears on screen"] --> U["2. Update<br/>State or props change"] --> UM["3. Unmount<br/>Component is removed"]
```

**`useEffect`** lets you synchronize your component with **external systems** (side effects)—things outside React's rendering, like timers (`setInterval`), browser events (`window.addEventListener`), `document.title`, or fetching data.

### Short Example (With Cleanup)

```jsx
import { useEffect, useState } from 'react';

function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const id = setInterval(() => setSeconds((s) => s + 1), 1000);

    // Cleanup function: stops timer when component unmounts
    return () => clearInterval(id);
  }, []); // [] = run once on Mount

  return <p>Elapsed: {seconds}s</p>;
}
```

### The Dependency Array (How `useEffect` Decides When to Run)

| Dependency Array | When It Runs | Common Use |
| :--- | :--- | :--- |
| **`[]` (empty)** | Once on **Mount** (cleanup runs on **Unmount**) | Timers, window listeners, initial fetch |
| **`[query]`** | On **Mount** + whenever `query` changes (**Update**) | Re-fetching or syncing when a value changes |
| **Omitted** | After **every single render** | Rarely needed; easy source of infinite loops! |

### Key Rules & Pitfalls
* **Infinite Loop Warning:** Updating a state variable inside `useEffect` without the right dependency array causes an infinite loop (*render → effect → setState → render...*).
* **Never write `useEffect(async () => ...)`:** An `async` function returns a Promise instead of a cleanup function. Define an inner `async function` inside the effect and call it (and cancel stale fetches with `AbortController` in the cleanup!).
* **When NOT to use `useEffect`:**
  * Filtering/sorting data for display → Calculate directly during render.
  * Handling a button click or form submit → Put that logic inside the event handler, not `useEffect`.

> **What Changed in React:**
> * **Old Class Components:** Required 3 separate lifecycle methods (`componentDidMount`, `componentDidUpdate`, `componentWillUnmount`).
> * **Modern React:** `useEffect` unifies all three into one place (setup + dependency array + cleanup return function).

---

## 14. `useRef` — DOM Access & Silent Values

**What is it?**
`useRef(initialValue)` returns a persistent object `{ current: initialValue }` that **survives re-renders**—and changing `ref.current` does **NOT** trigger a re-render.

### Two Short Examples

```jsx
// 1. Accessing a real DOM element (focus, scroll, measure, play video)
function FocusBox() {
  const inputRef = useRef(null);
  return (
    <>
      <input ref={inputRef} />
      <button onClick={() => inputRef.current.focus()}>Focus</button>
    </>
  );
}

// 2. Storing a silent mutable value across renders (e.g., render count or timer ID)
function ClickTracker() {
  const clicksRef = useRef(0);
  function handleClick() {
    clicksRef.current += 1; // Updates silently — no re-render!
    console.log('Total clicks:', clicksRef.current);
  }
  return <button onClick={handleClick}>Track Silently</button>;
}
```

### `useState` vs. `useRef`

| Feature | `useState` | `useRef` |
| :--- | :--- | :--- |
| Survives re-renders? | Yes | Yes |
| Triggers re-render on change? | **Yes** | **No** |
| Best for | Data shown in the UI | DOM elements, timer IDs, previous values |

> **What Changed in React:**
> * **React 19:** You can now pass `ref` to your own function components as a normal prop (`function CustomInput({ ref }) { return <input ref={ref} />; }`). You no longer need the old **`forwardRef`** wrapper!

---

## 15. `useContext` — Sharing Data Without Prop Drilling

**What is it?**
Passing the same prop (like `theme` or `currentUser`) through 4–5 middle components that don't even use it is called **prop drilling**. **Context** lets a parent broadcast a value so *any* nested child can read it directly with **`useContext`**.

### Short Example

```jsx
import { createContext, useContext } from 'react';

// 1. Create Context
const ThemeContext = createContext('light');

// 2. Read it in any deep child (no props needed!)
function ThemeLabel() {
  const theme = useContext(ThemeContext);
  return <p>Active theme: {theme}</p>;
}

// 3. Provide a value from a parent
function App() {
  return (
    <ThemeContext value="dark">
      <ThemeLabel />
    </ThemeContext>
  );
}
```

> **What Changed in React:**
> * **React 19:** You can render `<ThemeContext value="dark">` directly instead of the older `<ThemeContext.Provider value="dark">` syntax (`.Provider` still works in older codebases).

---

## 16. `useReducer` — Managing Complex State

**What is it?**
`useReducer` is an alternative to `useState` for complex state with multiple actions. Instead of scattering many `setState` calls everywhere, you put all update rules in one pure **reducer function**: `(state, action) => newState`, and trigger updates with `dispatch(action)`.

### Short Example

```jsx
import { useReducer } from 'react';

function reducer(state, action) {
  switch (action.type) {
    case 'inc':   return { count: state.count + 1 };
    case 'reset': return { count: 0 };
    default:      return state;
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, { count: 0 });
  return (
    <>
      <p>{state.count}</p>
      <button onClick={() => dispatch({ type: 'inc' })}>+1</button>
      <button onClick={() => dispatch({ type: 'reset' })}>Reset</button>
    </>
  );
}
```

* **When to use `useReducer` over `useState`:** Multiple related state fields that change together, or complex transitions where named actions (`'add'`, `'delete'`, `'reset'`) make code cleaner.

---

## 17. Performance Hooks: `React.memo`, `useMemo` & `useCallback`

**What are they?**
By default, when a parent re-renders, all of its children re-render too, and all functions/calculations inside the component run again. Usually this is fast enough—but for heavy work, React provides **memoization** (caching) tools:

### 3 Short Examples

```jsx
// 1. React.memo — skip re-rendering a child if its props didn't change
const HeavyCard = React.memo(function HeavyCard({ title }) {
  return <h2>{title}</h2>;
});

// 2. useMemo — cache an expensive CALCULATED VALUE until [items, query] change
const visibleItems = useMemo(
  () => items.filter((item) => item.includes(query)),
  [items, query]
);

// 3. useCallback — cache a FUNCTION REFERENCE (often paired with React.memo)
const handleSelect = useCallback((id) => {
  console.log('Picked:', id);
}, []);
```

### Quick Difference
* **`React.memo`** caches a **Component**.
* **`useMemo`** caches a **Value**.
* **`useCallback`** caches a **Function**.

> **What Changed in React:**
> * **React 19 Compiler:** Previously, developers had to manually add `React.memo`, `useMemo`, and `useCallback` to optimize slow trees. The **React Compiler** automatically optimizes components at build time—so only add manual memoization when you actually measure a slowdown!

---

## 18. Other Core Hooks: `useId`, `useLayoutEffect`, `useTransition`, `useDeferredValue`

These four built-in React hooks solve specific core UI problems:

### 1. `useId` — Unique Accessible HTML IDs
Generates a guaranteed-unique ID to connect `<label htmlFor>` and `<input id>` (never use `useId` for list `key`s):
```jsx
function EmailInput() {
  const id = useId();
  return <><label htmlFor={id}>Email</label><input id={id} /></>;
}
```

### 2. `useLayoutEffect` — Measure DOM Before Browser Paints
Identical to `useEffect`, except it runs **synchronously right before the browser paints** the screen. Use it only when measuring element sizes/positions (like positioning a tooltip) to prevent visual flicker. Prefer `useEffect` 99% of the time.

### 3. `useTransition` — Keep UI Responsive During Slow State Updates
Marks a non-urgent state update (like filtering 10,000 rows) as a "transition" so typing in an input never freezes:
```jsx
const [isPending, startTransition] = useTransition();

function handleType(value) {
  setInput(value); // Urgent: update input immediately
  startTransition(() => setFilteredQuery(value)); // Non-urgent: can wait
}
```

### 4. `useDeferredValue` — Defer a Slow Value
Similar to `useTransition`, but used when you receive a value (like a prop) and want React to lag behind updating a heavy child while the user keeps typing:
```jsx
const deferredQuery = useDeferredValue(query);
return <HeavyList query={deferredQuery} />;
```

---

## 19. Custom Hooks — Reusing Stateful Logic

**What is it?**
A **Custom Hook** is just a JavaScript function you write whose name starts with **`use`** and calls other React hooks inside it. It lets you share **stateful logic** across multiple components—and each component calling it gets its **own independent state**.

### Short Example

```jsx
import { useState } from 'react';

// Custom Hook: reusable toggle logic
function useToggle(initial = false) {
  const [isOpen, setIsOpen] = useState(initial);
  const toggle = () => setIsOpen((prev) => !prev);
  return [isOpen, toggle];
}

// Used cleanly in any component
function FAQItem() {
  const [isOpen, toggle] = useToggle(false);
  return (
    <div>
      <button onClick={toggle}>What is React?</button>
      {isOpen && <p>A JavaScript library for building UIs.</p>}
    </div>
  );
}
```

---

# Part 3: Built-in React Architecture & Modern React 19

---

## 20. Core React Features: Fragments, Portals, `lazy` + `Suspense` & Error Boundaries

### 1. Fragments (`<>...</>` and `<Fragment>`)
Group multiple elements without adding an unnecessary wrapper `<div>` to the DOM. Use the full `<Fragment key={item.id}>` syntax when you need a `key` inside `.map()`:
```jsx
import { Fragment } from 'react';

items.map((item) => (
  <Fragment key={item.id}>
    <dt>{item.term}</dt>
    <dd>{item.meaning}</dd>
  </Fragment>
));
```

### 2. Portals (`createPortal`)
**What is it?** Renders a child's HTML into a **different DOM node** outside its parent (like `document.body`), while keeping React state, context, and event bubbling intact. Essential for **modals, dialogs, and tooltips** that shouldn't be clipped by a parent's `overflow: hidden`.

```jsx
import { createPortal } from 'react-dom';

function Modal({ children }) {
  return createPortal(<div className="modal">{children}</div>, document.body);
}
```

### 3. Code Splitting (`React.lazy` & `<Suspense>`)
**What is it?** Loads heavy components only when the user actually visits them, while `<Suspense>` displays a fallback loader while waiting:

```jsx
import { lazy, Suspense } from 'react';

const SettingsPage = lazy(() => import('./SettingsPage'));

function App() {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <SettingsPage />
    </Suspense>
  );
}
```

### 4. Error Boundaries
**What is it?** If a component throws an error while rendering, the whole React screen goes blank unless an **Error Boundary** catches it and shows a fallback UI. *(Error Boundaries are the one remaining case where React still uses a Class Component—or a small helper like `react-error-boundary`.)*

```jsx
import { Component } from 'react';

class ErrorBoundary extends Component {
  state = { hasError: false };
  static getDerivedStateFromError() { return { hasError: true }; }

  render() {
    if (this.state.hasError) return <h2>Something went wrong.</h2>;
    return this.props.children;
  }
}
```
*(Error Boundaries catch render errors—handle click/async errors with regular `try/catch`.)*

---

## 21. Modern React 19 Core Features

React 19 added major built-in improvements that simplify everyday React code:

### 1. The `use()` API
Reads a **Promise** (integrating with `<Suspense>`) or a **Context**. Unlike normal hooks, **`use()` can be called inside `if` statements and loops!**
```jsx
import { use } from 'react';

function Banner({ showTheme }) {
  if (showTheme) {
    const theme = use(ThemeContext); // Allowed with use()!
    return <p>Theme: {theme}</p>;
  }
  return null;
}
```

### 2. Form Actions (`useActionState` & `useFormStatus`)
Pass an async function directly to `<form action={...}>`—React automatically manages pending states, errors, and form resets:
```jsx
import { useActionState } from 'react';

function NameForm() {
  const [message, submitAction, isPending] = useActionState(async (prev, formData) => {
    const name = formData.get('name');
    return `Saved ${name}!`;
  }, '');

  return (
    <form action={submitAction}>
      <input name="name" required />
      <button disabled={isPending}>{isPending ? 'Saving...' : 'Save'}</button>
      {message && <p>{message}</p>}
    </form>
  );
}
```
* **`useFormStatus()`:** Lets a child submit button check `const { pending } = useFormStatus();` from its nearest parent `<form>` without passing props down.

### 3. `useOptimistic`
Immediately shows the expected result on screen while a slow server update is still running—and automatically rolls back if the request fails:
```jsx
const [optimisticLikes, addOptimisticLike] = useOptimistic(
  likes,
  (current, amount) => current + amount
);
```

### 4. Built-in Document Metadata
Render `<title>` and `<meta>` directly inside any component—React automatically hoists them into `<head>`:
```jsx
function AboutPage() {
  return (
    <>
      <title>About Us</title>
      <h1>About</h1>
    </>
  );
}
```

---

# Part 4: Evolution & Fast Revision

---

## 22. How React Changed: Old Way vs. Modern Way

If you watch older tutorials or read legacy codebases, you will see older React patterns. Here is every major change in one place:

| Feature | Old React Way | Modern React Way (React 18 / 19) |
| :--- | :--- | :--- |
| **App Entry Point** | `ReactDOM.render(<App />, el)` | `createRoot(el).render(<App />)` |
| **Project Setup** | `npx create-react-app` *(deprecated)* | `npm create vite@latest` (or Next.js) |
| **JSX Import** | `import React from 'react'` in every file | Automatic — no import needed for JSX |
| **Components** | `class App extends Component { render() {} }` | `function App() { return ... }` |
| **State** | `this.state = {}` + `this.setState({})` | `useState()` / `useReducer()` |
| **Lifecycle** | `componentDidMount`, `componentDidUpdate`, `componentWillUnmount` | `useEffect(() => { ...; return cleanup; }, [deps])` |
| **Event `this` Binding** | `this.fn = this.fn.bind(this)` or arrow methods | Plain functions inside function components |
| **Default Props** | `MyComp.defaultProps = { color: 'blue' }` *(removed in R19)* | JS default parameters: `function MyComp({ color = 'blue' })` |
| **Prop Validation** | `PropTypes` *(removed in R19)* | TypeScript |
| **Passing `ref`** | `forwardRef((props, ref) => ...)` | `ref` as a regular prop: `function Input({ ref })` |
| **Context Provider** | `<MyContext.Provider value={x}>` | `<MyContext value={x}>` *(R19 shorthand)* |
| **Memoization** | Manual `React.memo` / `useMemo` / `useCallback` everywhere | **React 19 Compiler** (automatic optimization) |
| **Async Forms** | Manual `useState` for `isLoading` + `onSubmit` | `<form action={fn}>`, `useActionState`, `useFormStatus` |

### Quick Legacy vs. Modern Comparison (Counter)

```jsx
// OLD: Class Component
class Counter extends React.Component {
  state = { count: 0 };
  inc = () => this.setState({ count: this.state.count + 1 });
  render() {
    return <button onClick={this.inc}>{this.state.count}</button>;
  }
}

// MODERN: Function Component + Hook
function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount((c) => c + 1)}>{count}</button>;
}
```

---

## 23. Ultimate Core React Revision Cheat Sheet

### 1. Core React in 5 Sentences
1. A **Component** is a `PascalCase` function that takes **Props** and returns **JSX**.
2. **Props** flow one way (Parent → Child) and are read-only; children talk back via **callback props**.
3. **State** (`useState`) is a component's memory; updating it immutably triggers a **re-render** and updates only the changed DOM via the **Virtual DOM**.
4. **Hooks** (`use*`) plug function components into React features—always call them at the **top level**.
5. **`useEffect`** syncs with the outside world (timers, listeners, APIs) and cleans up after itself.

### 2. Which Hook Should I Use?

| Need | Hook | Triggers Re-Render? |
| :--- | :--- | :--- |
| Store UI data that changes | **`useState`** | Yes |
| Complex state with many actions | **`useReducer`** | Yes |
| Run side effects (timers, listeners, fetch) | **`useEffect`** | No (runs after render) |
| Access a DOM element or store a silent value | **`useRef`** | No |
| Share data deeply without prop drilling | **`useContext`** | Yes (when value changes) |
| Cache a slow calculated value | **`useMemo`** | No |
| Cache a function reference | **`useCallback`** | No |
| Generate unique accessible IDs | **`useId`** | No |
| Measure DOM before browser paints | **`useLayoutEffect`** | No (runs before paint) |
| Keep UI snappy during heavy updates | **`useTransition` / `useDeferredValue`** | Yes |
| Handle async form actions (React 19) | **`useActionState` / `useFormStatus`** | Yes |
| Instant UI update before server replies (R19) | **`useOptimistic`** | Yes |

### 3. Immutable State One-Liners

| Operation | Pattern |
| :--- | :--- |
| Update object field | `setObj((prev) => ({ ...prev, key: value }))` |
| Add to array | `setArr((prev) => [...prev, newItem])` |
| Remove from array | `setArr((prev) => prev.filter((item) => item.id !== id))` |
| Update one array item | `setArr((prev) => prev.map((item) => item.id === id ? { ...item, done: true } : item))` |
| Sort array safely | `setArr((prev) => [...prev].sort(compareFn))` |

### 4. Top 12 Common React Mistakes & Instant Fixes

| # | Mistake | Fix |
| :--- | :--- | :--- |
| **1** | Mutating state directly (`arr.push(x)`, `obj.a = 1`) | Always create a new copy (`[...arr, x]`, `{ ...obj, a: 1 }`). |
| **2** | Calling handler on render (`onClick={fn()}`) | Pass a reference (`onClick={fn}` or `onClick={() => fn(id)}`). |
| **3** | Copying props into child `useState(props.val)` | Read `props` directly or lift state up to the parent. |
| **4** | Using `class` / `for` in JSX | Use `className` and `htmlFor`. |
| **5** | Using `key={index}` on dynamic lists | Use a stable unique ID (`item.id` or `crypto.randomUUID()`). |
| **6** | Printing `"0"` with `{items.length && <List />}` | Write `{items.length > 0 && <List />}`. |
| **7** | Infinite `useEffect` loop | Provide the right dependency array (`[]` or `[dep]`). |
| **8** | Writing `useEffect(async () => ...)` | Define an inner `async function` inside `useEffect` and call it. |
| **9** | Stale state on back-to-back updates | Use functional updater: `setCount((prev) => prev + 1)`. |
| **10** | Calling Hooks inside `if` / loops | Always call Hooks at the top level of the component. |
| **11** | Forgetting `e.preventDefault()` on forms | Call `e.preventDefault()` inside `onSubmit`. |
| **12** | Storing derived data in extra `useState` | Compute derived values directly during render. |

---

## License

This guide is open-source and available under the [MIT License](LICENSE).
