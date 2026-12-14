# 200 React.js Interview Questions and Answers

This is a complete React.js interview preparation guide covering Beginner, Intermediate, Advanced, and Practical React concepts.

The answers are written in clear, professional English so you can use them in real technical interviews. Code examples are included where necessary.

Topics covered:

|Level|Questions|Topics|
|---|---|---|
|Beginner|1–40|React fundamentals, JSX, components, props, state|
|Intermediate|41–90|Hooks, events, forms, rendering, lifecycle|
|Advanced|91–140|Performance, optimization, reconciliation, architecture|
|React Ecosystem|141–170|React Router, Redux, Context API, TypeScript|
|Practical & Scenario-Based|171–200|API integration, debugging, security, real projects|

# React.js Interview Questions and Answers (200)

## Part 1: React Fundamentals (1–40)

### 1. What is React?

React is an open-source JavaScript library developed by Meta for building user interfaces. It uses reusable components to create interactive applications.

### 2. Why do we use React?

React helps developers build reusable, maintainable, and interactive user interfaces. It also provides efficient UI updates through its rendering system.

### 3. Is React a framework or a library?

React is a JavaScript library, not a complete framework. It primarily handles the UI layer.

### 4. What are the main features of React?

- Component-based architecture
    
- JSX
    
- Virtual DOM
    
- One-way data flow
    
- Hooks
    
- Reusable components
    
- Declarative UI
    

### 5. What is JSX?

JSX stands for JavaScript XML. It allows us to write HTML-like syntax inside JavaScript.

```
const element = <h1>Hello React</h1>;
```

JSX is transformed into JavaScript using tools such as Babel or the React compiler toolchain.

### 6. Can we use React without JSX?

Yes. We can use React without JSX by writing JavaScript with `React.createElement()`.

```
const element = React.createElement(
  'h1',
  null,
  'Hello React'
);
```

### 7. What is a component in React?

A component is a reusable, independent piece of UI. It can contain JavaScript logic and return JSX.

```
function Welcome() {
  return <h1>Welcome</h1>;
}
```

### 8. What are the types of components in React?

Historically, React components are classified as:

- Functional components
    
- Class components
    

Modern React development primarily uses functional components.

### 9. What is a functional component?

A functional component is a JavaScript function that returns React elements.

```
function App() {
  return <h1>Hello World</h1>;
}
```

### 10. What is a class component?

A class component is an ES6 class that extends `React.Component` and implements a `render()` method.

```
class App extends React.Component {
  render() {
    return <h1>Hello World</h1>;
  }
}
```

### 11. What is the difference between functional and class components?

Functional components use JavaScript functions and Hooks. Class components use ES6 classes, lifecycle methods, and `this.state`.

Functional components are preferred in modern React.

### 12. What are props in React?

Props are read-only inputs passed from a parent component to a child component.

```
function User({ name }) {
  return <h2>{name}</h2>;
}

function App() {
  return <User name="Atiar" />;
}
```

### 13. Can we modify props?

No. Props should be treated as read-only. A child component should not directly modify its parent's props.

### 14. What is state in React?

State is data managed by a component that can change over time. When state changes, React can render the component again.

### 15. What is the difference between props and state?

|Props|State|
|---|---|
|Passed by parent|Managed by component|
|Read-only|Updated through setters|
|Used for communication|Used for dynamic data|
|Controlled externally|Controlled internally|

### 16. What is the Virtual DOM?

The Virtual DOM is a lightweight JavaScript representation of the UI. React uses it to calculate what needs to change in the rendered interface.

### 17. What is the Real DOM?

The Real DOM is the browser's actual Document Object Model. It represents the webpage elements and their structure.

### 18. What is the difference between Virtual DOM and Real DOM?

The Real DOM represents the actual webpage. The Virtual DOM represents the UI in JavaScript, allowing React to calculate and apply necessary updates.

### 19. What is reconciliation in React?

Reconciliation is the process React uses to compare a new UI description with the previous one and determine the updates needed.

### 20. What is declarative programming?

Declarative programming describes what the UI should look like based on the current data, rather than manually specifying every DOM operation.

### 21. What is imperative programming?

Imperative programming describes the exact steps needed to perform an operation.

For example, directly selecting an HTML element and changing its text using JavaScript.

### 22. What is one-way data binding?

One-way data flow means data generally moves from parent components to child components through props.

### 23. What is component reusability?

Component reusability means creating a component once and using it in multiple places.

For example, a reusable Button component.

### 24. What is a Fragment in React?

A Fragment allows us to group multiple elements without creating an additional DOM element.

```
function App() {
  return (
    <>
      <h1>Hello</h1>
      <p>Welcome</p>
    </>
  );
}
```

### 25. What is the purpose of `key` in React?

A key helps React identify elements in a list between renders. It helps React correctly track inserted, removed, or reordered elements.

### 26. Why should we not use array indexes as keys?

Array indexes can cause incorrect component identity when list items are inserted, deleted, or reordered. Stable unique IDs are generally better.

### 27. What is conditional rendering?

Conditional rendering means displaying different UI elements depending on a condition.

```
{isLoggedIn ? <Dashboard /> : <Login />}
```

### 28. How can we render a list in React?

We can use JavaScript's `map()` method.

```
const users = ['Ali', 'Rahim', 'Karim'];

return (
  <ul>
    {users.map((user) => (
      <li key={user}>{user}</li>
    ))}
  </ul>
);
```

### 29. What is the `children` prop?

The `children` prop contains the content placed between a component's opening and closing tags.

```
function Card({ children }) {
  return <div>{children}</div>;
}

<Card>
  <h2>Hello</h2>
</Card>
```

### 30. What is a pure component?

A pure component is a component that produces the same output for the same inputs and avoids unnecessary updates when its inputs have not changed. React provides `PureComponent` for class components.

### 31. What is a controlled component?

A controlled component is a form element whose value is controlled by React state.

```
const [name, setName] = useState('');

<input
  value={name}
  onChange={(e) => setName(e.target.value)}
/>
```

### 32. What is an uncontrolled component?

An uncontrolled component manages its own form value through the DOM. React can access the value using a ref.

### 33. What is the difference between controlled and uncontrolled components?

Controlled components use React state to manage values. Uncontrolled components use DOM-managed values and are commonly accessed through refs.

### 34. What is React StrictMode?

StrictMode is a development tool that helps identify potential problems in React applications. It can intentionally re-run certain operations in development to reveal unsafe patterns.

### 35. What is the purpose of `index.js` or `main.jsx`?

These files commonly serve as application entry points. They initialize React and mount the root component into the DOM.

### 36. What is `createRoot()`?

`createRoot()` creates a React root for rendering an application into a DOM element.

```
import { createRoot } from 'react-dom/client';

createRoot(document.getElementById('root'))
  .render(<App />);
```

### 37. What is ReactDOM?

ReactDOM provides browser-specific APIs for rendering React components into the DOM.

### 38. What is the difference between React and ReactDOM?

React provides component and UI functionality. ReactDOM provides APIs for displaying React applications in a browser DOM.

### 39. What is a synthetic event?

A synthetic event is React's event object that provides a consistent interface for handling events across supported environments.

### 40. What is the purpose of `className` in JSX?

React uses `className` instead of HTML's `class` attribute when assigning CSS classes to elements.

```
<div className="container">Hello</div>
```

---

## Part 2: React Hooks and Intermediate Concepts (41–90)

### 41. What are React Hooks?

Hooks are functions that allow functional components to use React features such as state, context, refs, and effects.

### 42. What is `useState()`?

`useState()` is a Hook that allows a functional component to manage state.

```
const [count, setCount] = useState(0);
```

### 43. What does `useState()` return?

It returns an array containing:

1. The current state value.
    
