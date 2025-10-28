# 🌍 Recruitroo – Immigration & Global Mobility Platform

## 🚀 Introduction

**Recruitroo** is a modern **immigration and global mobility management platform** designed to simplify how organizations transfer people across countries for work and residence.
It enables recruiters, visa agencies, and candidates to handle **multi-country immigration data**, **visa applications**, and **cross-border workflows** — all from one unified, secure, and intelligent web platform.

The platform’s main goal was to **centralize immigration processes** — from collecting country-specific visa data to transferring candidates seamlessly from one country to another — eliminating paperwork, fragmentation, and manual coordination.

---

## 🧠 Technologies Used

| Layer                      | Stack / Tools                                                               | Description                                                                    |
| -------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **Frontend**               | **Angular 17**, **NgRx**, **Bootstrap**, **RxJS**, **TypeScript**, **SCSS** | Built a reactive, scalable UI with modular form rendering for 30+ countries.   |
| **Backend**                | **Express.js (Node.js)**                                                    | Handled APIs, authentication, and dynamic form submission logic.               |
| **Database**               | **AWS RDS (MySQL)**                                                         | Stored visa data, user accounts, and country-based configurations.             |
| **Cloud / Infrastructure** | **AWS (EC2, S3, IAM, CloudFront)**                                          | Deployed the app with secure storage and role-based access.                    |
| **Dev Tools**              | **pnpm**, **Postman**, **GitHub Actions**, **Jira**, **VS Code**            | Used for dependency management, API testing, CI/CD, and project collaboration. |

---

## 💻 My Role & Contributions

I joined the project as the **Senior Angular Developer and Frontend Architect**, responsible for helping design and implement the entire **frontend architecture**, **state management**, and **dynamic form engine**.

From day one, my focus was on **scalability, reusability, and performance** — ensuring that new countries could be added without duplicating logic or inflating the bundle size.
I also collaborated with backend developers to **migrate from a multi-endpoint API** to a unified service that uses country codes to handle form data dynamically.

Key contributions:

* Architected the **Angular application structure** using clean modular design and lazy-loaded modules.
* Implemented **NgRx global state management** to keep form data consistent and predictable across all countries.
* Designed and implemented the **Dynamic Form System** capable of handling 30+ unique visa forms from a single component.
* Developed a **Dynamic API Service** that handles GET/POST requests for all countries based on a simple `countryCode` parameter.
* Optimized app performance with lazy imports, OnPush change detection, and memoized NgRx selectors.
* Established **coding standards and architecture patterns** adopted later by new developers joining the project.

---

## 🧩 What We Built

* **Immigration Workflow System** – Centralized platform to manage visa applications, document uploads, and transfers for 30+ countries.
* **Dynamic Form Engine** – A single, intelligent Angular component that dynamically renders forms based on country configuration.
* **Express.js API Layer** – Unified backend logic to handle all form operations via dynamic country-based routes.
* **Candidate & Recruiter Dashboards** – Real-time dashboards showing form progress, schedules, and approvals.
* **Performance-Optimized UI** – Lazy-loaded routes, modular structure, and shared NgRx state for stable and fast user experience.

---

## ⚙️ Key Technical Highlights I Implemented

### 🧩 1. Dynamic Form Implementation

The **core challenge** of the project was to support over **30 different country-specific immigration forms**, each with unique validation rules, fields, and workflows — while keeping the codebase maintainable and the bundle size small.

I solved this by creating a **dynamic form architecture** using **Angular, NgRx, and lazy imports**, composed of four main parts:

#### 🔸 Country Form Configuration

Each country has its own `.ts` file stored inside a dedicated folder:

```
/country-forms/
 ├── uk-form.ts
 ├── ie-form.ts
 ├── de-form.ts
 ├── au-form.ts
 ...
```

Each file exports a configuration object that defines:

* Form fields and input types
* Validators
* Conditional logic
* API endpoint metadata

Example:

```typescript
export const UKForm = {
  fields: [
    { name: 'passportNumber', type: 'text', validators: [Validators.required] },
    { name: 'visaType', type: 'select', options: ['Work', 'Student', 'Permanent'] },
  ],
};
```

#### 🔸 Dynamic Form Loader Service

A custom service dynamically imports the corresponding form config at runtime based on the user’s assigned `countryCode`:

```typescript
async loadFormByCountry(countryCode: string) {
  const formModule = await import(`../country-forms/${countryCode}-form`);
  return formModule[`${countryCode.toUpperCase()}Form`];
}
```

This approach **kept the main bundle extremely light**, since only the required form module is loaded when needed.

#### 🔸 DynamicFormComponent

A single `DynamicFormComponent` builds the UI based on the configuration it receives:

```typescript
const controls = formConfig.fields.reduce((acc, field) => {
  acc[field.name] = new FormControl('', field.validators);
  return acc;
}, {});
this.form = new FormGroup(controls);
```

It automatically maps validators, input types, and selects — all reactive, all driven by config.

#### 🔸 Shared NgRx State

I used **one unified NgRx store** instead of creating separate stores per country.
Each user receives their `countryCode` on login, and selectors filter data accordingly:

```typescript
export const selectFormByCountry = createSelector(
  selectAllForms,
  (state, props) => state.forms[props.countryCode]
);
```

This architecture:

* Reduced boilerplate by over **70%**
* Prevented state duplication
* Allowed hot-swapping forms without reloads
* Enabled consistent autosave, rollback, and validation tracking

The **dynamic form system** became the backbone of Recruitroo — enabling the team to add a new country in under **30 minutes**, just by adding a new `.ts` config file.

---

### ⚙️ 2. Dynamic API Service Refactor

Initially, each country had its own POST and GET endpoints:

```typescript
/uk/form
/ie/form
/de/form
```

I refactored the service layer to handle all requests dynamically:

```typescript
getForm(countryCode: string) {
  return this.http.get(`${this.apiUrl}/forms?country=${countryCode}`);
}
submitForm(payload, countryCode) {
  return this.http.post(`${this.apiUrl}/forms`, { ...payload, countryCode });
}
```

This simplified API integration, reduced code duplication, and made backend scaling much easier.

---

### ⚙️ 3. Performance & Scalability Wins

* Lazy-loaded country form imports → **~60% smaller main bundle**.
* OnPush change detection → **~40% fewer re-renders**.
* Memoized NgRx selectors → optimized reactive updates.
* Reusable form logic → one codebase, infinite scalability.

---

## 🔐 Security & Data Integrity

* Implemented **JWT-based authentication** with token interceptors.
* Added **route guards** and **state-based access control**.
* Sanitized and validated all form inputs (both frontend & backend).
* Scoped API requests by authenticated user and `countryCode`.

---

## 🧠 Notable Implementations

* **DynamicFormComponent** – One component rendering 30+ unique country forms.
* **NgRx Shared Store** – Unified global form state across multiple countries.
* **Dynamic Form Loader Service** – Lazy-loads country form configs at runtime.
* **Dynamic API Service** – Single GET/POST layer handling all countries via query parameter.
* **Modular Folder Architecture** – Each country isolated but shareable via one structure.

---

## 🏁 Outcome

Recruitroo evolved into a **centralized immigration system** that connects candidates, recruiters, and agencies across 30+ countries.
The **dynamic form engine** drastically improved performance, scalability, and maintainability, while the unified state system ensured consistent UX and predictable behavior across all users.

The project became a **blueprint for scalable multi-country apps** — capable of handling complex workflows while staying clean, modular, and fast.
