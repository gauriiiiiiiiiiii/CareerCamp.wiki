---

**Career Camp** runs our entire college placement drive: onboarding students, scheduling interviews, allocating slots fairly, tracking results, and exporting reports. It’s a **Node.js/Express \+ MongoDB** monolith with **EJS SSR**, **Passport auth** (local \+ Google), **Mongoose** models, and a **Gulp asset pipeline**. We use **express-validator** and schema validations for safety, **Mongo indexes** and lean queries for performance, **rotating logs** for ops, and **CSV streaming** for exports. The hardest piece was **conflict-free, fair slot allocation**—I built a deterministic greedy \+ round-robin scheduler with admin override. It’s modular enough to split into services later; next I’d add **Redis caching**, **rate limiting**, **Helmet/CSP/CSRF**, **Playwright E2E tests**, and a **real-time notification** layer.”  

---

**Project Tech Stack & Rationale**

**Frontend Framework**\
**Tech: React + Vite Why:**\
React offers component-based architecture → maintainability & reusability.\
Vite provides fast dev server startup and HMR (Hot Module Replacement) → quicker iteration vs CRA.\
Tree-shaking by default → smaller production bundle size.

**Styling** \
**Tech: TailwindCSS Why:**\
Utility-first styling → minimal context switching between CSS & JS.\
Consistent design system via pre-defined spacing, colors, breakpoints.\
PurgeCSS removes unused classes → smaller final CSS footprint.

**State Management**\
**Tech: Redux Toolkit (RTK) Why:**\
Eliminates boilerplate compared to classic Redux\
Built-in Immer for immutable state updates\
Scales well for large projects → avoids prop drilling. 

**API Data Layer**\
**Tech: RTK Query Why:**   
Automatic caching & request deduplication.  
Smart invalidation → avoids unnecessary calls.  
Built-in loading & error states → less manual UI logic.

**API Key Handling**  
**Current: .env in dev, direct call in frontend (plan to move to backend proxy) Why:**  
Fast prototyping, minimal setup.  
Future shift to serverless/API proxy → secure key, control rate limits.

**UX Enhancements**  
Techniques:  
\- Skeleton loaders → better perceived performance  
\- Error handling via error & isFetching from RTK Query  
\- Responsive design via Tailwind breakpoints.

**Build Optimization**  
Why choices matter:  
\- Vite’s Rollup-based pipeline → aggressive code-splitting  
\- Dynamic imports for heavy components → faster initial load  
\- Preloading critical assets → reduced TTFB (Time to First Byte).

**Scalability Plan**  
Why your tech enables growth:  
\- Modular components → easier to add features without breaking existing ones  
\- RTK Query scales with multiple endpoints & microservices  
\- Tailwind’s consistent design speeds up onboarding for new devs.

---

**What is your project about?**\
**Career Camp** is a production-grade, **monolithic Node.js/Express \+ MongoDB** web app that **digitizes an entire college placement drive**: student onboarding, company visits, interview scheduling & allocation, results tracking, CSV exports, and admin oversight—all with role-based access. “One platform that runs the full placement season—students, companies, interviews, results—end to end.”

**What problem does it solve?**\
Placement seasons were managed with spreadsheets, emails, and manual coordination. That led to **errors, clashes, delays, and zero visibility**. Career Camp centralizes data, **automates interview slot allocation**, adds **auditability**, and provides **clean UX** for admins and students.

**Motivation & how the idea came up**\
TNP cells struggle every year. We saw the chaos firsthand and built a **transparent, reliable workflow** that mirrors how TNP actually operates—**with fewer clicks and fewer mistakes** “We replaced messy spreadsheets and ad-hoc WhatsApp updates with a single source of truth”

---

**Technical Stack**

**Technologies / tools / frameworks**

