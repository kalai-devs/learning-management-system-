# SmartLearn — Online Learning Management System

A modern, responsive EdTech frontend built with React, Vite, and React Router. Includes student, instructor, and admin experiences with mock data, ready to connect to a Java Spring Boot REST API later.

## Getting Started

```bash
npm install
npm run dev
```

Then open the printed local URL (typically http://localhost:5173).

To build for production:

```bash
npm run build
```

Output goes to `dist/`.

## Tech Stack

- React 19 + Vite
- React Router (client-side routing)
- lucide-react (icons)
- Plain CSS with a design-token system (`src/styles/tokens.css`, `src/styles/global.css`) — no CSS framework, so styles are easy to hand-edit

## Project Structure

```
src/
  components/     Reusable UI: Navbar, Footer, Sidebar, CourseCard, StatCard, Rating, ProgressBar, BarChart
  layouts/        PublicLayout (marketing pages), DashboardLayout (student/instructor/admin shells)
  data/           mockData.js (courses, users, quizzes, notifications...), navConfig.js (sidebar links per role)
  pages/          Public pages, plus student/, instructor/, admin/ route pages
  styles/         Design tokens + global stylesheet
```

## Routes

Public: `/`, `/courses`, `/courses/:id`, `/login`, `/register`, `/about`, `/contact`

Student: `/student/dashboard`, `/student/my-learning`, `/student/course/:id/learn`, `/student/assignments`,
`/student/quizzes`, `/student/quiz/:id`, `/student/certificates`, `/student/wishlist`, `/student/ai-assistant`,
`/student/recommendations`, `/student/profile`, `/student/settings`, `/student/notifications`

Instructor: `/instructor/dashboard`, `/instructor/courses`, `/instructor/create-course`,
`/instructor/students`, `/instructor/analytics`

Admin: `/admin/dashboard`, `/admin/students`, `/admin/instructors`, `/admin/courses`,
`/admin/categories`, `/admin/reports`

## Connecting to a Spring Boot backend

All data currently lives in `src/data/mockData.js`. To wire up a real API:

1. Add a `src/api/client.js` with a small `fetch` wrapper pointing at your Spring Boot base URL.
2. Replace the static imports from `mockData.js` in each page with API calls (e.g. inside a `useEffect` + `useState`, or React Query if you add it).
3. Keep the same shape of objects (see `mockData.js`) so components don't need to change.
4. Add real authentication (JWT) and guard the `/student`, `/instructor`, `/admin` routes accordingly — currently there's no route protection since this is a UI-only build.

## Notes

- All data is mocked; nothing persists between reloads.
- The AI Assistant and Recommendations pages simulate responses client-side — swap in real API calls when ready.
- Responsive down to mobile: sidebars collapse into a slide-in drawer, tables scroll horizontally, and the navbar collapses into a hamburger menu.
