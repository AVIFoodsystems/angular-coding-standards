# New Angular Project Setup Guide

## Overview

This guide provides step-by-step instructions for creating new Angular applications and libraries in the AVI Web Nx monorepo. Use this guide when starting new products like ReceiptIQ or adding new feature modules to existing applications.

## 📋 Table of Contents

- [Standard Tech Stack](#standard-tech-stack)
- [Project Setup Steps](#project-setup-steps)
- [Configuration Setup](#configuration-setup)
- [Library Structure](#library-structure)
- [Testing Setup](#testing-setup)
- [Example: ReceiptIQ Project](#example-receiptiq-project)
- [Checklist](#checklist)

---

## 🛠 Standard Tech Stack

### Core Framework
- **Angular 20+** - Latest stable version
- **TypeScript 5.6+** - Latest stable version
- **RxJS 7.8+** - Reactive programming
- **Nx 20+** - Monorepo tooling

### UI Framework & Components
- **Angular Material 20+** - UI component library
- **Angular CDK** - Component development kit
- **Angular Flex Layout** - Layout utilities (if needed)
- **Angular Animations** - Animation support

### State Management
- **NgRx Store 18+** - Global state management
- **NgRx Effects** - Side effect management
- **NgRx Entity** - Entity state management
- **NgRx Router Store** - Router state integration
- **NgRx DevTools** - Development debugging

### Forms & Validation
- **Angular Reactive Forms** - Form handling
- **Angular Validators** - Built-in validation
- **Custom Validators** - Business-specific validation

### HTTP & API
- **Angular HTTP Client** - HTTP requests
- **HTTP Interceptors** - Request/response processing
- **RxJS Operators** - Stream processing

### Testing
- **Jest** - Unit testing framework
- **Playwright** - E2E testing framework
- **@angular/testing** - Angular testing utilities
- **jest-auto-spies** - Automatic test spies
- **@hirez_io/observer-spy** - RxJS testing utilities

### Code Quality
- **ESLint** - Code linting
- **Prettier** - Code formatting
- **Husky** - Git hooks
- **lint-staged** - Pre-commit linting

### Development Tools
- **Angular CLI** - Project scaffolding
- **Nx CLI** - Monorepo management
- **TypeScript Strict Mode** - Type safety
- **Source Maps** - Debugging support

### Optional Libraries (Per Project Needs)
- **date-fns** - Date manipulation
- **lodash-es** - Utility functions
- **uuid** - Unique identifier generation
- **file-saver** - File download utilities
- **xlsx** - Excel file processing
- **pdf-lib** - PDF manipulation
- **ng2-pdf-viewer** - PDF viewing
- **ngx-mask** - Input masking
- **ngx-toastr** - Toast notifications

---

## 🚀 Project Setup Steps

### Step 1: Generate New Application

```bash
# Navigate to workspace root
cd /path/to/avi-web

# Generate new Angular application
npx nx generate @nx/angular:application receiptiq --routing=true --style=scss --standalone=true

# Generate E2E test project
npx nx generate @nx/angular:application receiptiq-e2e --project=receiptiq
```

### Step 2: Generate Feature Libraries

```bash
# Generate main feature libraries
npx nx generate @nx/angular:library receiptiq-libs/shared --buildable=true --publishable=false
npx nx generate @nx/angular:library receiptiq-libs/dashboard --buildable=true --publishable=false
npx nx generate @nx/angular:library receiptiq-libs/receipts --buildable=true --publishable=false
npx nx generate @nx/angular:library receiptiq-libs/analytics --buildable=true --publishable=false
npx nx generate @nx/angular:library receiptiq-libs/settings --buildable=true --publishable=false

# Generate admin library (if needed)
npx nx generate @nx/angular:library receiptiq-libs/admin --buildable=true --publishable=false
```

### Step 3: Install Dependencies

```bash
# Install core dependencies
npm install @angular/material@^20.0.0 @angular/cdk@^20.0.0
npm install @ngrx/store@^18.0.0 @ngrx/effects@^18.0.0 @ngrx/entity@^18.0.0
npm install @ngrx/router-store@^18.0.0 @ngrx/store-devtools@^18.0.0

# Install testing dependencies
npm install --save-dev jest-auto-spies @hirez_io/observer-spy
npm install --save-dev @playwright/test

# Install optional libraries (choose based on project needs)
npm install date-fns lodash-es uuid
npm install file-saver xlsx pdf-lib ng2-pdf-viewer
npm install ngx-mask ngx-toastr

# Install type definitions
npm install --save-dev @types/lodash-es @types/uuid @types/file-saver
```

### Step 4: Update Workspace Configuration

Update `tsconfig.base.json` to include path mappings:

```json
{
  "compilerOptions": {
    "paths": {
      "@avi-web/receiptiq-libs/shared": ["libs/receiptiq-libs/shared/src/index.ts"],
      "@avi-web/receiptiq-libs/dashboard": ["libs/receiptiq-libs/dashboard/src/index.ts"],
      "@avi-web/receiptiq-libs/receipts": ["libs/receiptiq-libs/receipts/src/index.ts"],
      "@avi-web/receiptiq-libs/analytics": ["libs/receiptiq-libs/analytics/src/index.ts"],
      "@avi-web/receiptiq-libs/settings": ["libs/receiptiq-libs/settings/src/index.ts"],
      "@avi-web/receiptiq-libs/admin": ["libs/receiptiq-libs/admin/src/index.ts"]
    }
  }
}
```

---

## ⚙️ Configuration Setup

### Step 1: Copy Configuration Files

```bash
# Copy ESLint configuration
cp config-examples/eslint.config.example.mjs apps/receiptiq/eslint.config.mjs

# Copy Prettier configuration (workspace level if not already done)
cp config-examples/.prettierrc.example .prettierrc
cp config-examples/.prettierignore.example .prettierignore

# Copy Jest configuration for each library
cp config-examples/jest.config.example.ts libs/receiptiq-libs/shared/jest.config.ts
cp config-examples/test-setup.example.ts libs/receiptiq-libs/shared/src/test-setup.ts

# Copy Playwright configuration
cp config-examples/playwright.config.example.ts apps/receiptiq-e2e/playwright.config.ts
cp config-examples/global-setup.example.ts apps/receiptiq-e2e/global-setup.ts
cp config-examples/global-teardown.example.ts apps/receiptiq-e2e/global-teardown.ts
```

### Step 2: Update Configuration Files

Update the following in each copied configuration:

**ESLint Configuration (`apps/receiptiq/eslint.config.mjs`):**
```javascript
'@angular-eslint/component-selector': [
  'error',
  {
    type: 'element',
    prefix: ['riq'], // ReceiptIQ prefix
    style: 'kebab-case'
  }
]
```

**Jest Configuration (each library):**
```typescript
export default {
  displayName: 'receiptiq-libs-shared', // Update for each library
  coverageDirectory: '../../coverage/libs/receiptiq-libs/shared', // Update path
  // ... other configurations
};
```

**Playwright Configuration (`apps/receiptiq-e2e/playwright.config.ts`):**
```typescript
const baseURL = process.env['BASE_URL'] || 'http://localhost:4300'; // Update port
webServer: {
  command: 'npx nx serve receiptiq', // Update command
  port: 4300, // Update port
}
```

---

## 📁 Library Structure

### Shared Library Structure

Create the following structure in `libs/receiptiq-libs/shared/src/lib/`:

```
libs/receiptiq-libs/shared/src/lib/
├── +state/                    # NgRx state management
│   ├── auth/
│   │   ├── actions/
│   │   ├── effects/
│   │   ├── models/
│   │   ├── reducers/
│   │   ├── selectors/
│   │   ├── services/
│   │   └── index.ts
│   ├── router/
│   └── index.ts
├── components/                # Shared UI components
│   ├── header/
│   ├── footer/
│   ├── navigation/
│   ├── loading-spinner/
│   ├── error-display/
│   └── index.ts
├── guards/                    # Route guards
│   ├── auth.guard.ts
│   ├── role.guard.ts
│   └── index.ts
├── interceptors/              # HTTP interceptors
│   ├── auth.interceptor.ts
│   ├── error.interceptor.ts
│   ├── loading.interceptor.ts
│   └── index.ts
├── services/                  # Shared services
│   ├── api/
│   ├── cache/
│   ├── notification/
│   └── index.ts
├── models/                    # TypeScript interfaces
│   ├── user.model.ts
│   ├── api-response.model.ts
│   └── index.ts
├── utils/                     # Utility functions
│   ├── date.utils.ts
│   ├── validation.utils.ts
│   └── index.ts
├── validators/                # Custom form validators
│   ├── email.validator.ts
│   ├── phone.validator.ts
│   └── index.ts
└── pipes/                     # Custom pipes
    ├── currency.pipe.ts
    ├── date-format.pipe.ts
    └── index.ts
```

### Feature Library Structure

Create the following structure in feature libraries (e.g., `libs/receiptiq-libs/receipts/`):

```
libs/receiptiq-libs/receipts/src/lib/
├── components/                # Feature-specific components
│   ├── receipt-list/
│   ├── receipt-detail/
│   ├── receipt-upload/
│   ├── receipt-search/
│   └── index.ts
├── pages/                     # Route components
│   ├── receipts-dashboard/
│   ├── receipt-viewer/
│   └── index.ts
├── services/                  # Feature services
│   ├── receipt-api.service.ts
│   ├── receipt-cache.service.ts
│   └── index.ts
├── models/                    # Feature models
│   ├── receipt.model.ts
│   ├── receipt-filter.model.ts
│   └── index.ts
├── guards/                    # Feature guards
├── resolvers/                 # Route resolvers
└── lib.routes.ts              # Feature routing
```

---

## 🧪 Testing Setup

### Unit Testing Setup

For each library, create test helper files:

```typescript
// libs/receiptiq-libs/shared/src/test-helpers/receipt.test.helpers.ts
import { Receipt, ReceiptStatus } from '../lib/models';

export function createMockReceipt(overrides: Partial<Receipt> = {}): Receipt {
  return {
    id: Math.floor(Math.random() * 1000),
    receiptNumber: `REC-${Date.now()}`,
    merchantName: 'Test Merchant',
    amount: 29.99,
    date: new Date(),
    status: ReceiptStatus.Processed,
    imageUrl: 'https://example.com/receipt.jpg',
    items: [],
    ...overrides
  };
}

export function createMockReceipts(count: number): Receipt[] {
  return Array.from({ length: count }, () => createMockReceipt());
}
```

### E2E Testing Setup

Create page objects for E2E tests:

```typescript
// apps/receiptiq-e2e/src/pages/receipt-dashboard.page.ts
import { Page, Locator } from '@playwright/test';
import { BasePage } from './base-page';

export class ReceiptDashboardPage extends BasePage {
  readonly uploadButton: Locator;
  readonly receiptList: Locator;
  readonly searchInput: Locator;
  readonly filterDropdown: Locator;

  constructor(page: Page) {
    super(page);
    this.uploadButton = page.getByTestId('upload-receipt-button');
    this.receiptList = page.getByTestId('receipt-list');
    this.searchInput = page.getByTestId('receipt-search-input');
    this.filterDropdown = page.getByTestId('receipt-filter-dropdown');
  }

  async uploadReceipt(filePath: string): Promise<void> {
    await this.uploadButton.click();
    const fileInput = this.page.locator('input[type="file"]');
    await fileInput.setInputFiles(filePath);
  }

  async searchReceipts(query: string): Promise<void> {
    await this.searchInput.fill(query);
    await this.page.keyboard.press('Enter');
  }

  async filterByStatus(status: string): Promise<void> {
    await this.filterDropdown.click();
    await this.page.getByRole('option', { name: status }).click();
  }
}
```

---

## 📋 Example: ReceiptIQ Project

### Complete Setup Commands

```bash
# 1. Generate application and libraries
npx nx generate @nx/angular:application receiptiq --routing=true --style=scss --standalone=true
npx nx generate @nx/angular:application receiptiq-e2e --project=receiptiq

# Generate feature libraries
npx nx generate @nx/angular:library receiptiq-libs/shared --buildable=true
npx nx generate @nx/angular:library receiptiq-libs/dashboard --buildable=true
npx nx generate @nx/angular:library receiptiq-libs/receipts --buildable=true
npx nx generate @nx/angular:library receiptiq-libs/analytics --buildable=true
npx nx generate @nx/angular:library receiptiq-libs/settings --buildable=true

# 2. Install dependencies
npm install @angular/material@^20.0.0 @angular/cdk@^20.0.0
npm install @ngrx/store@^18.0.0 @ngrx/effects@^18.0.0 @ngrx/entity@^18.0.0
npm install date-fns lodash-es uuid file-saver xlsx ng2-pdf-viewer

# 3. Copy configurations
cp config-examples/eslint.config.example.mjs apps/receiptiq/eslint.config.mjs
cp config-examples/jest.config.example.ts libs/receiptiq-libs/shared/jest.config.ts
cp config-examples/playwright.config.example.ts apps/receiptiq-e2e/playwright.config.ts

# 4. Update app component selector prefix to 'riq'
# 5. Update project.json serve port to 4300
# 6. Create initial components and services
```

### Initial Component Generation

```bash
# Generate shared components
npx nx generate @nx/angular:component header --project=receiptiq-libs-shared --standalone=true
npx nx generate @nx/angular:component navigation --project=receiptiq-libs-shared --standalone=true
npx nx generate @nx/angular:component loading-spinner --project=receiptiq-libs-shared --standalone=true

# Generate receipt components
npx nx generate @nx/angular:component receipt-list --project=receiptiq-libs-receipts --standalone=true
npx nx generate @nx/angular:component receipt-upload --project=receiptiq-libs-receipts --standalone=true
npx nx generate @nx/angular:component receipt-viewer --project=receiptiq-libs-receipts --standalone=true

# Generate dashboard components
npx nx generate @nx/angular:component dashboard-overview --project=receiptiq-libs-dashboard --standalone=true
npx nx generate @nx/angular:component metrics-cards --project=receiptiq-libs-dashboard --standalone=true
```

### Initial Service Generation

```bash
# Generate shared services
npx nx generate @nx/angular:service services/api/receipt-api --project=receiptiq-libs-shared
npx nx generate @nx/angular:service services/notification/notification --project=receiptiq-libs-shared

# Generate feature services
npx nx generate @nx/angular:service services/receipt-processing --project=receiptiq-libs-receipts
npx nx generate @nx/angular:service services/analytics --project=receiptiq-libs-analytics
```

### App Configuration

Update `apps/receiptiq/src/app/app.config.ts`:

```typescript
import { ApplicationConfig, provideZoneChangeDetection } from '@angular/core';
import { provideRouter } from '@angular/router';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { provideAnimationsAsync } from '@angular/platform-browser/animations/async';
import { provideStore } from '@ngrx/store';
import { provideEffects } from '@ngrx/effects';
import { provideStoreDevtools } from '@ngrx/store-devtools';
import { provideRouterStore } from '@ngrx/router-store';

import { routes } from './app.routes';
import { authInterceptor } from '@avi-web/receiptiq-libs/shared';

export const appConfig: ApplicationConfig = {
  providers: [
    provideZoneChangeDetection({ eventCoalescing: true }),
    provideRouter(routes),
    provideHttpClient(withInterceptors([authInterceptor])),
    provideAnimationsAsync(),
    provideStore(),
    provideEffects(),
    provideStoreDevtools({ maxAge: 25 }),
    provideRouterStore(),
  ],
};
```

---

## ✅ Project Setup Checklist

### Initial Setup
- [ ] Generate application with Nx CLI
- [ ] Generate E2E test project
- [ ] Generate required feature libraries
- [ ] Install core dependencies (Angular Material, NgRx, etc.)
- [ ] Install testing dependencies (Jest, Playwright, etc.)
- [ ] Update tsconfig.base.json with path mappings

### Configuration
- [ ] Copy and customize ESLint configuration
- [ ] Copy and customize Prettier configuration
- [ ] Copy and customize Jest configuration for each library
- [ ] Copy and customize Playwright configuration
- [ ] Update component selector prefix
- [ ] Update serve ports in project.json

### Code Structure
- [ ] Create shared library folder structure
- [ ] Create feature library folder structures
- [ ] Generate initial components with Nx CLI
- [ ] Generate initial services with Nx CLI
- [ ] Set up NgRx state structure
- [ ] Create barrel exports (index.ts files)

### Testing Setup
- [ ] Create test helper functions
- [ ] Set up E2E page objects
- [ ] Configure test data fixtures
- [ ] Set up global test setup/teardown
- [ ] Verify test commands work

### Development Workflow
- [ ] Set up pre-commit hooks with Husky
- [ ] Configure IDE settings (VS Code/WebStorm)
- [ ] Set up development scripts in package.json
- [ ] Configure CI/CD pipeline integration
- [ ] Create README for the new project

### Quality Assurance
- [ ] Run linting and fix any issues
- [ ] Run unit tests and ensure they pass
- [ ] Run E2E tests and ensure they pass
- [ ] Verify build process works
- [ ] Check bundle size and performance

### Documentation
- [ ] Create project-specific README
- [ ] Document API endpoints and models
- [ ] Create development setup instructions
- [ ] Document deployment process
- [ ] Update main project documentation

---

## 🚀 Getting Started Commands

Once setup is complete, use these commands for development:

```bash
# Development
npm run receiptiq:serve          # Start development server
npm run receiptiq:build          # Build for production
npm run receiptiq:test           # Run unit tests
npm run receiptiq:e2e           # Run E2E tests
npm run receiptiq:lint          # Run linting

# Testing
npx nx test receiptiq-libs-shared      # Test specific library
npx nx test receiptiq-libs-receipts    # Test receipts library
npx nx e2e receiptiq-e2e --watch       # Run E2E tests in watch mode

# Code Quality
npm run lint                     # Lint all projects
npm run format                   # Format all code
npm run affected:test           # Test affected projects
npm run affected:build          # Build affected projects
```

This comprehensive setup guide ensures that every new project in your monorepo follows the established coding standards and includes all necessary tooling for successful development.