2. A setter function to update the state.
    

### 44. How do you update state in React?

We use the setter function returned by `useState()`.

```
setCount(10);
```

### 45. What is functional state updating?

Functional state updating uses a callback to calculate new state from previous state.

```
setCount((previous) => previous + 1);
```

It is useful when the next state depends on the previous state.

### 46. Why should we not directly modify state?

Directly modifying state does not properly notify React about the update and can cause inconsistent UI behavior. State should be updated through its setter.

### 47. What is `useEffect()`?

`useEffect()` is a Hook used to synchronize a component with external systems, such as APIs, subscriptions, timers, and browser events.

```
useEffect(() => {
  console.log('Component synchronized');
}, []);
```

### 48. What is the dependency array in `useEffect()`?

The dependency array tells React which reactive values an effect depends on.

```
useEffect(() => {
  console.log(count);
}, [count]);
```

### 49. What happens when we use an empty dependency array?

An effect with an empty dependency array runs after the initial commit. In development StrictMode, React may run an additional setup and cleanup cycle.

### 50. What happens if we do not provide a dependency array?

The effect runs after every committed render.

### 51. What is the cleanup function in `useEffect()`?

A cleanup function releases resources or reverses an effect's setup, such as removing event listeners or clearing timers.

```
useEffect(() => {
  const timer = setInterval(() => {
    console.log('Running');
  }, 1000);

  return () => clearInterval(timer);
}, []);
```

### 52. What is the difference between `useEffect()` and `useLayoutEffect()`?

`useEffect()` generally runs after the browser has painted. `useLayoutEffect()` runs after DOM changes but before the browser repaints, making it useful for layout measurements.

### 53. What is `useContext()`?

`useContext()` allows a component to read and subscribe to a context value without manually passing props through every intermediate component.

### 54. What is the Context API?

The Context API provides a way to share data across a component tree without passing props through every level.

### 55. What is prop drilling?

Prop drilling happens when data is passed through multiple intermediate components that do not directly need it.

### 56. How can we avoid prop drilling?

We can use:

- Context API
    
- Redux
    
- Zustand
    
- Component composition
    
- Other suitable state management solutions
    

### 57. What is `useRef()`?

`useRef()` creates a persistent mutable reference that does not trigger a re-render when its value changes.

```
const inputRef = useRef(null);

<input ref={inputRef} />
```

### 58. What are the common uses of `useRef()`?

- Accessing DOM elements
    
- Storing timer IDs
    
- Keeping mutable values between renders
    
- Managing external resources
    

### 59. What is the difference between `useState()` and `useRef()`?

`useState()` updates can trigger re-renders. Changing `ref.current` does not trigger a re-render.

### 60. What is `useMemo()`?

`useMemo()` caches the result of a calculation between renders when its dependencies have not changed.

```
const total = useMemo(() => {
  return products.reduce((sum, p) => sum + p.price, 0);
}, [products]);
```

### 61. What is `useCallback()`?

`useCallback()` caches a function definition between renders while its dependencies remain unchanged.

```
const handleClick = useCallback(() => {
  console.log('Clicked');
}, []);
```

### 62. What is the difference between `useMemo()` and `useCallback()`?

`useMemo()` caches a calculated value. `useCallback()` caches a function definition.

### 63. What is `React.memo()`?

`React.memo()` is a higher-order component that can skip re-rendering a function component when its props are unchanged according to its comparison.

```
const User = React.memo(function User({ name }) {
  return <h2>{name}</h2>;
});
```

### 64. What is a custom Hook?

A custom Hook is a JavaScript function whose name starts with `use` and that can reuse stateful React logic across components.

```
function useToggle() {
  const [value, setValue] = useState(false);

  const toggle = () => setValue(v => !v);

  return [value, toggle];
}
```

### 65. What are the Rules of Hooks?

1. Call Hooks only at the top level of React components or custom Hooks.
    
2. Do not call Hooks inside loops, conditions, or nested functions.
    
3. Follow React's component and Hook naming conventions.
    

### 66. Can we use Hooks inside a normal JavaScript function?

No. Hooks should only be called from React function components or custom Hooks.

### 67. What is `useReducer()`?

`useReducer()` is a Hook used to manage state with a reducer function. It is useful for complex state transitions.

```
function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return { count: state.count + 1 };
    default:
      return state;
  }
}

const [state, dispatch] = useReducer(reducer, {
  count: 0
});
```

### 68. What is the difference between `useState()` and `useReducer()`?

`useState()` is suitable for simple state. `useReducer()` is useful when state transitions are complex or involve multiple related actions.

### 69. What is `useId()`?

`useId()` generates a unique ID suitable for associating related elements, such as form labels and inputs.

### 70. What is `useTransition()`?

`useTransition()` allows some state updates to be marked as non-urgent so urgent interactions can remain responsive.

### 71. What is `useDeferredValue()`?

`useDeferredValue()` allows a non-urgent part of the UI to lag behind an updated value, helping keep interactions responsive.

### 72. What is `useImperativeHandle()`?

`useImperativeHandle()` customizes the value exposed through a ref, allowing a parent to access a limited imperative API from a child.

### 73. What is `useSyncExternalStore()`?

It is a Hook designed to subscribe to external stores in a way that is compatible with React's rendering behavior.

### 74. What is `useDebugValue()`?

`useDebugValue()` displays a custom label for a custom Hook in React DevTools.

### 75. What is lazy loading in React?

Lazy loading loads a component only when it is needed, reducing the amount of JavaScript loaded initially.

```
const Dashboard = React.lazy(
  () => import('./Dashboard')
);
```

### 76. What is `Suspense`?

Suspense displays fallback UI while a supported child operation, such as a lazy-loaded component, is waiting.

```
<Suspense fallback={<p>Loading...</p>}>
  <Dashboard />
</Suspense>
```

### 77. What is code splitting?

Code splitting divides application JavaScript into smaller bundles that can be loaded when needed.

### 78. What is an event in React?

An event represents a user or browser interaction, such as clicking, typing, submitting a form, or focusing an input.

### 79. How do you handle events in React?

We use event handlers such as `onClick`, `onChange`, and `onSubmit`.

```
<button onClick={() => alert('Hello')}>
  Click Me
</button>
```

### 80. What is event bubbling?

Event bubbling means an event triggered on a child element can propagate upward through its parent elements.

### 81. What is `stopPropagation()`?

`stopPropagation()` prevents an event from propagating to ancestor elements.

### 82. What is `preventDefault()`?

`preventDefault()` prevents the browser's default behavior for an event.

```
function handleSubmit(e) {
  e.preventDefault();
}
```

### 83. What is form handling in React?

Form handling involves collecting input values, validating them, managing submission, and displaying errors using React components and state.

### 84. How do you handle multiple input fields?

We can store multiple input values in one state object.

```
const [form, setForm] = useState({
  name: '',
  email: ''
});

function handleChange(e) {
  const { name, value } = e.target;

  setForm(prev => ({
    ...prev,
    [name]: value
  }));
}
```

### 85. What is lifting state up?

Lifting state up means moving shared state to the closest common parent component so multiple children can access and update it through props.

### 86. What is state colocation?

State colocation means keeping state as close as possible to the components that need it.

### 87. What is derived state?

Derived state is a value calculated from existing props or state. It usually does not need to be stored separately.

### 88. What is batching in React?

Batching means grouping multiple state updates into fewer rendering operations.

### 89. What is automatic batching?

Automatic batching allows React to group state updates from more sources, including promises and timers, rather than only React event handlers.

### 90. Why does calling a state setter not immediately change the current state variable?

State behaves as a snapshot for a particular render. A setter schedules an update, and the new value becomes available in a subsequent render.

---

## Part 3: Advanced React Concepts (91–140)

