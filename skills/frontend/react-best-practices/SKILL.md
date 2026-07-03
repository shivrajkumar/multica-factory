---
name: react-best-practices
description: Conventions for writing maintainable React 19 components, hooks, state, forms, and tests. Use when authoring or reviewing React component code, deciding where state lives, or setting up component tests.
---

# React Best Practices

Apply these when writing or reviewing any React (19+) component. Prefer the simplest option that works; reach for heavier tools only when a concrete need is demonstrated.

## Component design

- Keep components small and single-purpose. If a component renders more than one clear "thing" or exceeds ~150 lines, split it.
- Colocate state with the component that uses it. Lift state only as high as the nearest common ancestor that needs it — no higher.
- Prefer composition over configuration. A component with 10+ boolean props is usually two or three components.
- Keep JSX declarative. Extract complex conditional trees into well-named subcomponents or variables, not nested ternaries.
- Props are the input contract: name them for intent (`isLoading`, `onSubmit`), not implementation.

## Hooks discipline

- Always satisfy `react-hooks/exhaustive-deps`. If a dep "shouldn't" be there, fix the underlying design (memoize the value, move it, or use a ref) — don't silence the lint.
- Extract reusable stateful logic into custom hooks (`useX`) that return a stable API. A custom hook is the reuse unit, not a util that happens to call hooks conditionally.
- Do not use `useEffect` for derived state. Compute it during render:

```tsx
// Bad: effect to sync derived value
const [full, setFull] = useState('');
useEffect(() => setFull(`${first} ${last}`), [first, last]);

// Good: derive during render
const full = `${first} ${last}`;
```

- Use `useEffect` only for synchronizing with external systems (subscriptions, DOM, network, timers). If there's no external system, you probably don't need an effect.
- Avoid effect chains (effect A sets state that triggers effect B). Collapse them into a single event handler or derived value.
- With React 19, lean on the compiler where enabled; still write code that would be correct without it (stable deps, pure render).

## State management

1. **Local state first** (`useState`/`useReducer`) for anything a single subtree needs.
2. **Context** for low-frequency, widely-read data (theme, auth user, locale). Do not put fast-changing state in context — every consumer re-renders. Split contexts by update frequency.
3. **External store** (Zustand, Redux Toolkit, Jotai) only when you have cross-cutting, frequently-updated state with many consumers, or need middleware/devtools/persistence. Justify it before adding it.
- Use `useReducer` when next state depends on previous state across several actions.

## Controlled forms

- Prefer controlled inputs bound to state, or a form library (React Hook Form) for anything nontrivial.
- Keep validation declarative (schema via Zod/Yup) and show errors near the field.
- Debounce expensive validation/async checks; never block typing.

```tsx
const { register, handleSubmit, formState: { errors } } =
  useForm({ resolver: zodResolver(schema) });
```

## Error boundaries

- Wrap route-level and risky subtrees (data widgets, third-party embeds) in an error boundary with a real fallback UI.
- Error boundaries catch render/lifecycle errors, not event-handler or async errors — handle those with try/catch and state.
- Pair with Suspense boundaries for loading states.

## Testing (React Testing Library)

- Test behavior, not implementation. Query by role/label/text as a user would (`getByRole`, `getByLabelText`), not by test-id unless nothing else is stable.
- Assert on rendered output and user-visible effects, not on internal state or function calls.
- Use `userEvent` over `fireEvent` for realistic interaction.
- Avoid snapshot tests for logic; use them sparingly for stable presentational markup.
- One behavior per test; the test name states the behavior.

```tsx
await userEvent.click(screen.getByRole('button', { name: /save/i }));
expect(screen.getByText(/saved/i)).toBeInTheDocument();
```

## Anti-patterns to flag

- **Prop drilling** more than 2–3 levels → introduce context or composition (pass JSX children), or colocate state.
- **`key={index}`** on lists that reorder/insert/delete → use a stable id. Index keys cause state bleed and wrong re-renders.
- **Giant components** doing fetch + transform + render + form → split by concern.
- **`useEffect` chains** and effect-driven derived state → derive in render or handle in events.
- **Inline object/array/function props** passed to memoized children defeat memoization → memoize or hoist when it matters.
- **Overusing `useMemo`/`useCallback`** everywhere → only memoize when you've measured a cost or need referential stability for a dep.
- **Mutating state** directly → always produce new references.
- **Fetching in `useEffect`** for data the framework can load (see Next.js server components) → move it server-side.