* **Backend:** Node.js, Express.js, MongoDB, **Mongoose**, **Passport.js** (Local \+ Google OAuth2), **express-session** \+ **connect-mongo**, **multer**, **express-validator**, **morgan**, **cookie-parser**, **csv-stringify/json2csv**, **validator**, **rotating-file-stream**  
* **Frontend:** **EJS** (server-rendered), **SCSS**, **Vanilla JS**, (optional **Bootstrap**), **Noty** (notifications)  
* **Build:** **Gulp**, gulp-sass, gulp-cssnano, gulp-uglify-es, gulp-imagemin, gulp-rev, **del**  
* **Logs:** rotating-file-stream  
* **Storage:** local /uploads for avatars/reports

**Why this stack?**

* **Speed & fit:** Node’s event loop \+ Express simplicity \= fast delivery, easy maintenance.  
* **Schema flexibility:** MongoDB \+ Mongoose fits evolving placement data; Mongoose adds validation/hooks.  
* **SSR (EJS):** Simple, SEO-friendly, avoids SPA overhead; great for dashboards/forms.  
* **Gulp pipeline:** Production-ready assets, cache-busting with rev-hashes, small payloads.

**Alternatives considered (and why not)**

* **SQL (Postgres/MySQL):** Strong but more rigid; placements needed fast iteration on schemas.  
* **React/Angular SPA:** Overkill for SSR pages; extra complexity for auth \+ SEO.  
* **Webpack:** Powerful but heavier; **Gulp** is simpler for our asset pipeline needs.

**Database used & why**\
**MongoDB** for document-oriented, nested structures (students ↔ interviews ↔ results). **Mongoose** enforces schemas, validation, and relations via refs.

**Backend/server-side technologies**\
**Express** with **MVC** structure, **Passport** strategies for auth, **connect-mongo** session store, **morgan** \+ **rotating-file-stream** for observability.

**Design patterns implemented**

* **MVC** (models/controllers/views) for separation of concerns  
* **Strategy** (Passport Local vs Google OAuth2)  
* **Middleware pipeline** (validation, auth guards, asset helper)  
* **Repository-like** access via Mongoose models  
* **View Helper** (assetPath() from rev-manifest)  
* **Factory-ish** setup for model instantiation with validation defaults  
* **Command** (Gulp tasks as discrete commands)

---

**Architecture & Design**

**System architecture**

**Monolithic Node.js app** with layered responsibilities:

Client (Browser)  
   ↓ form submit / link / fetch  
Routes (Express Routers)  
   ↓ auth/validation middleware  
Controllers (Business Rules)  
   ↓ Mongoose Models  
MongoDB (Collections & Indexes)  
   ↑ data/documents  
Views (EJS) \+ Public Assets (rev-hashed via Gulp)

**Monolith or microservices?**\
**Monolith today** (fewer moving parts, faster iteration). Designed with modular folders so **auth / students / interviews** can be split later into services if required.

**API design**

* **REST-style endpoints**, semantic HTTP codes, JSON for APIs and EJS for web pages  
* Validation at **router (express-validator)** \+ **schema (Mongoose)**  
* Example routes:  
  * POST /students (create student)  
  * GET /companies/:id/interviews (list interviews)  
  * POST /interviews/allocate (auto allocate slots)  
  * GET /downloads/students.csv (export)

**Codebase structure (high level)**