### 91. What is React Fiber?

React Fiber is React's internal reconciliation architecture. It allows React to organize rendering work and support interruptible rendering.

### 92. What is concurrent rendering?

Concurrent rendering is a React capability that allows rendering work to be prepared, paused, or abandoned when appropriate to keep the UI responsive.

### 93. What is the difference between rendering and committing?

Rendering calculates what the UI should look like. Committing applies the necessary changes to the host environment, such as the browser DOM.

### 94. What causes a component to re-render?

Common causes include:

- Its state changes.
    
- Its parent re-renders.
    
- A context value it uses changes.
    
- An external store subscription reports an update.
    

### 95. Does a parent re-render always mean its children must update?

Normally, child components are evaluated when a parent re-renders. Memoization can allow React to skip some child renders when their inputs have not changed.

### 96. How can you optimize React performance?

- Use React DevTools Profiler.
    
- Avoid unnecessary state updates.
    
- Use appropriate memoization.
    
- Split large components.
    
- Use lazy loading.
    
- Virtualize large lists.
    
- Keep state close to where it is needed.
    

### 97. What is memoization?

Memoization is a technique that caches the result of a calculation or function-related value so it can be reused when inputs remain unchanged.

### 98. What is an expensive calculation?

An expensive calculation is an operation that requires significant processing time or resources, such as filtering a very large dataset.

### 99. What is list virtualization?

List virtualization renders only the visible items of a large list instead of rendering every item at once.

### 100. What is windowing?

Windowing is another name for list virtualization. It reduces DOM elements by rendering a limited visible window of items.

### 101. What is an Error Boundary?

An Error Boundary is a React component that catches certain rendering errors in its descendant component tree and displays fallback UI.

### 102. Can functional components create Error Boundaries using Hooks?

There is currently no built-in Hook that creates an Error Boundary. Error Boundaries are implemented using class components or supporting libraries.

### 103. What errors are not caught by Error Boundaries?

They generally do not catch:

- Event handler errors.
    
- Errors in asynchronous callbacks.
    
- Server-side rendering errors.
    
- Errors thrown inside the boundary itself.
    

### 104. What is a Higher-Order Component (HOC)?

A Higher-Order Component is a function that takes a component and returns an enhanced component.

```
function withMessage(Component) {
  return function Enhanced() {
    return <Component message="Hello" />;
  };
}
```

### 105. What is the difference between HOC and custom Hooks?

HOCs enhance components by wrapping them. Custom Hooks reuse logic directly inside functional components without adding wrapper components.

### 106. What is composition in React?

Composition means building complex UI by combining smaller components.

### 107. What is the compound component pattern?

It is a design pattern in which related components work together through shared context or other coordination.

Example: Tabs, TabList, Tab, and TabPanel.

### 108. What is controlled state?

Controlled state is state managed by a parent component and passed to a child through props.

### 109. What is uncontrolled state?

Uncontrolled state is managed internally by a component rather than being fully controlled by its parent.

### 110. What is portal in React?

A portal allows a component to render its children into a different DOM node outside its normal DOM hierarchy.

```
createPortal(
  <Modal />,
  document.getElementById('modal-root')
);
```

### 111. Why do we use portals?

Portals are useful for:

- Modals
    
- Tooltips
    
- Popovers
    
- Notifications
    
- Dropdown overlays
    

### 112. What is hydration?

Hydration is the process of attaching React's client-side behavior to HTML that was already rendered on the server.

### 113. What is server-side rendering (SSR)?

SSR means generating HTML on the server and sending it to the browser before client-side hydration.

### 114. What is client-side rendering (CSR)?

CSR means the browser downloads JavaScript and uses it to render the application's UI on the client.

### 115. What is static site generation (SSG)?

SSG generates HTML pages at build time rather than generating them for every request.

### 116. What is React Server Components?

React Server Components are components that execute on the server and can access server-side resources without sending their component implementation to the client.

### 117. What is the difference between Server Components and Client Components?

Server Components execute on the server and are suitable for server-side data access. Client Components support browser interactivity, state, effects, and event handlers.

### 118. What is a hydration mismatch?

A hydration mismatch happens when the HTML generated on the server does not match the initial output expected by the client.

### 119. What is streaming SSR?

Streaming SSR sends server-rendered HTML progressively instead of waiting for the entire page to finish rendering.

### 120. What is React Suspense used for?

Suspense provides fallback UI while supported components or resources are waiting, such as lazy-loaded components.

### 121. What is the difference between `React.lazy()` and dynamic imports?

`React.lazy()` integrates a dynamic import with React's component-loading system. Dynamic `import()` is a JavaScript language feature that loads a module asynchronously.

### 122. What is StrictMode double rendering?

In development, StrictMode may intentionally call rendering logic more than once to help identify impure rendering and other problems. It does not mean production always renders twice.

### 123. What is a stale closure?

A stale closure occurs when a function captures values from an earlier render and later uses those outdated values.

### 124. How can you fix stale closure problems?

Depending on the situation:

- Use functional state updates.
    
- Include correct dependencies.
    
- Use refs for appropriate mutable values.
    
- Restructure effects and callbacks.
    

### 125. What is an infinite render loop?

An infinite render loop occurs when rendering or an effect repeatedly triggers updates that cause another render without reaching a stable state.

### 126. How can you prevent infinite loops in `useEffect()`?

Use correct dependencies, avoid unnecessary state updates, and ensure effects do not repeatedly update values that trigger themselves.

### 127. What is an immutable update?

An immutable update creates a new object or array instead of modifying the existing state directly.

```
setUsers(prev => [
  ...prev,
  newUser
]);
```

### 128. Why is immutability important in React?

Immutability makes state changes predictable and helps React and related tools detect changes through object references.

### 129. What is the difference between shallow copy and deep copy?

A shallow copy duplicates only the outer structure while retaining nested references. A deep copy duplicates nested data as well.

### 130. How do you update nested state?

Create new copies of the objects along the path being updated.

```
setUser(prev => ({
  ...prev,
  address: {
    ...prev.address,
    city: 'Dhaka'
  }
}));
```

### 131. What is a key collision?

A key collision happens when different list items use the same key. This can confuse React's tracking of list elements.

### 132. What happens when a component's key changes?

React treats it as a different component identity, unmounting the old instance and mounting a new one. Its local state is reset.

### 133. What is state preservation?

State preservation means React keeps a component's state when its identity and position in the UI tree remain compatible.

### 134. What is `flushSync()`?

`flushSync()` from `react-dom` forces React to flush updates synchronously. It is an uncommon escape hatch for specific integration requirements.

### 135. What is `startTransition()`?

`startTransition()` marks state updates as non-urgent transitions.

### 136. What is the difference between urgent and non-urgent updates?

Urgent updates include typing and direct user interactions. Non-urgent updates include expensive UI changes that can happen in the background.

### 137. What is an optimistic UI update?

An optimistic update immediately displays an expected result before the server confirms the operation. The UI must handle failure and rollback or correction.

### 138. What is a race condition in React?

A race condition occurs when asynchronous operations finish in an unexpected order and an outdated result incorrectly updates the UI.

### 139. How do you prevent API race conditions?

Use cleanup with `AbortController`, request identifiers, or other approaches that prevent outdated responses from updating current state.

### 140. What is the React Profiler?

React Profiler is a development tool that helps identify component rendering performance and measure rendering costs.

---

## Part 4: React Ecosystem (141–170)

### 141. What is React Router?

React Router is a routing library used to navigate between different pages or views in a React application.

### 142. What is client-side routing?

Client-side routing changes the displayed view without requiring a full browser page reload for every navigation.

### 143. What is `BrowserRouter`?

`BrowserRouter` uses the browser History API to manage client-side navigation.

