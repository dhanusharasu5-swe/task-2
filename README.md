# TaskFlow — Personal Task & Productivity Manager

A responsive, zero-dependency productivity web application supporting full task **CRUD** (Create, Read, Update, Delete) operations, category tagging, due dates, completion animations, real-time search, status/category filtering, drag-and-drop reordering, and automatic `localStorage` persistence.

## Features

- **Full Task CRUD:**
  - **Create:** Add tasks with a description, category (`Work`, `Personal`, `Study`, `Urgent`, `Other`), and an optional due date.
  - **Read:** View tasks with category badges, formatted due dates, overdue highlights, live status counts, and a completion progress bar.
  - **Update:** Toggle completion with a CSS checkmark and strikethrough transition, or edit any task's title, category, and due date in a modal dialog.
  - **Delete:** Remove individual tasks with a smooth slide-out animation or bulk-clear all completed tasks.
- **Filtering & Quick Search:**
  - Filter by status (**All**, **Active**, **Completed**).
  - Filter by category pills (**All**, `Work`, `Personal`, `Study`, `Urgent`, `Other`).
  - Search task descriptions in real time.
- **Drag-and-Drop Reordering:** Drag tasks using the `⋮⋮` handle to reorder priorities and save the updated order automatically.
- **Instant `localStorage` Persistence:** All changes are saved automatically under the `taskflow_tasks_v1` key so tasks survive page refreshes and browser restarts. Starter tasks are seeded only when no saved state exists.

## Tech Stack

- **HTML5:** Semantic layout, form controls, dialog markup, and native Drag and Drop API.
- **CSS3:** CSS custom properties (variables), Grid/Flexbox layouts, keyframe animations, and smooth transitions.
- **Vanilla JavaScript (ES6+):** State array management (`tasks`), DOM rendering, filtering/search logic, and `localStorage` serialization (`JSON.stringify` / `JSON.parse`).

## Getting Started

No build tools, package managers, or backend servers are required.

1. Place `index.html` and `README.md` in a project folder (for example, `taskflow-app/`).
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Firefox, Safari).

## Project Structure

```text
taskflow-app/
├── index.html   # Complete application (markup, styles, and JavaScript logic)
└── README.md    # Project documentation