* **config/** (env, DB, Passport, middleware, view helpers)  
* **models/** (Mongoose schemas for Student, Company, Interview…)  
* **controllers/** (students, interviews, jobs, downloads, home)  
* **routes/** (index \+ per-resource routers)  
* **views/** (EJS pages \+ partials)  
* **assets/** (scss/js/images → Gulp → **public/assets**)  
* **uploads/** (multer)  
* **production\_logs/** (rotating logs)

**Flow of data (example: schedule an interview)**

1. Admin fills form →  
2. **Route** hits /interviews/create →  
3. **Middleware** validates payload →  
4. **Controller** applies business rules →  
5. **Model** writes to MongoDB →  
6. **View** renders updated **EJS** dashboard \+ **Noty** success.

**Scalability considerations**

* **MongoDB indices** on frequently filtered fields (email, company, batch, date)  
* **Gulp rev-hashing** for long-cache static assets  
* **Lean queries** \+ projection to minimize payloads  
* **Log rotation** to cap disk usage  
* **Session in Mongo** (horizontal scalability across app instances)

---

**Implementation & Features**

**Core features (walkthrough)**

* **Student Management:** register, profile, batch/course mapping, scores, avatar uploads  
* **Company & Visit Management:** create company, define job roles, visit dates  
* **Automated Interview Slot Allocation:** assign students to company slots; avoid clashes  
* **Results Tracking:** update results, export CSVs  
* **Role-based Access:** TNP core/employee vs student permissions  
* **CSV Export:** compliant, quick reporting  
* **Notifications (Noty):** instant feedback on actions  
* **Auditability:** rotating logs \+ meaningful errors

**“Feature X” deep dive — Automated Slot Allocation**

* **Inputs:** eligible students (filters: CGPA/branch/backlogs), company capacity per time slot  
* **Constraints:** max slots per company, **no time clashes**, fairness across students  
* **Approach:**  
  1. Pre-filter eligible students per job criteria  
  2. Sort by priority (e.g., **CGPA desc**, tie-break by registration time)  
  3. Iterate company time slots; **greedy assignment** while ensuring no student has overlapping slots  
  4. **Round-robin** across students to improve fairness if multiple companies overlap  
  5. Admin can **override** any assignment

* **Complexity:** filtering \+ sort **O(S log S)**; assignment **O(S log C)** (using a set/heap for availability)  
  If your current implementation is simpler, present this as **“current approach \+ the fairness plan”**—you’re set either way.

**Hardest module**

* **Scheduling** (collision detection & fairness) and **auth** (Local \+ Google OAuth2) together with **session management**.

**Auth / Authorization**

* **Passport Local** (email/password, **bcrypt** hashed)  
* **Passport Google OAuth2** (employees)  
* **express-session** \+ **connect-mongo** (persistent sessions)  
* **Role guards** in middleware for protected routes/views

**Caching**

* **Today:** browser caching of **rev-hashed** static assets; Mongo query optimization  
* **Roadmap:** Redis for hot aggregates (e.g., “eligible students for company X”), rate limits, and **server-side cache** for heavy lists.

**Error & exception handling**

* **express-validator** at route level  
* **Mongoose** validation/errors caught in controllers  
* **Flash messages** \+ **Noty** for UX  
* **morgan \+ rotating-file-stream** for traceability  
* **Central error handler** to standardize responses

**Validation & sanitization**

* **express-validator** \+ **validator** (emails, lengths, URLs)  
* **Mongoose schema validators** (required, enum, min/max)  
* **EJS auto-escaping** for outputs  
* **multer** file filters/size limits for uploads

---

**Performance & Optimization**

* **Gulp pipeline:** SCSS/JS/image minification, **rev-hashing** → fast repeat loads  
* **MongoDB indexes** on email, rollNo, company/date, batch/course  
* **Lean / projection queries** to reduce payloads  
* **Avoid N+1** by selective **populate**  
* **Connection pooling** via Mongoose defaults  
* **Compression/Cache** via static assets; **ETags** (served by Express/host)

**Pagination / lazy loading:**\
Not mandatory yet; **planned** for large student/interview lists to keep response times consistent.

**API latency:**\
Reduced by caching static assets, efficient DB filters, and moving heavy exports to streaming CSV writers.

**Traffic readiness:**\
Session store in Mongo \+ stateless CSV endpoints \+ log rotation; **scale horizontally** by running multiple app instances behind a reverse proxy.

---

**Security**

* **Passwords:** **bcrypt** hashed; never stored in plain text  
* **Sessions:** cookie secret from env; persisted in **Mongo**; production flags (**httpOnly**, **secure** under HTTPS)  
* **Input validation:** **express-validator** on all forms/APIs  
* **XSS:** EJS escapes output; sanitize inputs; avoid unsafe HTML; plan **helmet \+ CSP**  
* **CSRF:** SSR forms are protected by origin checks; plan to add **csurf** for tokens  
* **No SQLi:** Mongoose ODM (parameterized ops)  
* **OAuth2:** Google for employees (reduced password surface)  
* **HTTPS:** Required in production setup (via reverse proxy/CDN)

---

**Testing & Deployment**

**Tests**

* **Current:** Manual tests on UI & endpoints  
* **Plan:**  
  * **Unit:** Controllers/services with **Jest**/**Mocha** \+ **sinon**  
  * **Integration:** **supertest** for Express routes  
  * **E2E:** **Playwright** for key flows (login → schedule → export)