### 144. What is `Routes`?

`Routes` is a React Router component that selects the best matching route for the current location.

### 145. What is `Route`?

`Route` defines which component or element should be displayed for a particular URL pattern.

### 146. What is `Link`?

`Link` is a React Router component used to navigate between routes without a full page reload.

### 147. What is `useNavigate()`?

`useNavigate()` is a React Router Hook that allows programmatic navigation.

```
const navigate = useNavigate();

navigate('/dashboard');
```

### 148. What is `useParams()`?

`useParams()` returns dynamic parameters from the current URL.

For example, `/users/:id` can provide the `id` parameter.

### 149. What is `useLocation()`?

`useLocation()` returns information about the current URL location.

### 150. What is a protected route?

A protected route restricts access to certain pages based on authentication or authorization rules.

### 151. What is Redux?

Redux is a predictable state management library that stores application state in a centralized store.

### 152. What are the main concepts of Redux?

- Store
    
- Actions
    
- Reducers
    
- Dispatch
    
- Selectors
    

### 153. What is a Redux Store?

A Redux Store holds the application's centralized state.

### 154. What is an Action in Redux?

An action is an object describing an event or requested state change. It normally contains a `type` field.

### 155. What is a Reducer in Redux?

A reducer is a function that calculates the next state based on the previous state and an action.

### 156. What is Dispatch?

Dispatch is the function used to send an action to the Redux store.

### 157. What is Redux Toolkit?

Redux Toolkit is the official recommended approach for writing Redux logic with less boilerplate.

### 158. What is `createSlice()`?

`createSlice()` creates a Redux slice containing a name, initial state, reducer functions, and generated action creators.

### 159. What is `useSelector()`?

`useSelector()` is a React Redux Hook that reads selected data from the Redux store.

### 160. What is `useDispatch()`?

`useDispatch()` returns the Redux store's dispatch function.

### 161. What is the difference between Context API and Redux?

Context API provides a way to share values through a component tree. Redux provides a dedicated state management architecture with actions, reducers, middleware, and development tools.

### 162. What is Zustand?

Zustand is a lightweight state management library for React that provides a simple store-based API.

### 163. What is TanStack Query?

TanStack Query is a library for managing server state, including data fetching, caching, synchronization, and mutations.

### 164. What is the difference between client state and server state?

Client state is managed locally in the application, such as a modal's visibility. Server state represents data stored and managed by a backend, such as products and orders.

### 165. What is Axios?

Axios is a JavaScript HTTP client used to send requests to APIs and receive responses.

### 166. What is the difference between Axios and Fetch?

Fetch is a native browser API. Axios is an external HTTP client with features such as interceptors and convenient request configuration.

### 167. What is TypeScript in React?

TypeScript adds static type checking to JavaScript, helping developers catch many type-related errors during development.

### 168. How do you define props types in TypeScript?

We can define an interface or type.

```
interface UserProps {
  name: string;
  age: number;
}

function User({ name, age }: UserProps) {
  return <h2>{name} - {age}</h2>;
}
```

### 169. What is the difference between `type` and `interface` in TypeScript?

Both can describe object shapes. Interfaces support declaration merging and extension. Type aliases can represent unions, intersections, primitives, and other types.

### 170. What is React Native?

React Native is a framework for building native mobile applications using React concepts and JavaScript or TypeScript.

---

## Part 5: Practical and Scenario-Based Questions (171–200)

### 171. How do you fetch data from an API in React?

We can use `fetch()` or Axios inside an effect, or use a server-state library such as TanStack Query.

```
useEffect(() => {
  async function getUsers() {
    const response = await fetch('/api/users');
    const data = await response.json();
    setUsers(data);
  }

  getUsers();
}, []);
```

In production, handle loading, errors, and request cleanup.

### 172. How do you handle API loading states?

Create a loading state and display a loading indicator while the request is pending.

```
const [loading, setLoading] = useState(true);
```

### 173. How do you handle API errors?

Use `try...catch` for asynchronous operations and display a suitable error message.

```
try {
  const response = await fetch('/api/users');

  if (!response.ok) {
    throw new Error('Request failed');
  }

  const data = await response.json();
  setUsers(data);
} catch (error) {
  setError(error.message);
}
```

### 174. How do you implement search functionality?

Store the search input in state and filter the data based on the search value.

```
const filteredUsers = users.filter(user =>
  user.name.toLowerCase().includes(
    search.toLowerCase()
  )
);
```

### 175. How do you implement pagination?

Maintain the current page and page size, then calculate which records to display.

```
const start = (page - 1) * pageSize;

const currentData = users.slice(
  start,
  start + pageSize
);
```

For large datasets, server-side pagination is usually more efficient.

### 176. How do you implement a debounce search?

Debouncing delays an operation until a specified period has passed without another input event.

It is useful for reducing unnecessary API requests during typing.

### 177. How do you implement authentication in React?

A typical authentication flow involves:

1. User submits login credentials.
    
2. Backend validates the credentials.
    
3. Backend establishes an authenticated session or issues tokens.
    
4. React updates the authentication UI.
    
5. Protected operations are checked by the backend.
    

### 178. What is JWT authentication?

JWT authentication uses JSON Web Tokens to represent claims about an authenticated user. A backend can validate a token before allowing protected operations.

### 179. Where should we store JWT tokens?

For browser applications, a common approach is to store sensitive authentication tokens in Secure, HttpOnly cookies with appropriate SameSite settings. The backend must also protect against CSRF where relevant.

### 180. What is an HttpOnly cookie?

An HttpOnly cookie is inaccessible to JavaScript through `document.cookie`. It helps reduce token exposure through certain XSS attacks.

### 181. What is CORS?

CORS stands for Cross-Origin Resource Sharing. It is a browser security mechanism that controls whether a web page can access resources from a different origin.

### 182. What is an interceptor in Axios?

An interceptor allows us to process requests or responses before they are handled by the application.

Common uses include attaching authentication headers and handling common API errors.

### 183. How do you implement logout?

Call the backend logout endpoint to invalidate or clear the authentication session or refresh token, then update the frontend authentication state.

### 184. How do you protect a React route?

Check authentication and authorization before rendering the protected UI. Remember that frontend protection is not sufficient: the backend must independently enforce permissions.

### 185. How do you upload files in React?

We can use `FormData` to send files to the backend.

```
const formData = new FormData();

formData.append('file', file);

await axios.post('/api/upload/', formData);
```

### 186. How do you display images from an API?

Use the image URL returned by the backend in an image element.

```
<img src={user.image} alt={user.name} />
```

### 187. How do you implement drag and drop?

We can use the browser's drag-and-drop events or a library such as dnd-kit to manage draggable elements and drop targets.

### 188. How do you implement a modal in React?

Create a modal component controlled by state. For accessibility and correct stacking behavior, consider rendering it through a portal.

### 189. How do you prevent unnecessary API calls?

- Debounce search requests.
    
- Cache responses.
    
- Avoid duplicate requests.
    
- Use pagination.
    
- Cancel obsolete requests.
    
- Use appropriate server-state libraries.
    

### 190. How do you handle WebSockets in React?

Create a WebSocket connection, listen for messages, update React state, and close the connection during cleanup.

```
useEffect(() => {
  const socket = new WebSocket(
    'ws://localhost:8000/ws/notifications/'
  );

  socket.onmessage = (event) => {
    const data = JSON.parse(event.data);
    setNotifications(prev => [...prev, data]);
  };

  return () => socket.close();
}, []);
```

### 191. What is the difference between REST API and WebSocket?

REST APIs generally use request-response communication. WebSockets provide a persistent, bidirectional communication channel between the client and server.

### 192. How do you connect React with Django REST Framework?

