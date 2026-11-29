# angular-framework-core

> A comprehensive modern Angular 19 architectural lab and progressive cookbook demonstrating standalone component design, Signal-based reactivity, custom attribute directives, and pure transform pipes.

**Inception (First Commit):** `2025-05-12` • **Batch / Horizon:** `Batch 2024–2025` • **Architecture Domain:** `Frontend Component Framework & TypeScript`

---

## 📌 Architecture & Overview

`angular-framework-core` is an engineering reference repository organized as a multi-module laboratory exploring the paradigms introduced in **Angular 19**, modern **TypeScript 5.7**, and reactive web architecture. Rather than a single monolithic app, the repository is structured into isolated, progressive modules that trace the evolution from raw TypeScript constructs to full component composition and DOM manipulation.

* **Context:** Architectural proof-of-concept and progressive educational reference targeting Angular 19 idioms: default standalone components, the unified Signals API (`input()`, `output()`, `viewChild()`), OnPush change detection, custom pipes, and host element lifecycle directives.
* **Key Patterns:**
  * **Default Standalone Architecture:** Elimination of `NgModule` boilerplate; standalone components import dependencies directly via the `@Component({ imports: [...] })` metadata array.
  * **Signal-Based Reactivity:** Unidirectional data flow leveraging reactive signal inputs (`input<Product>()`), standard outputs (`output<Product>()`), and programmatic child queries (`viewChild()`).
  * **Change Detection Optimization:** Explicit declaration of `ChangeDetectionStrategy.OnPush` on leaf components to decouple subtrees from the default zone-based dirty checking cycle.
  * **Encapsulated DOM Abstraction:** Custom attribute directives managing native DOM events (`@HostListener`), class bindings (`@HostBinding`), and host element references (`ElementRef`).

### Multi-Module Repository Topology

```
angular-framework-core/
├── 01_intro-cli/
│   └── my-app/                          # Angular CLI 19 Scaffolding & Workspace baseline
│       ├── angular.json                 # CLI build and test configurations
│       └── src/app/                     # Baseline bootstrap & routing setup
├── 02_js-ts/                            # TypeScript 5.7 & Modern JS foundational sandbox
│   ├── app.ts                           # OOP inheritance & polymorphic behaviors
│   ├── customer.ts & user.ts            # Class contracts & interface implementations
│   ├── interfaces.ts & variables.ts     # Generics, utility types (Partial, Pick, Record)
│   └── functions.ts                     # Arrow functions, parameter defaults & rest params
├── 03_components/
│   └── angular-components/              # Component architecture & reactive signals
│       └── src/app/
│           ├── product.ts               # Domain entity interface contract
│           ├── product-list/            # Container/smart component hosting viewChild queries
│           └── product-detail/          # Presentational component (Signals, OnPush, ViewEncapsulation.None)
└── 04_pipes-directives/
    └── angular-pipes-directives/        # View transformation & DOM extension lab
        └── src/app/
            ├── copyright.directive.ts   # ElementRef host manipulation directive
            ├── numeric.directive.ts     # @HostListener keyboard filtering directive
            ├── sort.pipe.ts             # In-memory pure collection sorting pipe
            └── product-list & detail    # Augmented presentation with CommonModule built-ins
```

---

## 🛠 Tech Stack