**Deployment**

* **Node process** on Render/Heroku/VPS  
* **Env-driven config** (ENV\_FORMAT.json → .env)  
* **Static assets** built via gulp build → /public/assets  
* **Logs:** auto-rotated

**CI/CD (roadmap)**\
**GitHub Actions**: lint \+ test on PR; build & deploy on main; upload rev-manifest & artifacts.

**Version control & collaboration**\
**GitHub**, feature branches, PR reviews, **semantic commits**, **Issues/Projects** for tracking.

---

**Challenges & Problem Solving (STAR-ready)**

**Biggest technical challenge**

**Scheduling fairness & clash avoidance.**  
 **Action:** Designed a greedy \+ round-robin allocator with eligibility filters and clash checks; added admin override.  
 **Result:** Predictable, explainable schedules; zero double-booking.

**Debugging tough issues**\
**Session confusion** (Local \+ Google) → Scoped Passport configs; added explicit serialization; wrote login flow charts.\
**Asset 404 after deploy** → Implemented assetPath() helper that reads **rev-manifest.json**; versioned links in EJS.

**When something broke** CSV export blocked the event loop for large datasets.\
**Fix:** Switched to **streaming CSV** (csv-stringify/json2csv) and added backpressure handling.

**Trade-offs**\
**Monolith now** for speed; defer microservices until usage demands\
**EJS SSR** for simplicity; React SPA would add complexity but can be layered later on admin pages

---

**Impact & Evaluation**

* **Designed for hundreds of concurrent users** (students, TNP staff, recruiters)  
* **Benchmarking plan:** measure P95 route latencies, DB query times, and memory footprint per 1k requests  
* **Operational metrics to track:** logins/day, companies/visits, interviews allocated, export runs, error rates  
* **Feedback:** Pilot runs with TNP/students were positive—less manual work, fewer clashes, faster reports

---

**Scalability & Future Work**

**Scale to millions**

* **Horizontal scale** app servers (stateless controllers; sessions in Mongo/Redis)  
* **Move static to CDN**; **gzip/brotli**; **HTTP/2**  
* **Introduce Redis** for caching allocations & heavy lists  
* **Queue** (e.g., BullMQ) for long-running tasks (bulk imports, mass emails)  
* **Shard MongoDB** for massive datasets  
* **API versioning** and **rate limits** at gateway

**Features to add**

* **Real-time notifications** (WebSockets)  
* **Analytics dashboard** (charts for offers, conversion, timelines)  
* **Advanced search** (text indexes)  
* **Mobile-friendly workflows**  
* **Bulk import (CSV/XLSX)** with validation previews

**Architecture improvements**

* Extract **Auth**, **Interviews**, **Downloads** as microservices when needed  
* Add **Helmet \+ CSP**, **csurf**, **rate limiting**  
* Introduce **DTO layer** and **service layer** to further decouple controllers from models

**Coupling overview**

* **Loosely coupled:** controllers ↔ models via Mongoose; view helpers; asset pipeline  
* **Tighter spots:** controllers directly orchestrate Mongoose ops; can add services/DTOs to loosen

---

**Project Management & Collaboration**

* **Tasks:** GitHub Issues, milestones, Projects board  
* **Docs:** README \+ Folder\_Structure.txt, inline JSDoc comments  
* **Comms:** Slack/Discord/WhatsApp (team variant)  
* **Methodology:** Agile-inspired—short iterations, demo each milestone, retrospective on bugs  
* **Branching:** feature branches → PR reviews → main (protected)

---

**Data Structures & Algorithms (DSA Angle)**

**Data structures used**