Use Fetch or Axios to send HTTP requests from React to Django REST Framework endpoints. Configure authentication, permissions, CORS, and CSRF appropriately.

### 193. How do you manage global authentication state?

We can use Context API, Redux, or another state management solution to share authentication information across components.

### 194. What is environment configuration in React?

Environment configuration allows us to separate settings such as API URLs between development, testing, and production.

For example, a Vite application can use:

```
VITE_API_URL=http://localhost:8000/api
```

### 195. How do you deploy a React application?

A typical deployment process includes:

1. Build the application.
    
2. Configure environment variables.
    
3. Upload the build output to a hosting platform.
    
4. Configure routing and API connectivity.
    
5. Test the production application.
    

### 196. How do you debug a React application?

Common tools include:

- Browser Developer Tools
    
- React Developer Tools
    
- Console logs
    
- Network tab
    
- React Profiler
    
- Error monitoring tools
    

### 197. How do you test React components?

We can use:

- Vitest or Jest
    
- React Testing Library
    
- Playwright
    
- Cypress
    

Tests can verify rendering, user interactions, and expected behavior.

### 198. What is accessibility in React?

Accessibility means building interfaces that can be used by people with different abilities and assistive technologies.

Examples include semantic HTML, keyboard navigation, proper labels, and accessible dialogs.

### 199. What are common React performance problems?

Common problems include unnecessary re-renders, huge lists, expensive calculations, large JavaScript bundles, unnecessary effects, and excessive network requests.

### 200. How would you structure a large React application?

I would organize the application by features or modules, separating components, pages, hooks, services, routes, state management, and shared utilities.

Example:

```
src/
├── assets/
├── components/
│   ├── common/
│   └── layout/
├── features/
│   ├── auth/
│   ├── products/
│   └── orders/
├── hooks/
├── layouts/
├── pages/
├── routes/
├── services/
├── store/
├── utils/
├── App.jsx
└── main.jsx
```

This structure improves maintainability, scalability, and code organization.

---

# Final Interview Preparation Advice

Knowing definitions is not enough. In a technical interview, you should be able to explain the concept, write code, and describe where you would use it in a real project.

Focus especially on:

1. Props vs State
    
2. Virtual DOM and Reconciliation
    
3. useState and useEffect
    
4. useMemo vs useCallback
    
5. useRef
    
6. Context API vs Redux
    
7. Controlled vs Uncontrolled Components
    
8. Component Lifecycle
    
9. API Integration
    
10. Authentication and JWT
    
11. React Router
    
12. Performance Optimization
    
13. Error Handling
    
14. WebSocket Integration
    
15. React + Django REST Framework
    

**Interview answer technique:** Give a short definition, explain how it works, and provide a practical example. This makes your answers more convincing than memorized definitions.

## Recommended next step

After studying these 200 questions, practice answering them without looking at the answers. Pay special attention to Hooks, API integration, authentication, and performance optimization.

I can also conduct a React.js mock interview with 10 questions per session, evaluate your answers, and explain your mistakes.

Would you like a daily React interview practice session?

⚛️Daily React interview practiceTap to set up

----
# 50 React Coding & API Integration Interview Questions and Answers

এই ৫০টি প্রশ্ন মূলত React Developer / Frontend Developer / Junior–Mid Level Developer ইন্টারভিউয়ের জন্য তৈরি।

এখানে শুধু theory নয়, বাস্তব coding problem, API integration, Axios, authentication, JWT, error handling, pagination, search, WebSocket এবং React + Django REST Framework integration থাকবে।

Question distribution:

| Section                             | Questions |
| ----------------------------------- | --------- |
| React Coding Problems               | 1–15      |
| API Integration with Fetch & Axios  | 16–30     |
| Authentication & JWT                | 31–38     |
| Advanced API & Real-world Scenarios | 39–50     |

## Part 1: React Coding Questions (1–15)

## Part 1: React Coding Problems (1–15)

### 1. How do you create a counter application using useState?

**Answer:** useState manages the counter value. We use its setter function to increment and decrement the value.

```
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>Count: {count}</h2>

      <button onClick={() => setCount(p => p + 1)}>
        Increment
      </button>

      <button onClick={() => setCount(p => p - 1)}>
        Decrement
      </button>

      <button onClick={() => setCount(0)}>
        Reset
      </button>
    </div>
  );
}

export default Counter;
```

### 2. How do you handle multiple input fields using a single state?

**Answer:** We can store all form values in one object and update individual properties using computed property names.

```
import { useState } from 'react';

function Register() {
  const [form, setForm] = useState({
    name: '',
    email: '',
    password: ''
  });

  const handleChange = (e) => {
    const { name, value } = e.target;

    setForm(prev => ({
      ...prev,
      [name]: value
    }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log(form);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input name="name" onChange={handleChange} />
      <input name="email" onChange={handleChange} />
      <input
        name="password"
        type="password"
        onChange={handleChange}
      />

      <button type="submit">Register</button>
    </form>
  );
}
```

### 3. How do you implement a search filter?

**Answer:** Use the filter method to find matching records based on the search input.

```
import { useState } from 'react';

function SearchUsers() {
  const [search, setSearch] = useState('');

  const users = [
    { id: 1, name: 'Rahim' },
    { id: 2, name: 'Karim' },
    { id: 3, name: 'Atiar' }
  ];

  const filteredUsers = users.filter(user =>
    user.name.toLowerCase().includes(
      search.toLowerCase()
    )
  );

  return (
    <div>
      <input
        value={search}
        onChange={e => setSearch(e.target.value)}
        placeholder="Search user"
      />

      {filteredUsers.map(user => (
        <p key={user.id}>{user.name}</p>
      ))}
    </div>
  );
}
```

### 4. How do you implement form validation?

**Answer:** We can validate input values before submitting the form.

```
import { useState } from 'react';

function Login() {
  const [email, setEmail] = useState('');
  const [error, setError] = useState('');

  const handleSubmit = (e) => {
    e.preventDefault();

    if (!email.trim()) {
      setError('Email is required');
      return;
    }

    if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
      setError('Invalid email address');
      return;
    }

    setError('');
    console.log('Valid email:', email);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={email}
        onChange={e => setEmail(e.target.value)}
      />

      {error && <p>{error}</p>}

      <button type="submit">Login</button>
    </form>
  );
}
```

### 5. How do you add and remove items from an array in React?

**Answer:** Use immutable array operations such as spread, filter, and map.

```
function Todo() {
  const [todos, setTodos] = useState([]);

  const addTodo = () => {
    setTodos(prev => [
      ...prev,
      {
        id: Date.now(),
        title: 'Learn React'
      }
    ]);
  };

  const removeTodo = (id) => {
    setTodos(prev =>
      prev.filter(todo => todo.id !== id)
    );
  };

  return (
    <div>
      <button onClick={addTodo}>Add Todo</button>

      {todos.map(todo => (
        <div key={todo.id}>
          {todo.title}
          <button onClick={() => removeTodo(todo.id)}>
            Delete
          </button>
        </div>
      ))}
    </div>
  );
}
```

### 6. How do you implement a show/hide password feature?

**Answer:** Maintain a Boolean state and change the input type based on that state.

```
function PasswordInput() {
  const [show, setShow] = useState(false);

  return (
    <div>
      <input
        type={show ? 'text' : 'password'}
      />

      <button onClick={() => setShow(prev => !prev)}>
        {show ? 'Hide' : 'Show'}
      </button>
    </div>
  );
}
```

### 7. How do you implement a checkbox selection?

**Answer:** Store the checkbox value in Boolean state.

```
function Checkbox() {
  const [checked, setChecked] = useState(false);

  return (
    <div>
      <input
        type="checkbox"
        checked={checked}
        onChange={e => setChecked(e.target.checked)}
      />

      <p>{checked ? 'Accepted' : 'Not accepted'}</p>
    </div>
  );
}
```

