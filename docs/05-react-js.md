# React JS: Beginner to Job-Ready (3 Weeks)

You know Java, so focus on learning JavaScript's quirks first, then React's mental model: **UI = function(state)**.

## Week 5: JavaScript and React basics
**JavaScript prerequisites (2 to 3 days)**
- [ ] `let`/`const`, arrow functions, destructuring, spread/rest, template strings
- [ ] Array methods: `map`, `filter`, `reduce`, `find`
- [ ] Modules (`import`/`export`), closures, `this`, prototypes basics
- [ ] Promises, `async`/`await`, `fetch`, event loop
- [ ] TypeScript basics (types, interfaces, generics): worth learning since most teams use it

**React fundamentals (4 days)**
- [ ] Set up with Vite (`npm create vite@latest`)
- [ ] JSX, components, props, children
- [ ] State with `useState`, event handling, conditional rendering, lists and `key`
- [ ] Controlled forms
- [ ] **Build:** Todo app

## Week 6: Intermediate
- [ ] `useEffect` (dependencies, cleanup), data fetching
- [ ] `useRef`, `useMemo`, `useCallback`, custom hooks
- [ ] React Router: routes, params, protected routes, navigation
- [ ] Forms: React Hook Form + Zod validation
- [ ] Axios/fetch with interceptors, loading and error states
- [ ] TanStack Query for server state
- [ ] **Build:** Login page + product list/detail/create pages calling your Spring Boot API with JWT

## Week 7: Advanced and job-ready
- [ ] Global state: Context API, then Redux Toolkit (or Zustand)
- [ ] Performance: `React.memo`, code splitting with `lazy`/`Suspense`, avoiding re-renders
- [ ] Error boundaries, accessibility basics
- [ ] Styling: CSS Modules or Tailwind, one component library (MUI)
- [ ] Testing: Vitest/Jest + React Testing Library
- [ ] Build and deploy: environment variables, `npm run build`, serve from S3 + CloudFront
- [ ] **Build:** complete capstone UI

## Common interview questions
1. What is the virtual DOM and how does reconciliation work?
2. Props vs state. What is lifting state up?
3. Why do lists need a stable `key`?
4. Explain `useEffect` and its dependency array. What causes infinite loops?
5. `useMemo` vs `useCallback` vs `React.memo`. When do they not help?
6. Controlled vs uncontrolled components.
7. Context API vs Redux. When do you pick which?
8. How do you fetch and cache server data? (TanStack Query vs plain `useEffect`)
9. How do you handle authentication in a React SPA, including protected routes and token refresh?
10. How do you optimise a slow React app?
11. What is CORS and how do you resolve it between React and Spring Boot?
12. Client-side vs server-side rendering (Next.js basics).
13. How do you test a component?

## Resources
- Official docs: https://react.dev/learn (the best starting point)
- JavaScript: https://javascript.info
- TypeScript handbook: https://www.typescriptlang.org/docs/