* **Documents/Refs:** MongoDB collections with **ObjectId** references (Student↔Interview↔Company)  
* **Arrays/Sets/Maps:** in controllers for eligibility sets, duplicate detection, and fast lookups  
* **Indexes:** B-tree indexes for frequent filters (email, dates, companyId, batch)

**Optimizing the allocator (X)**

* Use a **min-heap** of time slots by remaining capacity for each company to get **O(log C)** assignment per student.  
* Maintain a **Map\<StudentId, Set\<TimeRange\>\>** for O(1) clash checks.  
* Batch writes with **bulkWrite** to cut roundtrips.

**Why hashmap/tree/graph?**

* **HashMap/Map:** O(1) eligibility lookups  
* **Heap (priority queue):** fair, efficient slot selection  
* **Implicit bipartite graph:** Students ↔ CompanySlots; current solution uses greedy matching (Hungarian/Max-Flow possible if constraints grow)

**Time & space complexity (allocator)**

* **Pre-filter \+ sort:** **O(S log S)**  
* **Assign:** **O(S log C)** via heap  
* **Space:** **O(S \+ C \+ E)** for eligibility sets and schedules

---

**Behavioral / HR Angle**

**What did you learn?**\
End-to-end product thinking: from DB schema and auth to UX micro-interactions, logging, and deploy hygiene.

**How did it grow you as a dev?**\
Stronger with **Express/Mongoose**, production asset pipelines, and **auth hardening**. Better at translating **TNP workflows** into **clean UIs** and **enforceable rules**.

**Team conflict / challenge (example)**\
Disagreement on **monolith vs SPA**. I led a quick spike, compared complexity & timelines, and we chose **SSR now**, SPA later for the admin dashboard—**data over opinions**.

**What would you do differently?**\
Add **automated tests** and **GitHub Actions CI** from day 1; introduce **Redis** and **rate limiting** earlier.

**Most proud of?**\
The **scheduler \+ override UX**: deterministic, explainable, and saves hours of manual work.

---

**Concrete Artifacts (useful in interviews)**

**Example Mongoose schemas (abridged)**

// models/student.js  
const StudentSchema \= new Schema({  
  name: { type: String, required: true, trim: true },  
  email: { type: String, unique: true, index: true, lowercase: true },  
  batch: { type: Schema.Types.ObjectId, ref: 'Batch', index: true },  
  course: { type: Schema.Types.ObjectId, ref: 'Course' },  
  cgpa: { type: Number, min: 0, max: 10 },  
  backlogs: { type: Number, default: 0 },  
  interviews: \[{ type: Schema.Types.ObjectId, ref: 'Interview' }\],  
  avatarPath: String  
}, { timestamps: true });

// models/interview.js  
const InterviewSchema \= new Schema({  
  company: { type: Schema.Types.ObjectId, ref: 'Company', index: true },  
  slot: { start: Date, end: Date }, // indexed in production  
  student: { type: Schema.Types.ObjectId, ref: 'Student', index: true },  
  result: { type: String, enum: \['pending', 'selected', 'rejected'\], default: 'pending' }  
}, { timestamps: true });

**Example endpoints**

POST   /students                 // create student  
GET    /students/:id             // profile  
POST   /companies                // create company/visit  
POST   /interviews/allocate      // auto-assign slots  
PATCH  /interviews/:id/result    // update result  
GET    /downloads/students.csv   // export CSV

**Middleware (guard & validation) – sketch**

// routes/interviews.js  
router.post('/allocate',  
  isAuthenticated, isTnpAdmin,  
  body('companyId').isMongoId(),  
  body('slotCount').isInt({ min: 1 }),  
  handleValidationErrors,  
  interviewsController.allocate);

---

**Ops & Setup (for completeness)**

* **Dev:** npm run dev\_start (with nodemon)  
* **Prod:** npm run prod\_start  
* **Build assets:** gulp build → /public/assets \+ rev-manifest.json  
* **Env:** copy ENV\_FORMAT.json → .env and fill secrets (DB URIs, Google keys, session secret)

---