### 8. How do you implement a select dropdown?

**Answer:** Use a controlled select element with state.

```
function CountrySelect() {
  const [country, setCountry] = useState('');

  return (
    <div>
      <select
        value={country}
        onChange={e => setCountry(e.target.value)}
      >
        <option value="">Select country</option>
        <option value="Bangladesh">Bangladesh</option>
        <option value="India">India</option>
      </select>

      <p>Selected: {country}</p>
    </div>
  );
}
```

### 9. How do you implement pagination using React?

**Answer:** Maintain the current page and calculate the visible records using slice.

```
function Pagination() {
  const [page, setPage] = useState(1);

  const users = Array.from(
    { length: 50 },
    (_, i) => ({
      id: i + 1,
      name: `User ${i + 1}`
    })
  );

  const pageSize = 5;
  const totalPages = Math.ceil(users.length / pageSize);

  const currentUsers = users.slice(
    (page - 1) * pageSize,
    page * pageSize
  );

  return (
    <div>
      {currentUsers.map(user => (
        <p key={user.id}>{user.name}</p>
      ))}

      <button
        disabled={page === 1}
        onClick={() => setPage(p => p - 1)}
      >
        Previous
      </button>

      <span>{page} / {totalPages}</span>

      <button
        disabled={page === totalPages}
        onClick={() => setPage(p => p + 1)}
      >
        Next
      </button>
    </div>
  );
}
```

### 10. How do you implement a reusable Button component?

**Answer:** Create a component that accepts props to customize its behavior and appearance.

```
function Button({
  children,
  onClick,
  type = 'button',
  disabled = false
}) {
  return (
    <button
      type={type}
      onClick={onClick}
      disabled={disabled}
    >
      {children}
    </button>
  );
}

// Usage
<Button onClick={() => alert('Saved')}>
  Save
</Button>
```

### 11. How do you pass data from child to parent?

**Answer:** Pass a callback function from the parent to the child. The child calls that function with the required data.

```
function Child({ sendData }) {
  return (
    <button onClick={() => sendData('Hello Parent')}>
      Send Data
    </button>
  );
}

function Parent() {
  const [message, setMessage] = useState('');

  return (
    <div>
      <Child sendData={setMessage} />
      <h2>{message}</h2>
    </div>
  );
}
```

### 12. How do you implement a modal?

**Answer:** Use Boolean state to control whether the modal is visible.

```
function Modal() {
  const [open, setOpen] = useState(false);

  return (
    <div>
      <button onClick={() => setOpen(true)}>
        Open Modal
      </button>

      {open && (
        <div className="modal">
          <h2>Hello Modal</h2>
          <button onClick={() => setOpen(false)}>
            Close
          </button>
        </div>
      )}
    </div>
  );
}
```

### 13. How do you implement debounce search?

**Answer:** Debouncing delays the search operation until the user stops typing for a specified time.

```
import { useEffect, useState } from 'react';

function Search() {
  const [search, setSearch] = useState('');
  const [debouncedSearch, setDebouncedSearch] = useState('');

  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedSearch(search);
    }, 500);

    return () => clearTimeout(timer);
  }, [search]);

  useEffect(() => {
    if (debouncedSearch) {
      console.log('Search API:', debouncedSearch);
    }
  }, [debouncedSearch]);

  return (
    <input
      value={search}
      onChange={e => setSearch(e.target.value)}
      placeholder="Search..."
    />
  );
}
```

### 14. How do you implement a custom Hook for fetching data?

**Answer:** A custom Hook allows us to reuse fetching logic across multiple components.

```
import { useEffect, useState } from 'react';

function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    async function fetchData() {
      try {
        setLoading(true);
        setError(null);

        const response = await fetch(url, {
          signal: controller.signal
        });

        if (!response.ok) {
          throw new Error('Failed to fetch data');
        }

        const result = await response.json();
        setData(result);
      } catch (err) {
        if (err.name !== 'AbortError') {
          setError(err.message);
        }
      } finally {
        if (!controller.signal.aborted) {
          setLoading(false);
        }
      }
    }

    fetchData();

    return () => controller.abort();
  }, [url]);

  return { data, loading, error };
}

// Usage
function Users() {
  const { data, loading, error } =
    useFetch('/api/users/');

  if (loading) return <p>Loading...</p>;
  if (error) return <p>{error}</p>;

  return data?.map(user => (
    <p key={user.id}>{user.name}</p>
  ));
}
```

### 15. How do you implement dark mode?

**Answer:** Use state to switch between light and dark themes.

```
function Theme() {
  const [dark, setDark] = useState(false);

  return (
    <div className={dark ? 'dark' : 'light'}>
      <button onClick={() => setDark(p => !p)}>
        Toggle Theme
      </button>

      <h2>{dark ? 'Dark Mode' : 'Light Mode'}</h2>
    </div>
  );
}
```

---

## Part 2: API Integration with Fetch and Axios (16–30)

### 16. How do you fetch API data using Fetch?

**Answer:** Fetch is a built-in JavaScript API used to make HTTP requests.

```
import { useEffect, useState } from 'react';

function Users() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    async function getUsers() {
      try {
        const response = await fetch(
          'https://jsonplaceholder.typicode.com/users'
        );

        if (!response.ok) {
          throw new Error('API request failed');
        }

        const data = await response.json();
        setUsers(data);
      } catch (error) {
        console.error(error);
      }
    }

    getUsers();
  }, []);

  return (
    <div>
      {users.map(user => (
        <p key={user.id}>{user.name}</p>
      ))}
    </div>
  );
}
```

### 17. How do you fetch API data using Axios?

**Answer:** Axios is an HTTP client that simplifies API requests and response handling.

First install:

```
npm install axios
```

Implementation:

```
import axios from 'axios';
import { useEffect, useState } from 'react';

function Users() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    async function getUsers() {
      try {
        const response = await axios.get(
          'https://jsonplaceholder.typicode.com/users'
        );

        setUsers(response.data);
      } catch (error) {
        console.error(error);
      }
    }

    getUsers();
  }, []);

  return users.map(user => (
    <p key={user.id}>{user.name}</p>
  ));
}
```

### 18. What is the difference between Fetch and Axios?

**Answer:**

| Fetch                                 | Axios                                    |
| ------------------------------------- | ---------------------------------------- |
| Built into browsers                   | External library                         |
| Requires JSON parsing                 | Automatically parses JSON responses      |
| Does not reject for HTTP error status | Rejects for non-2xx responses by default |
| Supports AbortController              | Supports AbortController                 |
| No built-in interceptors              | Supports interceptors                    |

### 19. How do you handle GET requests?

**Answer:** GET requests retrieve data from a server.

```
const getProducts = async () => {
  try {
    const response = await axios.get('/api/products/');
    return response.data;
  } catch (error) {
    console.error(error);
    throw error;
  }
};
```

### 20. How do you handle POST requests?

**Answer:** POST requests send data to a server, commonly to create a new record.

```
const createProduct = async (productData) => {
  const response = await axios.post(
    '/api/products/',
    productData
  );

  return response.data;
};

// Usage
createProduct({
  name: 'Laptop',
  price: 50000
});
```

### 21. How do you handle PUT requests?

**Answer:** PUT commonly replaces the representation of an existing resource.

```
const updateProduct = async (id, data) => {
  const response = await axios.put(
    `/api/products/${id}/`,
    data
  );

  return response.data;
};
```

### 22. How do you handle PATCH requests?

**Answer:** PATCH is commonly used to update selected fields of an existing resource.

```
const updateProduct = async (id, data) => {
  const response = await axios.patch(
    `/api/products/${id}/`,
    data
  );

  return response.data;
};

// Update only price
updateProduct(5, {
  price: 60000
});
```

