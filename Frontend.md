This wiki is intended to help new contributors understand how Epsilon is organized, how to set up a local development environment, and how to contribute features without breaking existing functionality.

> [!Note]
> This wiki covers the frontend repository. The backend and serverless functions live in separate repositories ([epsilon‑database](https://github.com/stuysu/epsilon-database) and [epsilon‑functions](https://github.com/stuysu/epsilon-functions)).

## Overview

The Epsilon frontend is a TypeScript + React application built with [Create React App](https://create-react-app.dev/) and deployed to Netlify. It serves as the primary interface for several services such as **StuyActivities**, **Calendar**, **Opportunities** (in development), and other modules. Epsilon is designed with the mission of expansibility.

At a high level the application is split into **assets**, **shared UI components**, **modules** (with each module having their own pages and unique components), and **context providers**. Contexts wrap the React component tree and provide global state (e.g. the logged‑in user, organization list, and theme). The contexts talk to the Supabase client which in turn communicates with a hosted PostgreSQL database.

## Prerequisites

Before you start, ensure you have the following installed:

* **Node.js** in an active LTS release (≥16). Supabase’s JavaScript client only supports active LTS Node versions.
* **npm** (ships with Node) or **yarn**. The repository uses npm by default; yarn works but always check consistency.
* **Git** for version control.
* An editor with TypeScript support. [WebStorm](https://www.jetbrains.com/webstorm/) is recommended as it is easy to use and has a suite of integrated development tools.

## Getting started

1. **Clone** the repository:

   ```bash
   git clone https://github.com/stuysu/epsilon.git
   cd epsilon
   ```

2. **Install dependencies**.  The project uses `react-scripts` so all dependencies live in `package.json`.  Install them with:

   ```bash
   npm i
   ```

3. **Create your `.env` file**.  The application relies on three environment variables to connect to Supabase and to determine the public URL.  Copy `.env.example` (if provided) or create a new `.env` file at the project root with the following variables:

   ```bash
   REACT_APP_PUBLIC_URL=http://localhost:3000
   REACT_APP_SUPABASE_URL=<your-supabase-url>
   REACT_APP_SUPABASE_ANON_KEY=<your-supabase-anon-key>
   ```
   These correspond to constants defined in `src/config/constants.ts` (`PUBLIC_URL`, `SUPABASE_URL` and `SUPABASE_ANON_KEY`).  `PUBLIC_URL` is the domain of the website, `SUPABASE_URL` is the URL where Supabase is hosted (often `http://localhost:8000` when running locally) and `SUPABASE_ANON_KEY` is the public API key used by anonymous clients.  The `REACT_APP_` prefix is required by Create React App for variables to be injected into the client bundle.  The defaults in `constants.ts` point to the production instance if no environment variables are set, but you should override them in development.  If you need to test against the production database locally, you can temporarily replace these variables with the production values **without committing them to version control**.

4. **Run the development server** with `npm start`.  This invokes `react-scripts start`, which compiles the app in development mode and serves it at `http://localhost:3000` with hot module reloading.  The first run may take a minute while TypeScript type‑checking completes.

5. **Format your code**.  A Prettier configuration is included.  Run `npm run prettier` before committing to ensure consistent style; this is enforced by Continuous Integration as explained in the contributing guide.

6. **Run tests**.  The project includes a few unit tests with [React Testing Library](https://testing-library.com/) and Jest.  Use `npm test` to run them.  At present there is little test coverage, so manual testing across states (authenticated vs unauthenticated, dark vs light mode, mobile vs desktop) is important.

## Structure

The `src/` folder contains all of the TypeScript/React code.  Key directories are:

| Path | Purpose |
| --- | --- |
| `src/index.tsx` | Entry point.  Wraps the app in React contexts and renders into the DOM. |
| `src/App.tsx` | Sets up the overall component tree: MUI ThemeProvider, date pickers, `SnackbarProvider` (for notifications), custom scrollbars and the root router (`Pages`). |
| `src/modules/` | Each major feature (e.g. `home`, `calendar`, `stuyactivities`, `about`, `valentines`, `user`) lives here.  Modules expose an `index.tsx` for routing and may have further `components/`, `pages/` or `org_admin/` subfolders for complex views. |
| `src/components/ui/` | Shared UI elements such as `NavBar`, `AlertDisplay`, various form inputs, buttons and dialogs.  These should be used across modules to ensure consistent look and feel. |
| `src/contexts/` | React context providers that manage global state.  `ThemeProvider` provides light/dark theming; `UserProvider` handles authentication state and fetches the logged‑in user from Supabase; `OrgListProvider` caches the list of organisations; `OrgContext` holds the state of the currently viewed organisation. |
| `src/lib/` | Utility libraries.  Currently only `supabaseClient.ts` which creates and exports a single Supabase client.  The client is initialised by passing a URL and anon key to `createClient()`. |
| `src/config/` | Configuration such as `constants.ts` (default URLs/keys) and `routes.ts` (declared top‑level paths). |
| `src/utils/` | Helper functions used across modules: sorting meetings, formatting strings or mapping organisation fields. |
| `src/styles/` | Global CSS and transition styles.  See `app.css` and `transitions.css` for page transitions and root styling. |
| `public/` | Static assets served at the root.  This contains images (logos, taglines, icons), fonts, the HTML template (`index.html`) and Netlify redirects (`_redirects`).  Only files in `public/` can be referenced in the HTML template. |

Modules are loaded lazily via `React.lazy` and `Suspense` in `src/modules/index.tsx`.  Routes are declared there so new modules require adding a route and import.  See the existing paths in `src/config/routes.ts` for the allowed StuyActivities sub‑routes.

## Supabase

Data storage and authentication are powered by [Supabase](https://supabase.com/).  This project uses the `@supabase/supabase-js` library, which can be installed with npm.  A single client is created in `src/lib/supabaseClient.ts` by calling `createClient(SUPABASE_URL, SUPABASE_ANON_KEY)`.  This client manages all communication with the PostgreSQL database and authentication.

### Authentication

Authentication is handled using Supabase’s magic link/Google provider via `supabase.auth`.  The `UserProvider` listens for auth state changes and fetches the corresponding row from the `users` table on login.  It populates a `UserContext` object with user details (id, name, grade, membership list, permissions) or resets it on sign‑out.  The provider also derives the user’s grade based on graduation year.

To sign users in or out from a component, call the Supabase auth methods directly or use the Supabase Auth UI component library.  For example:

```tsx
import { supabase } from '../lib/supabaseClient';

// sign in with Google
const { error } = await supabase.auth.signInWithOAuth({ provider: 'google' });

// sign out
await supabase.auth.signOut();
```

### Database access

Supabase provides a query builder for Postgres tables.  Most modules fetch data within `useEffect` hooks.  For example, the StuyActivities organisation page selects an organisation, its memberships, meetings and posts from the `organizations` table, using `.select()` with nested queries.  Remember that Supabase returns arrays; always check for empty results and handle error objects returned by queries.

#### Fundamental operations

Supabase queries map directly to SQL.  You can perform four basic operations:

| Operation | Example | Notes |
| --- | --- | --- |
| **Select** | `supabase.from('organizations').select('*')` | Returns an array of records matching the criteria.  Use `.eq()`, `.neq()`, `.lt()`, `.range()`, etc. to filter or paginate results. |
| **Insert** | `supabase.from('posts').insert({ title: 'Hello', content: '...' })` | Inserts new rows.  The response includes the inserted rows if the function has read permissions. |
| **Update** | `supabase.from('meetings').update({ title: 'Updated' }).eq('id', id)` | Updates rows matching a filter. |
| **Delete** | `supabase.from('memberships').delete().eq('id', id)` | Deletes rows matching a filter. |

Supabase enforces **row‑level security** on the database.  When you call these methods from the client, the request is automatically authenticated using the user’s session token, so you do not need to handle permissions manually.  If a user doesn’t have permission to perform the operation, Supabase will return an error.

Supabase also supports **stored procedures (functions)** defined in your Postgres database.  You can call them via `supabase.rpc('function_name', { param1: value })`.  Functions are useful for complex operations that would otherwise require multiple queries or complicated joins.  Additionally, Supabase **Edge functions** allow you to deploy custom HTTP endpoints (similar to Express routes) that run on the edge.  You can interact with these functions using standard `fetch()` calls.

If all you need are the four basic operations above, you may never have to write or deploy back‑end code.  However, if you need to modify the database schema or write a new function, remember to set `REACT_APP_SUPABASE_URL` and `REACT_APP_SUPABASE_ANON_KEY` in your local environment to point to the **development** Supabase instance and never commit those changes.

When creating new tables or RPC functions in the back‑end, you can call them via the client with `supabase.rpc('function_name', params)` or `.from('table').select(...)`.  Keep database logic out of the UI components by adding helper functions in `src/utils/` or separate hooks.

### Environment

The anon key used in the client has limited privileges suitable for public use.  Admin or service‑role keys should stay on the server.  Local development uses a `.env` file (ignored by Git) while production values are configured in Netlify.

> [!Caution]
> Never commit secret keys!

#### Developing against the production database

Sometimes you may want to run the client against the production database while still working locally (for example to test features against real data).  You can point your local `.env` at the production Supabase project, but authentication becomes tricky because Google sign‑in will redirect you back to the production site.  To sign in on your local host without hosting your own back‑end:

1. **Sign in** on the production website (<https://epsilon.stuysu.org/>) using the account you want to test with.
2. **Open your browser’s developer console** on the production site and run:

   ```js
   window.localStorage.getItem('sb-base-auth-token')
   ```

   Copy the returned token (including the quotes).

3. **Switch to your local site** (e.g. `http://localhost:3000`) with your `.env` variables pointing to the production Supabase project.  In the console run:

   ```js
   window.localStorage.setItem('sb-base-auth-token', <TOKEN>)
   ```

   Replace `<TOKEN>` with the token you copied in step 2.  You may need to paste using **Ctrl + Shift + V** so the console does not escape the quotes.

4. **Refresh** the page.  Your local client will now consider you signed in using the production session.

> [!Warning]
> Be mindful of what you're doing and do not perform destructive actions when using the production database.

When you are done testing, remove the token from localStorage or switch your `.env` back to the development Supabase project.

## Routing

Routing is provided by `react-router-dom` v6.  The top‑level `Pages` component declares all public routes and uses `React.Suspense` to lazily load large modules.  Nested routes exist inside modules such as `stuyactivities/orgs/` and `stuyactivities/admin/`.  Dynamic segments (e.g. `/:orgUrl/*`) map to organisation pages; these components use `useParams()` to read URL parameters and fetch data.  When adding a new page:

1. Create a folder under `src/modules/yourFeature` with an `index.tsx` that exports your component.
2. Import your component into `src/modules/index.tsx` using `React.lazy()` for code splitting.
3. Add a `<Route>` entry with its path and `Component` prop pointing to your component.  For example:
   ```tsx
   const MyFeature = lazy(() => import('./myFeature'));
   ...
   <Route path='/my-feature' Component={MyFeature} />
   ```
4. If the page should appear in the top navigation, update `src/config/routes.ts` or the `topNavItems` array to add a label and icon.

### Navigational components

* **NavBar** – The bottom navigation bar on mobile and side bar on desktop.  Items are defined in `topNavItems` and include labels, icons and whether the link is external.  Internal links use `<Link>` from `react-router-dom`.  External links use `<a>` with `target='_blank'`.
* **ContextualNavBar** – A thin bar that appears below the top edge.  It changes based on the active module (e.g. StuyActivities vs Calendar).
* **OrgNav** – The side navigation inside an organisation page showing tabs like Overview, Charter, Meetings, Audit, Members, Stream and Admin (for users with permissions).

## States & Contexts

Global state is kept using React Contexts:

| Context | Purpose |
| --- | --- |
| **ThemeContext** | Stores whether dark mode is enabled (`colorMode`) and exposes a `toggleColorMode` function.  The context is provided by `ThemeProvider`, which calls MUI’s `createTheme()` to generate a palette and typography.  Theme values (colours, fonts) are defined in `src/contexts/ThemeProvider.tsx`.  The dark palette uses near‑black backgrounds and desaturated greys, while the light palette uses muted greys to reduce contrast. |
| **UserContext** | Holds the logged‑in user’s state (id, name, email, grade, memberships, permissions).  Provided by `UserProvider`, which fetches the user profile on mount via Supabase.  It also listens for auth state changes to reset or update the context. |
| **OrgListContext** | Fetches and caches the list of all organisations from the `organizations` table at start‑up.  Useful for search and dropdowns. |
| **OrgContext** | Used on organisation pages to store the currently selected organisation along with memberships, meetings and posts.  Pages inside `stuyactivities/orgs` consume this context rather than repeatedly fetching the same data. |

Use the custom hooks (`useContext`, `useOrgList`, etc.) to read values from these contexts.  Avoid passing props through many levels when the data belongs globally.

### Context example

To illustrate how contexts work, here is a simplified example using the `UserContext`.  A context defines the shape of the data and provides a default value:

```tsx
// src/contexts/UserContext.tsx
import React from 'react';

const UserContext = React.createContext<UserContextType>({
    signed_in: false,
    admin: false,
    id: -1,
    first_name: '',
    last_name: '',
    email: '',
    picture: '',
    grade: -1,
    memberships: [],
    is_faculty: false,
    active: false,
});

export default UserContext;
```

The `UserProvider` fetches data from Supabase and provides a value to the context:

```tsx
// src/contexts/UserProvider.tsx
const UserProvider = ({ children }: { children: React.ReactNode }) => {
    const [value, setValue] = React.useState<UserContextType>(/* initial state */);
    // fetch session and user profile from Supabase ...
    return (
        <UserContext.Provider value={value}>{children}</UserContext.Provider>
    );
};
```

Wrap your app with the provider (see `src/App.tsx`):

```tsx
<UserProvider>
    <Pages />
</UserProvider>
```

In any component inside the provider you can read the user without prop drilling:

```tsx
import { useContext } from 'react';
import UserContext from '../contexts/UserContext';

const Greeting = () => {
    const user = useContext(UserContext);
    return <p>Hi {user.first_name}</p>;
};
```

Organisation pages use a similar pattern with `OrgContext`.  The `OrgRouter` sets the current organisation in the context and nested pages (Overview, Members, Stream, etc.) read it via `useContext(OrgContext)`.  When reusing these components outside of the organisation pages, ensure that the appropriate context is provided; otherwise calls to `useContext` will return the default value.

## Design

Epsilon uses a combination of **Tailwind** for styling, **Radix Primitives** for base UI components, **CSS Variables** for theming, and a few custom classes for subtle effects. We also developed our own reusable components according to our new design system.

### New design system

> [!Tip]
> Before you start reading this section, consider this story about [plumbing & MUI](https://medium.com/@alexponomarev/why-we-ditched-material-ui-for-the-long-haul-97677d708af4).

Historically, Epsilon has relied heavily on Material UI components.  MUI provided a quick way to prototype pages and comes with a rich set of form controls, buttons and dialogs. However, this approach has caused several issues:

* **Multiple design systems** – As new pages were built from scratch post-redesign, we sometimes bypassed MUI and wrote bespoke components.  This has resulted in a patchwork of MUI‑styled widgets alongside custom HTML/CSS.  Maintaining consistent spacing, typography and colors across these different paradigms is difficult.
* **Limited customization** – MUI theming works well for generic, standard Material Design, but it is not designed for our new fully custom design system.  Overriding component styles often requires deep selectors and can produce unexpected side effects.  Once you customize one layer of the MUI theme, you frequently have to override nested elements as well, which becomes fragile and hard to test.
* **CSS overrides are error‑prone** – To achieve Epsilon’s distinct aesthetic we had to override many default MUI styles.  These overrides live in multiple CSS files and styled components, and small changes can easily break layouts or introduce regressions, especially when switching between dark and light modes.
* **Huge Bundle Size** – Self explanatory. Radix Primitives is 93% smaller than the size of MUI.

To address these problems the team is beginning to incrementally adopt [Radix UI primitives](https://www.radix-ui.com/primitives).  Radix provides low‑level, unstyled UI primitives such as dialogs, checkboxes and popovers.  These components are small, composable and accessible by default.

***

By combining Radix primitives with our own styles, we avoid the heavy weight of a full component library and gain complete control over the look and feel.  The plan is to:

1. **Abstract common patterns** – As our new design system stabilises, wrap frequently used layouts (such as the “block list” used to display organisation posts or members) into reusable components.  These will live in a new `src/components/design-system/` folder and expose props for content rather than direct styling.  This prevents duplicating chunks of CSS and makes it easier to update the design later.
2. **Parametrise colours and metrics** – To support light mode, all colours and spacing values need to come from a central theme file. Switching the theme then becomes a matter of toggling a set of parameters rather than manually overriding classes.
3. **Gradual migration** – There is no immediate need to remove MUI entirely.  Instead, start by replacing new components with Radix primitives and custom styles.

> [!Tip]
> Simply put, for existing MUI pages, avoid further deep customisation. When implementing new features, avoid using MUI. You may not know it, but you might just be using a `<Box>` instead of a `<section>`.

This approach gives us the flexibility of building a **bespoke Epsilon design system** without rewriting the entire UI at once.  As you create new components, prefer Radix primitives and place shared styles in the design‑system directory.  When modifying legacy MUI components, document overrides and consider whether moving to a custom primitive would reduce complexity.

### Design file

> [!Important]
> The full design for Epsilon is available for live access. You are strongly recommended to consult it before you start developing anything visual.

The Figma file for Epsilon is located [here](https://www.figma.com/design/WfaOkjsU63VjVD1sdmSTXu/Epsilon-Design-File-Revision-1?node-id=0-1&t=xuEKneeUJMZXyrt1-1). Whether you are developing a feature which has been demonstrated in the design file, or creating a new page entirely, you should always be following the design to keep Epsilon's visuals cohesive and its UX sensible.

If you are unsure how to implement something, always ask the team first.

### Press Kit
The [Press Kit](https://github.com/willpill/Epsilon-Press-Kit/archive/refs/heads/main.zip) is available here, for guidelines on how to present the Epsilon wordmark, as well as wordmark downloads in multiple styles.

### Implementation Considerations
* **Tailwind** – The project is configured with Tailwind (`tailwind.config.js`).  Tailwind classes are used for the bulk of the styling.  Only `public/**` and `src/**/*.{js,jsx,ts,tsx}` are scanned for classes.
* **Icons** – Icons are loaded from the [Boxicons](https://boxicons.com/) CDN (`bx bx-...` classes).  To add a new icon, find its class name on Boxicons **v2** and include `<i className='bx bx-icon-name'>`.
* **Responsive design** – We currently use MUI’s `useMediaQuery` hook to adapt layouts. As we phase out of MUI, you are strongly recommended to use Tailwind breakpoint targets.
* **Semantics** – This is previously something we have not abided by. However, we should now try to adopt semantic HTML elements where possible. For example, we now put the `NavBar` in a `<nav>` element, and put `Post` in an `<article>` element.
* **Color Accessibility** – Try to ensure that colors have sufficient contrast per WCAG AA guidelines.
* Why is my theming behavior broken? With MUI, the theme is defined in `ThemeProvider`.  Colors, typography and some component styles (Dialogs, DialogActions) were individually customized. Be sure to migrate these components out.

### Design Tokens
> [!Important]
> Do not modify existing design tokens!
* **CSS Styles** – Global styles live in `src/styles/app.css`. Colors are designed carefully for both light and dark themes as variables. Typography is also defined here for each heading level and body text.
* **Transition Animations** - These are located in `src/styles/transitions.css`. When adding new animations or page transitions, extend the transition file instead of inline styles.
* **Tailwind Config** - `tailwind.config.js` defines our Tailwind styles. With our color palette, definition is provided from the CSS variables defined in `app.css`. For example, to use the `secondary layer` as background, simply affix the class `bg-layer-2`.

## Forms and inputs

Forms in Epsilon use a mixture of MUI components (e.g. `TextField`, `Select`, `DatePicker`) and custom form inputs in `src/components/ui/forms/`.

* Always provide labels, helper text and error states.  MUI text fields support a `helperText` prop for inline hints and a `FormHelperText` component.
* Validate client‑side when possible, but also handle error messages returned by Supabase in case of server‑side validation failures.

## Performance

- Large modules such as StuyActivities, Calendar and Profile are imported via `React.lazy()` and rendered inside `<Suspense fallback={<Loading />}>`.  This reduces the size of the initial bundle and improves perceived performance.  When creating new modules, follow the same pattern.  If a module becomes large, split it into separate routes or components and load them lazily.
- Avoid unnecessary re-renders by memoising components (`React.memo`) and callbacks (`useCallback`).  Heavy operations (sorting, filtering) should be wrapped in `useMemo`.
- Instead of loading all meetings or posts, implement pagination using Supabase’s `.range()` method to fetch items in chunks.  Provide infinite scrolling where appropriate.

## Developing new features

When adding a completely new feature, keep the following in mind:

1. **Design** – Refer to the design (above) to match visuals.  If no design exists, maintain consistency with existing pages.
2. **Routing** – Create a new folder in `src/modules/` with an `index.tsx` file.  Use `React.lazy()` in `src/modules/index.tsx` to import it and add a `<Route>` entry.  Define any sub‑routes inside your module.
3. **State** – Decide whether to use existing contexts or create a new context for your module.  If the state is local to the page, manage it with `useState` or `useReducer`.  For shared state (e.g. list of items across pages), create a context in `src/contexts/` and provide it near the root.
4. **Data fetching** – Use Supabase’s query builder.  For complex or repeated queries, create helper functions or custom hooks (e.g. `useMeetings()` or `usePosts()`) to encapsulate fetch logic and error handling.
5. **Authentication / Permissions** – Check `UserContext` to determine if the user is signed in (`user.signed_in`), is an admin (`user.admin`) or has specific permissions (`user.permission`).  Hide or disable UI elements accordingly.

### Deployment and CI

The repository is deployed via Netlify.  When a pull request is merged to the main branch, Netlify automatically builds and deploys the site.  Ensure all tests pass and Prettier formatting is applied before pushing changes.  The [contributing guide](https://github.com/stuysu/epsilon/wiki) (or the local `CONTRIBUTING.md`) provides the detailed process for submitting changes:

* Test your changes under different states (authenticated vs unauthenticated, direct navigation vs link click, dark mode vs light mode).  The guide recommends checking slow network conditions and error states before submitting.
* Run Prettier via `npm run prettier` to conform to style guidelines.
* Create a pull request, linking it to any open issues using GitHub’s keywords.  Request a review from a Director.  Changes are merged without squashing to preserve commit history.

## Troubleshooting

### “Unhandled error” on Supabase queries

Check that your `.env` values are correct and that your Supabase project has the necessary tables and policies.  Inspect the error returned from the query (Supabase returns an `error` object).  Ensure that the anon key has permission to read the tables in question.

### Styles look different in production

Production builds are minified and hashed.  Check that you are not referencing files outside of `public/` or hard‑coding absolute paths.  Use `%PUBLIC_URL%` in `index.html` and `PUBLIC_URL` in your React code to build correct paths.  In our README the stack is declared with `typescript + react -> netlify`; Netlify handles the root path for you.

## Further reading

* [Supabase](https://supabase.com/docs/reference/javascript/start).
* [Material UI](https://mui.com/material-ui/customization/theming/)
* [React Router](https://reactrouter.com/en/6.22.0)
* [Tailwind Syling](https://tailwindcss.com/docs/styling-with-utility-classes)
* [react‑typescript cheatsheet](https://react-typescript-cheatsheet.netlify.app/)