* **Framework & Core:** [Angular 19.2](https://angular.dev/) (`@angular/core`, `@angular/common`, `@angular/router`, `@angular/forms`)
* **Reactivity & Async:** [Signals API](https://angular.dev/guide/signals), [RxJS 7.8](https://rxjs.dev/), `zone.js` (`~0.15.0`)
* **Language & Compiler:** [TypeScript 5.7](https://www.typescriptlang.org/) (`~5.7.2`), `tslib` (`^2.3.0`)
* **Build Tooling & Scaffolding:** [Angular CLI 19.2](https://angular.dev/cli) (`@angular-devkit/build-angular`, esbuild / Vite dev server)
* **Testing Suite:** [Jasmine 5.6](https://jasmine.github.io/) (`jasmine-core`), [Karma 6.4](https://karma-runner.github.io/) (`karma-chrome-launcher`, `karma-jasmine`)
* **Code Quality & Workspace Config:** `.editorconfig`, VSCode Profiles, Angular Language Service

---

## ✨ Features & Modules

### 1. `01_intro-cli` — Workspace & Tooling Foundation
* Scaffolding via Angular CLI 19 with default standalone components.
* Strict workspace configuration (`angular.json`, `tsconfig.app.json`, `tsconfig.spec.json`).
* IDE integration profiles for Visual Studio Code (Angular Language Service, EditorConfig formatting rules).

### 2. `02_js-ts` — TypeScript & Modern JavaScript Fundamentals
* Strict typings, variable mutability rules (`const`, `let`, spread operators, immutability patterns).
* Dynamic function signatures, rest parameters, and closure scoping with arrow functions.
* Object-Oriented patterns: classes, access modifiers (`public`, `private`), inheritance (`extends`), and interfaces (`implements`).
* Generics and advanced utility types (`Partial<T>`, `Pick<T, K>`, `Record<K, T>`).

### 3. `03_components` — Component Lifecycle & Signal Reactivity
* **Signal Inputs & Outputs:** Modern declarative component I/O using `input<Product>()` and `output<Product>()` replacing legacy decorators.
* **Declarative View Queries:** Programmatic child resolution using `viewChild(ProductDetailComponent)`.
* **Change Detection & Encapsulation:** Performance tuning via `ChangeDetectionStrategy.OnPush` and global CSS rule exposure via `ViewEncapsulation.None`.
* **Lifecycle Hooks:** Component lifecycle monitoring through `OnInit`, `OnChanges` (`SimpleChanges`), `AfterViewInit`, and modern `DestroyRef` cleanup callbacks.

### 4. `04_pipes-directives` — View Transformation & DOM Directives
* **Pure Sort Pipe (`SortPipe`):** Transform collection pipe supporting dynamic property key sorting (`keyof Product`).
* **Built-in Pipes:** Integration of `CommonModule` utilities (`currency`, `keyvalue`, `lowercase`).
* **Copyright Directive (`[appCopyright]`):** Dynamic native footer injection using `ElementRef`.
* **Numeric Guard Directive (`[appNumeric]`):** Host element event interceptor restricting `<input>` fields to numeric ASCII entries via `@HostListener('keypress')` and `@HostBinding('class')`.

### Module Specifications

| Module | Primary Artifact | Architecture Pattern | Key API / Decorators |
|---|---|---|---|
| `01_intro-cli/my-app` | `AppComponent` | CLI Root Standalone Scaffold | `@Component`, `RouterOutlet`, `bootstrapApplication` |
| `02_js-ts` | `Customer`, `User`, `Product` | Pure TypeScript Sandbox | `interface`, `class`, `Record<K, V>`, `Partial<T>` |
| `03_components` | `ProductListComponent`, `ProductDetailComponent` | Smart / Dumb (Container / Presentational) | `input()`, `output()`, `viewChild()`, `ChangeDetectionStrategy.OnPush` |
| `04_pipes-directives` | `SortPipe`, `NumericDirective`, `CopyrightDirective` | Declarative DOM & View Augmentation | `@Pipe`, `@Directive`, `@HostBinding`, `@HostListener`, `ElementRef` |

---

## 🚀 Getting Started

### Prerequisites

* **Node.js:** `>= 18.19.0` or `>= 20.9.0` (LTS recommended)
* **Package Manager:** `npm` `>= 10.x`
* **Angular CLI:** `npm install -g @angular/cli@19` (Optional, local CLI binaries available per subproject)

### Installation

Clone the repository to your local development environment:

```bash
git clone https://github.com/fabogit/study-angular-framework-core.git
cd study-angular-framework-core
```

> [!IMPORTANT]
> The root directory does not contain a global `package.json`. Each subproject maintains its own isolated dependency tree. Do not run `npm install` in the root folder.

---

### Running the Subprojects

#### Module 01: Introductory Application
```bash
cd 01_intro-cli/my-app
npm install
npm start
# Navigate to http://localhost:4200
```

#### Module 02: TypeScript Compilation & Execution
```bash
cd 02_js-ts
# Transpile all TypeScript scripts
npx tsc

# Execute any compiled script with Node.js
node app.js
node variables.js
```

#### Module 03: Components & Signals Showcase
```bash
cd 03_components/angular-components
npm install
npm start
# Application serves at http://localhost:4200
```

#### Module 04: Pipes & Directives Lab
```bash
cd 04_pipes-directives/angular-pipes-directives
npm install
npm start
# Application serves at http://localhost:4200
```

---

### Running Unit Tests

Unit tests are pre-configured with Karma and Jasmine inside each Angular application:

```bash
# Run tests for Module 01
cd 01_intro-cli/my-app
npm test

# Run tests for Module 03
cd 03_components/angular-components
npm test

# Run tests for Module 04
cd 04_pipes-directives/angular-pipes-directives
npm test
```

### Production Build

To compile an optimized production bundle using the Angular 19 esbuild pipeline:

```bash
cd 03_components/angular-components
npm run build
# Compiled artifacts will be located in dist/angular-components/browser
```

---

## 📄 License & Author

Developed by [@fabogit](https://github.com/fabogit).
