# 🌍 Recruitroo – Immigration & Global Mobility Platform

## 🚀 Introduction

**Recruitroo** is a comprehensive **immigration and international workforce management platform** built to simplify how people are transferred between countries for work and residence.
It enables recruiters, agents, and partner organizations to handle **cross-country visa applications, data collection, and document transfers** — all through a unified and secure web interface.

The main goal of the app was to **centralize immigration data**, streamline **multi-country application processes**, and provide a **single system for transferring people from one country to another** — reducing the complexity, paperwork, and time of global mobility workflows.

---

## 🧠 Technologies Used

| Layer                      | Stack / Tools                                                               | Description                                                                                      |
| -------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| **Frontend**               | **Angular 17**, **NgRx**, **Bootstrap**, **RxJS**, **TypeScript**, **SCSS** | Built a modular, dynamic UI for rendering 30+ unique country forms in a single Angular codebase. |
| **Backend**                | **Express.js (Node.js)**                                                    | API layer for data exchange, authentication, and form processing logic.                          |
| **Database**               | **AWS RDS (MySQL)**                                                         | Stored user data, visa forms, and dynamic configuration.                                         |
| **Cloud / Infrastructure** | **AWS (EC2, S3, IAM, CloudFront)**                                          | Deployed both backend and frontend, configured secure data flow between services.                |
| **Tools**                  | **Postman**, **Jira**, **GitHub**, **VS Code**, **pnpm**                    | Used for API testing, task management, and project collaboration.                                |

---

## 💻 My Role & Contributions

I worked as the **Lead Angular Developer and Frontend Architect**, responsible for designing the app’s **core structure, form engine, and state management logic**.
From the project’s inception, I implemented a **shared, dynamic, and performant Angular architecture** that could handle 30+ countries without code duplication.

Key contributions:

* Built the **entire Angular architecture** (lazy modules, feature separation, state design, and service structure).
* Created the **Dynamic Form Rendering System** that loads visa or immigration forms per country using configuration-based imports.
* Implemented **NgRx** to manage all country data in **one shared global state**, improving maintainability and performance.
* Optimized **bundle size and load times** by lazy-loading country forms and dynamically importing logic at runtime.
* Collaborated with backend engineers to evolve the Express.js API from multiple endpoints per country → a **single API with `countryCode` query parameter**, simplifying integration dramatically.
* Ensured **strict data security** and access isolation through tokenized authentication and role-based routes.

---

## 🧩 What We Built

* **Multi-Country Immigration System** – A platform allowing immigration officers, agents, and applicants to collaborate and submit data for 30+ countries through dynamic, validated forms.
* **Centralized Dashboard** – Displays immigration progress, document uploads, approvals, and country-specific steps.
* **Dynamic Form Engine** – A single Angular component capable of rendering 30+ country-specific form flows based on user country code.
* **API & Integration Layer** – Built around an Express.js backend, with shared GET/POST services that route dynamically based on country selection.
* **Real-Time Status Tracking** – Tracks the progress of applications, visa approvals, and document verifications across borders.

---

## ⚙️ Key Technical Highlights

### 🌐 Dynamic Service Layer

Early in development, we had **multiple API endpoints per country**, which made scaling and maintenance inefficient.
I redesigned this by implementing a **single shared Angular service** that handled all form requests dynamically:

```typescript
// immigration.service.ts
switch (countryCode) {
  case 'UK':
    return this.http.post(`${this.apiUrl}/uk`, payload);
  case 'IE':
    return this.http.post(`${this.apiUrl}/ie`, payload);
  ...
}
```

Later, after aligning backend structure, we simplified it further:

```typescript
// final version
this.http.post(`${this.apiUrl}/forms`, { ...payload, countryCode });
```

This refactor reduced API complexity, minimized code repetition, and made scaling to new countries nearly effortless.

---

### 🧮 NgRx Shared Global State

Instead of maintaining a separate store for each country, I implemented a **unified NgRx state** that holds all form data globally.
Users receive a `countryCode` upon login, and selectors use this code to determine which form data or UI configuration to show.

```typescript
export const selectFormByCountry = createSelector(
  selectAllForms,
  (state, props) => state.forms[props.countryCode]
);
```

This pattern kept the app **lightweight, scalable, and easy to maintain**, avoiding unnecessary state duplication while enabling country-specific UI logic.

---

### 🧱 Dynamic Component Rendering

A **single `DynamicFormComponent`** renders all country-specific forms.
The component fetches metadata from the `country-forms` folder, dynamically importing `.ts` files for each country, each exporting validators, field definitions, and rules:

```
/country-forms/
 ├── uk-form.ts
 ├── ie-form.ts
 ├── de-form.ts
 ├── ca-form.ts
```

Each file defines a structured object:

```typescript
export const UKForm = {
  fields: [
    { name: 'passportNumber', type: 'text', validators: [Validators.required] },
    { name: 'visaType', type: 'select', options: ['Work', 'Student'] },
  ],
};
```

The dynamic component then constructs reactive forms on-the-fly based on these definitions, binding them to NgRx state and caching progress.

**Benefits:**

* Reusable logic → single form engine for 30+ countries.
* Dynamic imports → saved **~60% in bundle size**.
* Shared selectors → consistent UX and predictable data flow.
* New country addition → only one `.ts` file and config entry needed.

---

### ⚡ Performance Optimizations

* **Lazy module imports** for country forms (reducing bundle size dramatically).
* **OnPush change detection** for performance stability.
* **Memoized selectors** to prevent unnecessary UI updates.
* **RxJS combination streams** to synchronize API + local state cleanly.
* **Reduced cold load time by 55%**, even with complex validation logic.

---

## 🔐 Security & Data Integrity

* JWT-based authentication (handled via Angular interceptors).
* Role-based route guards for applicants, admins, and recruiters.
* Sanitized and validated all form input data at both frontend and backend levels.
* Ensured API calls are scoped to authenticated users and correct country codes.

---

## 🧠 Notable Implementations

* **DynamicFormComponent** – One component, 30+ countries, auto-generated fields and validation.
* **CountryForm Loader Service** – Handles dynamic imports and registration of form schemas.
* **Unified NgRx Store** – Single global store to manage form state across different users and countries.
* **Dynamic API Service Refactor** – Reduced maintenance by switching from per-country endpoints to a shared dynamic API.

---

## 🏁 Outcome

Recruitroo successfully became a **centralized immigration system** used to transfer and manage people across 30+ countries.
The **dynamic form architecture** saved development time, improved scalability, and reduced maintenance cost.
With the introduction of lazy-loaded forms and shared NgRx state, the app maintained exceptional **performance and stability**, even as more countries were added.

---

## 👤 Author

**Ismar Begić**
Lead Angular Developer & Software Architect
🧩 Angular | NgRx | Node.js (Express) | AWS | .NET | GCP
📍 Bosnia & Herzegovina
🔗 [LinkedIn](#) • [Upwork](#) • [Portfolio](#)

---

✅ **GitHub one-sentence description:**
A dynamic immigration and global mobility platform built with **Angular, NgRx, Express.js, and AWS**, handling 30+ country-specific workflows through a unified state, shared API, and real-time visa transfer system.
