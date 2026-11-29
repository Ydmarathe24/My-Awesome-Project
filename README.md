# My Awesome Project

A polished, responsive task workspace built with **React, TypeScript, and Vite**. It gives you a simple home for planning work, tracking progress, and staying focused.

![Project preview](docs/preview-placeholder.png)

## Features

- Responsive workspace layout with desktop sidebar and mobile-friendly navigation
- Create tasks with a title, project, priority, and due date
- Complete, delete, and filter tasks
- Search across tasks
- Overview cards for total, completed, and remaining work
- Progress visualization and upcoming task list
- Persistent task data using `localStorage`
- Typed React components and strict TypeScript configuration

## Tech stack

- React 18 + TypeScript
- Vite 6
- Lucide React icons
- CSS with responsive layouts and design tokens
- Browser `localStorage` for local persistence

## Getting started

### Requirements

- Node.js 20.19+ or 22.12+
- npm 10+

### Install and run

```bash
git clone https://github.com/YOUR_USERNAME/my-awesome-project.git
cd my-awesome-project
npm install
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`).

### Production build

```bash
npm run lint
npm run build
npm run preview
```

The production-ready site is generated in `dist/`.

## Project structure

```text
my-awesome-project/
├── public/
├── src/
│   ├── components/
│   │   ├── Header.tsx
│   │   ├── Sidebar.tsx
│   │   ├── StatCard.tsx
│   │   ├── TaskForm.tsx
│   │   └── TaskItem.tsx
│   ├── data/
│   │   └── initialTasks.ts
│   ├── hooks/
│   │   └── useTasks.ts
│   ├── types/
│   │   └── task.ts
│   ├── App.tsx
│   ├── main.tsx
│   └── styles.css
├── .env.example
├── .gitignore
├── eslint.config.js
├── index.html
├── package.json
├── tsconfig*.json
└── vite.config.ts
```

## Customization

- Edit the starter tasks in `src/data/initialTasks.ts`.
- Adjust colors, spacing, and typography in the `:root` variables in `src/styles.css`.
- Task data is stored in the browser under `awesome-project-tasks`. Clearing browser storage resets it to the starter data.

## Deploy

Build the project with `npm run build`, then deploy the `dist/` directory to any static host such as Vercel, Netlify, or GitHub Pages. For GitHub Pages, configure the Vite `base` option if deploying under a repository subpath.

## Roadmap ideas

- Add authentication and cloud sync
- Add team workspaces and task assignments
- Add calendar and drag-and-drop scheduling
- Add automated tests and CI checks

## License

MIT — see [LICENSE](LICENSE).