### 23. How do you handle DELETE requests?

**Answer:** DELETE requests remove a resource from the server.

```
const deleteProduct = async (id) => {
  await axios.delete(`/api/products/${id}/`);
};
```

### 24. How do you create a reusable Axios instance?

**Answer:** Use `axios.create()` to define shared configuration such as base URL and timeout.

Create `src/services/api.js`:

```
import axios from 'axios';

const api = axios.create({
  baseURL: 'http://localhost:8000/api/v1/',
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json'
  }
});

export default api;
```

Usage:

```
import api from './services/api';

const response = await api.get('products/');
```

### 25. What is an Axios request interceptor?

**Answer:** A request interceptor executes before an HTTP request is sent. It can attach authentication information or modify request configuration.

```
api.interceptors.request.use(
  (config) => {
    console.log('Request:', config.url);

    return config;
  },
  (error) => Promise.reject(error)
);
```

### 26. What is an Axios response interceptor?

**Answer:** A response interceptor processes responses or errors before they reach the calling code.

```
api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 500) {
      console.log('Server error');
    }

    return Promise.reject(error);
  }
);
```

### 27. How do you handle loading, success, and error states?

**Answer:** We can maintain separate states for loading, data, and errors.

```
function Products() {
  const [products, setProducts] = useState([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState('');

  const getProducts = async () => {
    try {
      setLoading(true);
      setError('');

      const response = await api.get('products/');
      setProducts(response.data);
    } catch (err) {
      setError(
        err.response?.data?.detail || 'Something went wrong'
      );
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    getProducts();
  }, []);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>{error}</p>;

  return products.map(product => (
    <p key={product.id}>{product.name}</p>
  ));
}
```

### 28. How do you implement server-side pagination?

**Answer:** Send page information to the backend and display the returned records.

```
const [page, setPage] = useState(1);
const [products, setProducts] = useState([]);
const [totalPages, setTotalPages] = useState(1);

useEffect(() => {
  async function getProducts() {
    const response = await api.get(
      `products/?page=${page}`
    );

    setProducts(response.data.results);

    setTotalPages(
      Math.ceil(response.data.count / 10)
    );
  }

  getProducts();
}, [page]);
```

This example assumes the backend uses a paginated response containing `count` and `results`.

### 29. How do you implement API search?

**Answer:** Pass the search term as a query parameter to the backend.

```
const searchProducts = async (search) => {
  const response = await api.get('products/', {
    params: {
      search: search
    }
  });

  return response.data;
};
```

Example URL:

```
/api/v1/products/?search=laptop
```

### 30. How do you upload an image using Axios?

**Answer:** Use FormData to send multipart form data to the backend.

```
const uploadImage = async (file) => {
  const formData = new FormData();

  formData.append('image', file);

  const response = await api.post(
    'upload/',
    formData
  );

  return response.data;
};
```

With Axios in the browser, let it set the multipart boundary automatically.

---

## Part 3: Authentication and JWT Integration (31–38)

### 31. How do you implement login API integration?

**Answer:** Send the user's credentials to the login endpoint. The backend validates them and establishes authentication.

```
const login = async (credentials) => {
  const response = await api.post(
    'auth/login/',
    credentials,
    {
      withCredentials: true
    }
  );

  return response.data;
};
```

This example assumes the backend uses cookies for authentication.

### 32. What is JWT authentication?

**Answer:** JWT stands for JSON Web Token. It is a token format that can carry signed claims and is commonly used for API authentication.

A typical JWT flow:

1. User submits login credentials.
2. Backend validates credentials.
3. Backend issues access and refresh tokens.
4. Client presents the access token to protected endpoints.
5. Backend validates the token.

### 33. How do you send JWT access tokens with Axios?

**Answer:** We can attach the access token to the Authorization header.

```
api.interceptors.request.use(config => {
  const token = getAccessToken();

  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }

  return config;
});
```

`getAccessToken()` represents an application-specific token retrieval function. In an HttpOnly-cookie architecture, JavaScript cannot read the cookie; the browser sends it automatically instead.

### 34. How do you implement refresh token functionality?

**Answer:** When an access token expires, the client can request a new access token using the refresh token.

Example cookie-based implementation:

```
const refreshToken = async () => {
  const response = await api.post(
    'auth/token/refresh/',
    {},
    {
      withCredentials: true
    }
  );

  return response.data;
};
```

The backend must validate the refresh token and issue or set the new access token. The frontend should also handle failed refresh requests by returning the user to the login flow.

### 35. How do you implement logout API integration?

**Answer:** Call the backend logout endpoint and clear the frontend authentication state.

```
const logout = async () => {
  await api.post(
    'auth/logout/',
    {},
    {
      withCredentials: true
    }
  );

  // Clear application authentication state
  setUser(null);
};
```

The backend should invalidate or revoke the refresh token where supported and clear authentication cookies.

### 36. How do you implement protected routes?

**Answer:** Use authentication state to control which pages are displayed.

```
import { Navigate, Outlet } from 'react-router-dom';

function ProtectedRoute() {
  const { user, loading } = useAuth();

  if (loading) {
    return <p>Checking authentication...</p>;
  }

  if (!user) {
    return <Navigate to="/login" replace />;
  }

  return <Outlet />;
}
```

Usage:

```
<Route element={<ProtectedRoute />}>
  <Route path="/dashboard" element={<Dashboard />} />
  <Route path="/orders" element={<Orders />} />
</Route>
```

Backend authorization must still protect every private API.

### 37. How do you handle token expiration?

**Answer:** Detect an authentication failure, attempt a refresh if appropriate, retry the original request, and redirect to login if refresh fails.

A production implementation should also prevent multiple simultaneous refresh requests and avoid retry loops.

### 38. What is the difference between access token and refresh token?

**Answer:**

| Access Token                  | Refresh Token                     |
| ----------------------------- | --------------------------------- |
| Used to access protected APIs | Used to obtain a new access token |
| Shorter lifetime              | Usually longer lifetime           |
| Sent with protected requests  | Sent to refresh endpoint          |
| Expires frequently            | Can be revoked or rotated         |

---

## Part 4: Advanced API Integration and Real-world Scenarios (39–50)

### 39. How do you prevent duplicate API requests?

**Answer:** We can use several approaches:

- Disable the submit button during requests.
- Debounce search.
- Cache API responses.
- Deduplicate requests.
- Use TanStack Query.

Example:

```
const [loading, setLoading] = useState(false);

const handleSubmit = async () => {
  if (loading) return;

  try {
    setLoading(true);
    await api.post('orders/', orderData);
  } finally {
    setLoading(false);
  }
};
```

### 40. How do you cancel an API request?

**Answer:** Use AbortController to cancel requests that are no longer needed.

```
useEffect(() => {
  const controller = new AbortController();

  async function getProducts() {
    try {
      const response = await api.get('products/', {
        signal: controller.signal
      });

      setProducts(response.data);
    } catch (error) {
      if (error.code !== 'ERR_CANCELED') {
        console.error(error);
      }
    }
  }

  getProducts();

  return () => controller.abort();
}, []);
```

### 41. How do you implement API caching?

**Answer:** API caching stores previously fetched results so that repeated requests can reuse existing data.

Popular solutions:

- TanStack Query
- SWR
- HTTP caching
- Browser Cache API

Example using TanStack Query:

```
import {
  useQuery
} from '@tanstack/react-query';

function Products() {
  const { data, isLoading, error } = useQuery({
    queryKey: ['products'],
    queryFn: async () => {
      const response = await api.get('products/');
      return response.data;
    },
    staleTime: 60_000
  });

  if (isLoading) return <p>Loading...</p>;
  if (error) return <p>Error loading products</p>;

  return data.map(product => (
    <p key={product.id}>{product.name}</p>
  ));
}
```

