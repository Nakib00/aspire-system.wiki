# React Coding Standards

This page defines the coding standards for the ASPIRE frontend. Every team member should follow these rules so that the codebase stays consistent, readable, and easy to review.

---

## 1. Project Structure

Group files by feature, not by file type. Keep each role's screens in their own folder.

```
src/
├── components/        Reusable UI pieces (Button, Table, Modal)
├── pages/             Full screens, grouped by role
│   ├── superAdmin/
│   ├── centerAdmin/
│   ├── teacher/
│   ├── parent/
│   └── student/
├── hooks/             Custom hooks (useAuth, useAttendance)
├── services/          API calls
├── context/           Global state providers
├── utils/             Helper functions
└── App.jsx
```

---

## 2. Naming Conventions

| Item | Convention | Example |
|---|---|---|
| Component file and name | PascalCase | `StudentCard.jsx`, `StudentCard` |
| Hook | camelCase, starts with `use` | `useAttendance.js` |
| Function and variable | camelCase | `fetchStudents`, `totalFee` |
| Constant | UPPER_SNAKE_CASE | `MAX_UPLOAD_SIZE` |
| Event handler | `handle` + event | `handleSubmit`, `handleChange` |
| Boolean | starts with `is`, `has`, or `can` | `isLoading`, `hasError` |
| CSS class | kebab-case | `student-card` |

Component names must describe what the component shows, not how it is built. Use `AttendanceTable`, not `Table2`.

---

## 3. Components

Use functional components with hooks only. Class components are not allowed.

```jsx
function StudentCard({ name, attendanceRate }) {
  return (
    <div className="student-card">
      <h3>{name}</h3>
      <p>Attendance: {attendanceRate}%</p>
    </div>
  );
}

export default StudentCard;
```

Rules:

- One component per file.
- Use a default export for the main component of a file.
- Keep components under about 150 lines. If a component grows larger, split it into smaller components.
- Do not put API calls or heavy logic directly inside JSX. Move them into hooks or services.

---

## 4. Props

- Destructure props in the function signature.
- Define the expected props clearly. Use PropTypes or TypeScript types if the team uses them.
- Do not pass more props than a component needs. If you pass many props, consider passing a single object.

```jsx
function GradeBadge({ score, maxScore }) {
  const percentage = Math.round((score / maxScore) * 100);

  return <span className="grade-badge">{percentage}%</span>;
}

export default GradeBadge;
```

---

## 5. State Management

- Keep state as close as possible to where it is used.
- Use `useState` for local UI state such as form inputs and toggles.
- Use Context only for data needed across many components, such as the logged-in user and their role.
- Never store the same data in two places. Derive values instead of duplicating them.

```jsx
function FeeSummary({ invoices }) {
  const totalDue = invoices
    .filter((invoice) => invoice.status === "unpaid")
    .reduce((sum, invoice) => sum + invoice.amount, 0);

  return <p>Total due: {totalDue} BDT</p>;
}

export default FeeSummary;
```

---

## 6. Hooks

- Hooks must be called at the top level of a component or another hook, never inside conditions or loops.
- Every `useEffect` that fetches data must handle cleanup or cancellation.
- Custom hooks must start with `use`.
- Dependency arrays must be complete. Do not disable the lint rule to hide a warning.

```jsx
import { useEffect, useState } from "react";
import { getAttendance } from "../services/attendanceService";

export function useAttendance(studentId) {
  const [records, setRecords] = useState([]);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    let isActive = true;

    getAttendance(studentId).then((data) => {
      if (isActive) {
        setRecords(data);
        setIsLoading(false);
      }
    });

    return () => {
      isActive = false;
    };
  }, [studentId]);

  return { records, isLoading };
}
```

---

## 7. Rendering Rules

- Always provide a `key` when rendering lists. Use a stable ID, not the array index.
- Handle loading and error states explicitly.
- Avoid deeply nested ternary expressions. Use early returns or small helper components instead.

```jsx
function StudentList({ students, isLoading, error }) {
  if (isLoading) {
    return <p>Loading students...</p>;
  }

  if (error) {
    return <p>Could not load students. Please try again.</p>;
  }

  if (students.length === 0) {
    return <p>No students found.</p>;
  }

  return (
    <ul>
      {students.map((student) => (
        <li key={student.id}>{student.name}</li>
      ))}
    </ul>
  );
}

export default StudentList;
```

---

## 8. Services and API Calls

- All API calls go through the `services/` folder. Components must not call `fetch` or `axios` directly.
- Every service function returns data or throws an error. It never returns `undefined` silently.
- Use one shared base URL from the environment file.

```js
const BASE_URL = import.meta.env.VITE_API_URL;

export async function getStudents(centerId) {
  const response = await fetch(`${BASE_URL}/centers/${centerId}/students`);

  if (!response.ok) {
    throw new Error("Failed to fetch students");
  }

  return response.json();
}
```

---

## 9. Role-Based Access

- Check the user's role in one place, such as a route guard component.
- Never rely only on hiding a button. Also protect the route and the API.

```jsx
function RequireRole({ allowedRoles, userRole, children }) {
  if (!allowedRoles.includes(userRole)) {
    return <p>You do not have permission to view this page.</p>;
  }

  return children;
}

export default RequireRole;
```

---

## 10. Styling

- Use one approach across the project (CSS Modules or a single global CSS file). Do not mix inline styles with many different methods.
- Avoid inline styles except for dynamic values.
- Use the class names defined in the design system so the UI looks consistent across roles.

---

## 11. Formatting

- Indentation: 2 spaces.
- Use double quotes for JSX attributes and single or double quotes consistently for JavaScript (choose one per project and keep it).
- Always end statements with a semicolon.
- Maximum line length: 100 characters.
- Remove unused imports, variables, and dead code before committing.
- Run the formatter (Prettier) and linter (ESLint) before every commit.

---

## 12. Imports

Order imports in this sequence, with a blank line between groups:

1. External libraries (`react`, `react-router-dom`)
2. Internal components and pages
3. Hooks, services, and utilities
4. Styles

```jsx
import { useState } from "react";
import { useNavigate } from "react-router-dom";

import Button from "../components/Button";

import { useAuth } from "../hooks/useAuth";
import { loginUser } from "../services/authService";

import "./Login.css";
```

---

## 13. Git and Pull Request Rules

- Work on a feature branch, for example `feature/teacher-attendance`. Never push directly to `main`.
- Write commit messages in the form `type(scope): short description`, for example `feat(teacher): add attendance form`.
- Each pull request must be reviewed by at least one other team member before merging.
- Keep pull requests small and focused on one task.
