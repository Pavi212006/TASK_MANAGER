# Student Task Manager

A browser-based task manager built with HTML, CSS, and vanilla JavaScript. It stores tasks in the browser, so no account or backend is required.

## Features

- Add tasks and reject blank input.
- Mark tasks as active or completed.
- Filter tasks by all, active, or completed.
- Delete individual tasks.
- Clear completed tasks.
- Save task data in browser local storage.
- Migrate tasks saved by an earlier version.
- Responsive layout and keyboard focus styles.

## Technologies

- HTML5
- CSS3
- JavaScript
- Browser Local Storage

## Run locally

1. Clone the repository.
2. Open the project folder in VS Code.
3. Open `index.html` in a browser, or use the Live Server extension.
4. Add a task and refresh the page to check that it is still saved.

No package installation or backend server is needed.

## How it works

Tasks are stored as objects containing an ID, title, and completion status. When a task is added, completed, deleted, or cleared, the task list is updated and saved to local storage. The page is then rendered using the updated list.

## Tests

Run the regression tests with Node.js:

```bash
node --test tests/task-manager-regression.test.cjs
```

The tests cover task creation, blank input, completion, deletion, filtering, clearing completed tasks, migration, and safe text rendering.

## Limitations

Tasks are saved only in the current browser profile and website origin. They do not sync across devices, and clearing browser storage can remove them.
