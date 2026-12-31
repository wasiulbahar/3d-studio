# Frontend Architecture

## Stack selection
Choose the least complex stack that meets the requirements and fits the existing project. Preserve existing frameworks and package managers. Do not migrate stacks without a clear reason.

- Static informational site: semantic HTML, CSS, and minimal JavaScript may be best.
- Component-driven site: use the repository's React/Vue/Svelte or other established framework.
- Existing Vite/Next.js application: follow its conventions and scripts.
- Content-heavy site: consider the existing CMS or content source before introducing a new one.
- Interactive 3D: isolate the 3D canvas in a component so the rest of the site remains usable if WebGL fails.

## Component architecture
Separate layout, navigation, content sections, forms, reusable controls, and visual effects. Keep components focused. Avoid unnecessary abstractions for a small site. Use shared tokens and components for repeated patterns.

## State and interactions
Use the simplest reliable state approach. Provide loading, empty, success, validation, and error states where relevant. Forms should validate inputs, explain errors, and avoid claiming submission succeeded unless a real endpoint confirms it.

## Data and security
Never expose API secrets in client code. Use environment variables and server-side routes for private credentials. Validate untrusted input. Do not invent backend functionality; clearly label mock data and demo-only interactions.

## Tooling
Inspect package scripts and lockfiles before installing dependencies. Prefer existing dependencies. Avoid unnecessary packages and destructive package-manager changes. Run available formatting, lint, type, test, and build commands.

## Maintainability
Use clear names, predictable file organisation, responsive CSS, and concise comments for non-obvious logic. Keep configuration reproducible and document environment variables without including secret values.
