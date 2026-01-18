# Iteration 1 – React Static Frontend

== Overview ==
Iteration 1 focuses on building the **static frontend structure** of the Profiles application using **React**. The purpose of this iteration is to establish a solid architectural foundation before adding state, authentication logic, or backend integration.

This iteration implements a **Single Page Application (SPA)** using client-side routing, reusable components, and static page layouts.

---

== Objectives ==

* Set up a React development environment using Vite
* Create a component-based page structure
* Implement client-side routing with React Router
* Ensure correct application mounting and rendering
* Avoid business logic and backend dependencies

---

== Technology Stack ==

* **React** – UI library for component-based development
* **Vite** – Development server and build tool
* **react-router-dom** – Client-side routing
* **CSS** – Basic styling

---

== Project Structure ==

```
src/
├── components/
│   └── Navbar.jsx
├── pages/
│   ├── Home.jsx
│   ├── Login.jsx
│   ├── Register.jsx
│   └── Profile.jsx
├── App.jsx
├── main.jsx
└── index.css
```

Each folder has a single responsibility:

* `components/` – Reusable UI components
* `pages/` – Route-level page components
* `App.jsx` – Application layout and routing
* `main.jsx` – React entry point

---

== Application Entry Point ==

=== main.jsx ===
`main.jsx` is the entry point of the React application. It mounts the React component tree into the DOM.

Key responsibilities:

* Locate the root DOM element (`<div id="root">`)
* Render the `<App />` component
* Enable React’s rendering lifecycle

This is achieved using:

```
ReactDOM.createRoot(...).render(<App />)
```

If this step fails, the application renders a blank page.

---

== Routing Architecture ==

=== App.jsx ===
`App.jsx` defines the global application layout and routing configuration.

Key elements:

* `<BrowserRouter>` – Enables client-side routing
* `<Routes>` – Groups route definitions
* `<Route>` – Maps URL paths to page components

Example:

```
<Route path="/login" element={<Login />} />
```

The router ensures navigation happens **without page reloads**, enabling SPA behavior.

---

== Components ==

=== Navbar ===
The Navbar is a reusable navigation component.

Responsibilities:

* Display navigation links
* Enable navigation using `Link` instead of `<a>` tags
* Prevent full page reloads

The `Link` component updates the URL while allowing React Router to control rendering.

---

== Pages ==

Each page is a **React functional component** stored in the `pages/` directory.

Pages implemented:

* Home
* Login
* Register
* Profile

All pages:

* Contain static JSX content
* Export a **default component**
* Are rendered only through routing

=== Importance of Default Exports ===

Each page **must** use:

```
export default function PageName() {}
```

Without a default export, React cannot import the component, causing a runtime error and a blank page.

---

== Styling ==

Styling is applied using `index.css` and optional component-level CSS.

Guidelines followed:

* Avoid `display: none` on `body`, `html`, or `#root`
* Ensure the root element has visible height
* Keep styles minimal and non-destructive

CSS errors can hide correctly rendered React components.

---

== How the Application Works ==

1. The browser loads `index.html`
2. `main.jsx` mounts the React app into `#root`
3. `<App />` initializes the router
4. The Navbar renders globally
5. Routes determine which page component is displayed
6. Navigation updates the URL without reloading the page

---

== Common Errors Encountered ==

* Missing `export default` in page components
* Incorrect React Router imports or aliasing
* CSS hiding rendered elements
* Not restarting the dev server after fixes

Each of these results in a **blank screen** despite correct-looking code.

---

== Key Learnings ==

* React applications rely on correct exports and imports
* Client-side routing requires strict structure
* A blank page usually indicates a runtime error
* Iterative debugging is a core React skill

---

== Outcome ==

At the end of Iteration 1, the application:

* Renders successfully
* Navigates between pages without reloads
* Uses reusable components
* Provides a clean foundation for adding state and backend logic

---

== Next Iteration ==

Iteration 2 will introduce:

* React state (`useState`)
* Controlled form inputs
* Basic client-side validation
* User interaction logic
