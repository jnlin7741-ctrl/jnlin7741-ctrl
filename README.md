# Lin Jianhui — Web Development Portfolio

Student ID **202695325** · Web Service Design (웹서비스설계), Section 01 · Fall 2026

I build web applications end to end: Vue 3 front ends, Spring Boot APIs, PostgreSQL persistence,
JWT-based access control, and container/deployment workflows. Every project below is my own work;
the repository links point to the exact code and commit history.

---

## Projects at a glance

| Project | What it is | Stack | My role | Code |
|---|---|---|---|---|
| Campus Board | Full-stack classroom board with real authentication and author-only editing | Vue 3, Spring Boot, PostgreSQL, JWT, Docker, Render | Sole developer (lab repo) | https://github.com/jnlin7741-ctrl/week7 |
| Campus Bites | Campus lunch ordering page plus a separate waste-sorting tool page | HTML, CSS, vanilla JS | Sole developer | https://github.com/jnlin7741-ctrl/campus-lunch |
| Movie Lab | Movie browser that calls the live TMDB API with a visitor-supplied key | Vue 3, Vite, TMDB REST API | Sole developer | https://github.com/jnlin7741-ctrl/movie-lab-neon |
| Login Motion Lab | Sign-up / sign-in UI with motion checkpoints and localStorage session state | Vue 3, CSS animation, localStorage | Sole developer | https://github.com/jnlin7741-ctrl/login-motion-lab |
| 108 Heroes | Scroll-driven illustrated gallery of the 108 Water Margin characters | HTML, CSS, vanilla JS, image assets | Sole developer | https://github.com/jnlin7741-ctrl/108hero |

---

## 1. Campus Board — Vue 3 + Spring Boot + PostgreSQL

**Overview.** A classroom bulletin board where students sign up, sign in, and write posts. Reads are
public; writes require a JWT; only the author may edit or delete a post. The application is deployed
with a managed PostgreSQL instance and environment-based secrets.

**Key features**
- Password sign-up and sign-in with BCrypt hashing; duplicate e-mail rejected with `409 EMAIL_EXISTS`.
- JWT-protected write endpoints; missing or invalid token returns `401 UNAUTHENTICATED`.
- Server-side ownership checks: a valid token from another user still returns `403 FORBIDDEN`.
- Field validation (blank title → `400 INVALID_INPUT`) and `404 NOT_FOUND` for removed posts.
- OpenAPI/Swagger UI published with the API for manual verification.

**Technologies.** Vue 3, Vite, Spring Boot 3 (Java 21), Spring Security, JWT, Spring Data JPA,
PostgreSQL, Maven Wrapper, Docker, Render, Neon.

**My role and contribution.** Sole developer of this lab repository: backend security configuration,
the post CRUD API, the Vue client, the deployment configuration, and the Swagger test run. Commit
history: https://github.com/jnlin7741-ctrl/week7/commits/main

**Screenshots.** Swagger UI run against the live deployment (login, 409, 401, 400, 403, 404 cases):

![Swagger UI login returns 200 with a JWT](assets/campus-board-swagger.png)

**Run locally**
```sh
cd backend && ./mvnw spring-boot:run      # Windows: .\mvnw.cmd spring-boot:run
cd frontend && npm ci && npm run dev
```
Set `SPRING_PROFILES_ACTIVE`, `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, `JWT_SECRET` before starting the API.

---

## 2. Campus Bites — campus lunch ordering page

**Overview.** A responsive single-page site for a campus lunch service: category tabs, menu cards with
prices, a cart that keeps state while browsing, and a separate waste-sorting reference page used in the
same course module.

**Technologies.** Semantic HTML, modern CSS (gradients, grid/flex layout), vanilla JavaScript.

**My role.** Sole developer — layout, styling, cart interaction, and the sorting-tool page.

**Run.** Open `index.html` in a browser, or serve the folder with `npx serve .`.

**Code.** https://github.com/jnlin7741-ctrl/campus-lunch

---

## 3. Movie Lab — Vue 3 and the TMDB API

**Overview.** A movie page that loads real data from The Movie Database. Each visitor supplies their own
v3 API key, which is kept only in tab memory, so no credential is stored in the source or the build.

**Key features.** Search and listing views, loading and error states, API-key entry/clear flow,
production build published as a static bundle.

**Technologies.** Vue 3, Vite, TMDB REST API, GitHub Pages-style static hosting.

**My role.** Sole developer — data fetching layer, UI components, styling, and the production build.

**Run**
```sh
npm ci
npm run dev      # open the printed local URL, then paste a TMDB v3 key
npm run build    # static output in dist/
```

**Code.** https://github.com/jnlin7741-ctrl/movie-lab-neon

---

## 4. Login Motion Lab — authentication UI with motion checkpoints

**Overview.** A sign-up / sign-in interface built as a sequence of motion checkpoints. Accounts are a UI
simulation stored in `localStorage`: a demo account keeps name and e-mail, the session keeps only the
e-mail, and signing out removes the session without touching the account.

**Technologies.** Vue 3, CSS transitions/keyframes, localStorage, Vite.

**My role.** Sole developer — checkpoint styling in `src/motion.css`, storage/session logic in
`src/storage.js`, validation behaviour for the forms.

**Run**
```sh
npm ci
npm run dev
```

**Code.** https://github.com/jnlin7741-ctrl/login-motion-lab

---

## 5. 108 Heroes — scroll-driven illustrated gallery

**Overview.** A Chinese-language scroll story/gallery presenting the 108 Water Margin characters, with
timeline navigation, character cards, background music, and a map view.

**Technologies.** HTML, CSS scroll effects, vanilla JavaScript, local image/audio assets.

**My role.** Sole developer — page structure, scroll and reveal effects, data wiring, asset preparation
(30 commits in this repository's history).

**Run.** Open `index.html`, or `npx serve .` from the repository root.

**Code.** https://github.com/jnlin7741-ctrl/108hero

---

## Commit activity

Commits authored by this account across public repositories (GitHub commit history):

| Repository | Commits |
|---|---|
| 27sb | 30 |
| campus-lunch | 16 |
| 108hero | 12 |
| login-motion-lab | 4 |
| movie-lab-neon | 3 |
| week7 | 3 |
| 108 / shabu / 123 | 3 |
| **Total** | **71** |

## Other repositories

- **27sb** — a second illustrated story site (纱布传 · 二十七好汉) in the same scroll-navigation style as 108 Heroes.
- **shabu**, **108**, **123** — small page experiments and the initial repository setup.

## Contact

GitHub: https://github.com/jnlin7741-ctrl
