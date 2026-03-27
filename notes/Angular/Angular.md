
Building blocks of angular
1. Components
	1. each component controls a specific part of the screen
	2. components of view
		1. `Template` - html structure
		2. `class` - logic
		3. `styles` - appearence
2. Services
	1. business logic and data operations
		1. fetch data
		2. perform calculations
		3. Manage application state
3. Directives
	1. Instructions to how to update `dom`
		1. Component directive
		2. Structural Directives
		3. attribute directives
4. Pipes
	1. Pipes `transform` data for display
		- Formatting date, time, Uppercase, percentage
5. Guards
	1. Gaurds control access to different parts of application
6. Interceptors
	1. Interceptors allow you to intercept HTTP requests and responses
		- to `add` auth tokens.
		- to handle errors globally.
		- to log HTTP activity.


# Angular Overview

## What is Angular?
- Most popular frontend framework to create maintainable web applications
- Complete rewrite of AngularJS
- Developed by Google
- Angular CLI enables faster development

---

## Features of Angular

- **Application State**
  - Stored in the Component

- **Application Logic**
  - Written in the Component

- **Design Logic**
  - Written in Template

- **Business Logic**
  - Written in Service

---

## Goals and Advantages of Angular

- Separation of DOM Manipulation Logic from Application Logic
- Separation of HTML Logic from Application Logic
- Separation of Business Logic from Application Logic
- Makes code unit testable
- Simplifies Single-Page Application (SPA) development
- Improves maintainability

---

## Code Compilation Process

1. Application Source Code (TypeScript)
2. TypeScript Compiler (`tsc`)
3. Templates (HTML)
4. Angular Compiler (`ngc`)
5. JavaScript Code
6. Executed by Browser

---

## Do's and Don'ts of Angular

###  Don'ts
- Do not manipulate DOM directly in components
- Do not write JavaScript in templates
- Do not write business logic in components
- Avoid using jQuery for DOM manipulation

### Do's
- Use Routing and Modules
- Use Routing Guards and JWT for authentication
- Write application logic in components
- Use:
  - Global styles → `styles.css`
  - Component styles → `component.css`
- Write REST API calls & business logic in Services
- Return Observables from Services
- Use Bootstrap (or equivalent)
- Use CSS preprocessors like SCSS

---

## Building Blocks of Angular

- **Modules**
  - Collection of components

- **Components**
  - Contains app data + event handlers

- **Templates**
  - Contains design logic

- **Data Binding**
  - Connects components and templates

- **Services**
  - Business logic + API calls

- **Dependency Injection**
  - Injects services into components

- **Directives**
  - DOM manipulation

---

## Angular Architecture

### Core Packages

1. **@angular/core**
   - Provides decorators and core features
   - Examples:
     - `@Component`, `@NgModule`, `@Injectable`
     - Lifecycle hooks: `OnInit`, `OnChanges`

2. **@angular/common**
   - Built-in directives:
     - `ngIf`, `ngFor`, `ngSwitch`, `ngClass`

3. **@angular/compiler**
   - Compiles HTML templates into JavaScript

4. **@angular/platform-browser-dynamic**
   - Bootstraps app (JIT compilation)

5. **@angular/platform-browser**
   - Browser-specific utilities (e.g., `BrowserModule`)

6. **@angular/forms**
   - Template-driven & reactive forms
   - Examples:
     - `FormsModule`, `ReactiveFormsModule`, `Validators`

7. **@angular/router**
   - Routing features:
     - `RouterModule`, `Routes`, `ActivatedRoute`, `CanActivate`

8. **@angular/animations**
   - Animation support:
     - `BrowserAnimationsModule`, `animate`, `transition`

---

### Additional Packages

9. **@angular/cli**
   - CLI commands:
     - `ng new`, `ng serve`, `ng build`, `ng test`

10. **rxjs**
   - Observables for async programming
   - Examples:
     - `Observable`, `Subject`

11. **zone.js**
   - Handles change detection

---

## Angular App Folder Structure

```
e2e/                → End-to-end tests

src/
 ├── app/
 │   ├── app.component.ts        → Component logic
 │   ├── app.component.html      → Template
 │   ├── app.component.scss      → Styles
 │   ├── app.component.spec.ts   → Unit tests
 │   ├── app.module.ts           → Root module
 │   └── app-routing.module.ts   → Routing config
 │
 ├── assets/                     → Static files (images, etc.)
 ├── favicon.ico                → Browser icon
 ├── index.html                 → Entry point
 ├── main.ts                    → Bootstrap file
 ├── polyfills.ts               → Browser compatibility scripts
 ├── styles.scss                → Global styles
 │
 ├── angular.json               → CLI configuration
 ├── package.json               → Dependencies
 └── tsconfig.json              → TypeScript config
```

---

## Quick Summary

Angular promotes:
- Clean architecture
- Separation of concerns
- Testability
- Scalability

It is ideal for building large-scale Single Page Applications (SPAs).