### 42. What is optimistic updating?

**Answer:** Optimistic updating immediately updates the UI before the server confirms the operation.

Example with TanStack Query:

```
const mutation = useMutation({
  mutationFn: updateProduct,

  onMutate: async (updatedProduct) => {
    await queryClient.cancelQueries({
      queryKey: ['products']
    });

    const previousProducts =
      queryClient.getQueryData(['products']);

    queryClient.setQueryData(
      ['products'],
      old => old.map(product =>
        product.id === updatedProduct.id
          ? { ...product, ...updatedProduct }
          : product
      )
    );

    return { previousProducts };
  },

  onError: (_error, _variables, context) => {
    queryClient.setQueryData(
      ['products'],
      context.previousProducts
    );
  },

  onSettled: () => {
    queryClient.invalidateQueries({
      queryKey: ['products']
    });
  }
});
```

### 43. How do you implement dependent API requests?

**Answer:** Sometimes one API request depends on the result of another API request.

Example: Fetch a user first, then fetch that user's orders.

```
async function getUserOrders(userId) {
  try {
    const userResponse = await api.get(
      `users/${userId}/`
    );

    const orderResponse = await api.get(
      `users/${userResponse.data.id}/orders/`
    );

    return orderResponse.data;
  } catch (error) {
    console.error(error);
  }
}
```

### 44. How do you implement parallel API requests?

**Answer:** Use Promise.all when multiple independent requests need to execute together.

```
async function getDashboardData() {
  const [
    users,
    products,
    orders
  ] = await Promise.all([
    api.get('users/'),
    api.get('products/'),
    api.get('orders/')
  ]);

  return {
    users: users.data,
    products: products.data,
    orders: orders.data
  };
}
```

If one request fails, `Promise.all()` rejects. Use `Promise.allSettled()` if each request should be handled independently.

### 45. How do you implement search, filtering, and sorting together?

**Answer:** Send the search, filter, and ordering parameters to the backend.

```
const getProducts = async ({
  search,
  category,
  ordering
}) => {
  const response = await api.get('products/', {
    params: {
      search,
      category,
      ordering
    }
  });

  return response.data;
};
```

Example:

```
/products/?search=phone&category=electronics&ordering=-price
```

The backend must support these query parameters.

### 46. How do you handle CORS errors when connecting React with Django?

**Answer:** Configure CORS on the Django backend to allow the intended frontend origin.

For Django, install:

```
pip install django-cors-headers
```

Add to `INSTALLED_APPS`:

```
INSTALLED_APPS = [
    'corsheaders',
    'rest_framework',
]
```

Add middleware near the top:

```
MIDDLEWARE = [
    'corsheaders.middleware.CorsMiddleware',
    'django.middleware.common.CommonMiddleware',
    # Other middleware
]
```

Configure the frontend origin:

```
CORS_ALLOWED_ORIGINS = [
    "http://localhost:5173",
]
```

For cookie-based authentication, configure credentials and CSRF protection appropriately:

```
CORS_ALLOW_CREDENTIALS = True

CSRF_TRUSTED_ORIGINS = [
    "http://localhost:5173",
]
```

CORS and CSRF solve different security problems.

### 47. How do you implement real-time notifications using WebSockets?

**Answer:** Use the browser's WebSocket API to establish a persistent connection.

```
function Notifications() {
  const [messages, setMessages] = useState([]);

  useEffect(() => {
    const socket = new WebSocket(
      'ws://localhost:8000/ws/notifications/'
    );

    socket.onmessage = (event) => {
      const data = JSON.parse(event.data);

      setMessages(prev => [...prev, data]);
    };

    socket.onerror = (error) => {
      console.error('WebSocket error:', error);
    };

    return () => {
      socket.close();
    };
  }, []);

  return (
    <div>
      {messages.map((message, index) => (
        <p key={index}>{message.text}</p>
      ))}
    </div>
  );
}
```

In production, also handle reconnection, authentication, connection state, and message validation.

### 48. How do you handle API rate limiting (HTTP 429)?

**Answer:** HTTP 429 means the client has sent too many requests within a given period.

We can:

- Respect the `Retry-After` response header.
- Reduce request frequency.
- Debounce search requests.
- Implement controlled retries.
- Cache responses.

Avoid retrying continuously because that can make the problem worse.

### 49. How do you handle different API response formats?

**Answer:** Normalize the response inside a service layer so components receive a predictable structure.

For example, Django REST Framework may return paginated data:

```
{
  "count": 100,
  "next": "http://localhost:8000/api/products/?page=2",
  "previous": null,
  "results": [
    {
      "id": 1,
      "name": "Laptop"
    }
  ]
}
```

Create a reusable service:

```
async function getProducts(params = {}) {
  const response = await api.get('products/', {
    params
  });

  return {
    count: response.data.count,
    next: response.data.next,
    previous: response.data.previous,
    results: response.data.results
  };
}
```

### 50. How would you integrate a complete React frontend with Django REST Framework?

**Answer:** I would use a layered architecture to separate API communication, authentication, state management, and UI components.

**Frontend structure:**

```
src/
├── components/
│   ├── common/
│   └── layout/
│
├── features/
│   ├── auth/
│   │   ├── Login.jsx
│   │   ├── Register.jsx
│   │   └── authService.js
│   │
│   ├── products/
│   │   ├── ProductList.jsx
│   │   ├── ProductDetails.jsx
│   │   └── productService.js
│   │
│   └── orders/
│       ├── OrderList.jsx
│       └── orderService.js
│
├── hooks/
├── context/
├── services/
│   └── api.js
│
├── routes/
├── layouts/
├── App.jsx
└── main.jsx
```

**Backend structure:**

```
backend/
├── config/
├── apps/
│   ├── accounts/
│   ├── products/
│   └── orders/
│
├── requirements.txt
└── manage.py
```

**Integration workflow:**

1. Create Django models and serializers.
2. Build REST API endpoints using DRF.
3. Configure authentication and permissions.
4. Configure CORS and CSRF.
5. Create a reusable Axios instance.
6. Implement login, registration, and logout.
7. Implement product CRUD operations.
8. Implement search, filtering, and pagination.
9. Connect order and payment workflows.
10. Implement error handling, testing, and deployment.

For authentication, I would consider HttpOnly cookies with appropriate CSRF protection rather than exposing sensitive refresh tokens to JavaScript.

---

# Important Coding Challenges for Interview Practice

These are additional exercises based on the questions above. Try implementing them without copying the solutions.

1. Build a complete CRUD application.
2. Build a login and registration system.
3. Build product search with debounce.
4. Build server-side pagination.
5. Build image upload with preview.
6. Build an Axios instance with interceptors.
7. Build JWT authentication with refresh token.
8. Build protected routes with role-based access.
9. Build a shopping cart with Context API.
10. Build real-time order tracking using WebSockets.

# Final Interview Revision Checklist

- useState and useEffect
- Props and state management
- Forms and validation
- CRUD operations
- Fetch and Axios
- Axios interceptors
- Loading and error handling
- Search, filter and pagination
- Debouncing and request cancellation
- JWT authentication
- Refresh token and logout
- Protected routes
- File upload
- CORS and CSRF
- API caching
- WebSocket integration
- React + Django REST Framework architecture

**Interview tip:** For every coding question, practice explaining three things: what the code does, why you chose that approach, and how you would use it in a production project.

## My recommendation

Since you're also working with Django REST Framework, your strongest preparation project would be a React + DRF E-commerce application implementing authentication, product CRUD, search, pagination, cart, orders, and real-time notifications.

That single project can help you demonstrate many of these 50 interview topics in a practical interview.