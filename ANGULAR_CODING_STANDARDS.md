# Angular Coding Standards for AVI Web Monorepo

## Table of Contents

- [1. Project Architecture & Organization](#1-project-architecture--organization)
- [2. Folder Structure Standards](#2-folder-structure-standards)
- [3. Naming Conventions](#3-naming-conventions)
- [4. Angular Component Standards](#4-angular-component-standards)
- [5. State Management (NGRX)](#5-state-management-ngrx)
- [6. TypeScript Standards](#6-typescript-standards)
- [7. Testing Standards](#7-testing-standards)
- [8. E2E Testing with Playwright & Page Object Model](#8-e2e-testing-with-playwright--page-object-model)
- [9. Code Quality & Formatting](#9-code-quality--formatting)
- [10. Performance & Best Practices](#10-performance--best-practices)
- [11. Security & Accessibility](#11-security--accessibility)
- [12. Documentation Standards](#12-documentation-standards)

---

## Overview

This document establishes comprehensive coding standards for Angular development within the AVI Web Nx monorepo. These standards ensure consistency, maintainability, and scalability across all applications and libraries.

### Key Principles

- **Consistency**: Uniform code structure across all projects
- **Maintainability**: Code that is easy to read, understand, and modify
- **Scalability**: Patterns that support growth and team expansion
- **Type Safety**: Leverage TypeScript's full potential
- **Performance**: Optimize for runtime performance and bundle size
- **Testing**: Comprehensive testing strategy with clear patterns

---

## 1. Project Architecture & Organization

### 1.1 Nx Monorepo Structure

The monorepo follows a clear separation between applications and libraries:

```
avi-web/
├── apps/                    # Application projects
│   ├── vendor-portal/       # Vendor portal application
│   ├── vendor-portal-e2e/   # E2E tests for vendor portal
│   ├── drasi-field/         # Mobile field application
│   ├── drasi-manager/       # Manager web application
│   ├── vending-routes/      # Vending handheld application
│   └── agora/               # Agora application
├── libs/                    # Shared library projects
│   ├── core/                # Cross-application shared libraries
│   ├── vendor-portal-libs/  # Vendor portal feature libraries
│   ├── drasi-libs/          # Drasi-specific libraries
│   └── vending-routes-libs/ # Vending routes feature libraries
└── tools/                   # Development tools and utilities
```

### 1.2 Library Classification

#### Core Libraries (`libs/core/`)
- **Purpose**: Cross-application functionality
- **Examples**: `auth`, `shared`, `network`, `ui`, `environments`
- **Dependencies**: No dependencies on feature libraries

#### Feature Libraries (`libs/{app-name}-libs/`)
- **Purpose**: Application-specific functionality
- **Examples**: `accounts`, `invoices`, `shared`, `home`
- **Dependencies**: Can depend on core libraries and other feature libraries within the same domain

#### Shared Libraries
- **Purpose**: Common functionality within an application domain
- **Examples**: `vendor-portal-libs/shared`
- **Dependencies**: Only core libraries and utilities

### 1.3 Dependency Rules

```typescript
// ✅ ALLOWED: Feature library importing from core
import { AuthService } from '@avi-web/core/auth';

// ✅ ALLOWED: Feature library importing from domain shared
import { VendorService } from '@avi-web/vendor-portal-libs/shared';

// ❌ FORBIDDEN: Core library importing from feature library
import { InvoiceService } from '@avi-web/vendor-portal-libs/invoices';

// ❌ FORBIDDEN: Cross-domain feature library imports
import { TaskService } from '@avi-web/drasi-libs/tasks';
```

### 1.4 Barrel Exports

Each library must have a clean public API via `index.ts`:

```typescript
// libs/vendor-portal-libs/shared/src/index.ts
export * from './lib/components';
export * from './lib/services';
export * from './lib/+state';
export * from './lib/guards';
export * from './lib/interceptors';
export * from './lib/policies';
export * from './lib/utils';
export * from './lib/validators';
```

#### Barrel Export Rules

- **Required**: Each library root must have an `index.ts` file for public API
- **Conditional**: Only create `index.ts` files within folders that contain **more than one non-spec file**
- **Excluded**: Never include `*.spec.ts` files in barrel exports

```typescript
// ✅ REQUIRED: Library root index.ts
// libs/vendor-portal-libs/shared/src/index.ts
export * from './lib/components';
export * from './lib/services';

// ✅ CONDITIONAL: Create index.ts when folder has multiple non-spec files
// libs/vendor-portal-libs/shared/src/lib/components/index.ts
export * from './vendor-typeahead/vendor-typeahead.component';
export * from './invoice-modal/invoice-modal.component';
export * from './status-badge/status-badge.component';

// ❌ AVOID: Don't create index.ts for single file folders
// libs/vendor-portal-libs/shared/src/lib/guards/
// └── auth.guard.ts (single file - no index.ts needed)

// ❌ NEVER: Include spec files in exports
export * from './vendor-typeahead/vendor-typeahead.component.spec'; // Wrong!
```

#### Path Aliases Configuration

Configure path aliases in `tsconfig.base.json` to reference library barrel exports:

```json
// tsconfig.base.json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      // Core libraries
      "@avi-web/core/auth": ["libs/core/auth/src/index.ts"],
      "@avi-web/core/shared": ["libs/core/shared/src/index.ts"],
      "@avi-web/core/network": ["libs/core/network/src/index.ts"],
      "@avi-web/core/ui": ["libs/core/ui/src/index.ts"],
      "@avi-web/core/environments": ["libs/core/environments/src/index.ts"],

      // Vendor Portal libraries
      "@avi-web/vendor-portal-libs/shared": ["libs/vendor-portal-libs/shared/src/index.ts"],
      "@avi-web/vendor-portal-libs/accounts": ["libs/vendor-portal-libs/accounts/src/index.ts"],
      "@avi-web/vendor-portal-libs/invoices": ["libs/vendor-portal-libs/invoices/src/index.ts"],
      "@avi-web/vendor-portal-libs/home": ["libs/vendor-portal-libs/home/src/index.ts"],

      // Drasi libraries
      "@avi-web/drasi-libs/shared": ["libs/drasi-libs/shared/src/index.ts"],
      "@avi-web/drasi-libs/tasks": ["libs/drasi-libs/tasks/src/index.ts"],
      "@avi-web/drasi-libs/routes": ["libs/drasi-libs/routes/src/index.ts"],

      // Vending Routes libraries
      "@avi-web/vending-routes-libs/shared": ["libs/vending-routes-libs/shared/src/index.ts"],
      "@avi-web/vending-routes-libs/inventory": ["libs/vending-routes-libs/inventory/src/index.ts"]
    }
  }
}
```

#### Cross-Library Import Examples

```typescript
// ✅ GOOD: Feature library importing from core
// libs/vendor-portal-libs/accounts/src/lib/services/account.service.ts
import { AuthService } from '@avi-web/core/auth';
import { HttpService } from '@avi-web/core/network';
import { NotificationService } from '@avi-web/core/ui';

// ✅ GOOD: Feature library importing from domain shared
// libs/vendor-portal-libs/invoices/src/lib/components/invoice-form.component.ts
import { VendorService, AccountFilters } from '@avi-web/vendor-portal-libs/shared';
import { LoadingSpinnerComponent } from '@avi-web/core/ui';

// ✅ GOOD: Application importing from feature libraries
// apps/vendor-portal/src/app/app.component.ts
import { HomeComponent } from '@avi-web/vendor-portal-libs/home';
import { AuthGuard } from '@avi-web/core/auth';

// ❌ FORBIDDEN: Core library importing from feature library
// libs/core/auth/src/lib/auth.service.ts
import { InvoiceService } from '@avi-web/vendor-portal-libs/invoices'; // Wrong!

// ❌ FORBIDDEN: Cross-domain feature library imports
// libs/vendor-portal-libs/accounts/src/lib/services/account.service.ts
import { TaskService } from '@avi-web/drasi-libs/tasks'; // Wrong!

// ❌ AVOID: Relative imports across libraries
import { VendorService } from '../../../shared/src/lib/services/vendor.service'; // Wrong!
```

#### Developer Workflow

1. **Create Library**: Generate new library using Nx CLI
   ```bash
   npx nx g @nx/angular:library my-feature --directory=libs/vendor-portal-libs
   ```

2. **Configure Barrel Export**: Create `index.ts` with public API
   ```typescript
   // libs/vendor-portal-libs/my-feature/src/index.ts
   export * from './lib/components';
   export * from './lib/services';
   ```

3. **Add Path Alias**: Update `tsconfig.base.json` paths
   ```json
   "@avi-web/vendor-portal-libs/my-feature": ["libs/vendor-portal-libs/my-feature/src/index.ts"]
   ```

4. **Use Alias in Imports**: Reference the library via alias
   ```typescript
   import { MyFeatureService } from '@avi-web/vendor-portal-libs/my-feature';
   ```

---

## 2. Folder Structure Standards

### 2.1 Application Structure

```
apps/vendor-portal/
├── src/
│   ├── app/
│   │   ├── app.component.ts
│   │   ├── app.component.html
│   │   ├── app.component.scss
│   │   ├── app.component.spec.ts
│   │   ├── app.config.ts
│   │   └── app.routes.ts
│   ├── assets/
│   │   ├── images/
│   │   └── fonts/
│   ├── styles/
│   │   └── _amplify-auth-styles.scss
│   ├── custom-theme.scss
│   ├── styles.scss
│   ├── index.html
│   ├── main.ts
│   └── polyfills.ts
├── eslint.config.mjs
├── jest.config.ts
├── project.json
└── tsconfig.*.json
```

### 2.2 Feature Library Structure

```
libs/vendor-portal-libs/invoices/
├── src/
│   ├── lib/
│   │   ├── components/
│   │   │   ├── invoice-form/
│   │   │   │   ├── invoice-form.component.ts
│   │   │   │   ├── invoice-form.component.html
│   │   │   │   ├── invoice-form.component.scss
│   │   │   │   └── invoice-form.component.spec.ts
│   │   │   └── index.ts
│   │   ├── services/
│   │   ├── guards/
│   │   ├── models/
│   │   └── lib.routes.ts
│   ├── index.ts
│   └── test-setup.ts
├── README.md
├── eslint.config.mjs
├── jest.config.ts
├── project.json
└── tsconfig.*.json
```

### 2.3 Shared Library Structure (with NGRX)

```
libs/vendor-portal-libs/shared/
├── src/
│   ├── lib/
│   │   ├── +state/
│   │   │   ├── account/
│   │   │   │   ├── actions/
│   │   │   │   ├── effects/
│   │   │   │   ├── models/
│   │   │   │   ├── reducers/
│   │   │   │   ├── selectors/
│   │   │   │   ├── services/
│   │   │   │   └── index.ts
│   │   │   └── index.ts
│   │   ├── components/
│   │   ├── guards/
│   │   ├── interceptors/
│   │   ├── policies/
│   │   ├── utils/
│   │   └── validators/
│   ├── index.ts
│   └── test-setup.ts
```

#### Signal Store Services (Following NGRX Official Patterns)

Services within the `+state/feature/services/` folder should use NGRX Signal Store following official patterns:

```typescript
// libs/vendor-portal-libs/shared/src/lib/+state/account/services/account.store.ts
import { computed, inject } from '@angular/core';
import { patchState, signalStore, withComputed, withMethods, withState } from '@ngrx/signals';
import { withEntities, addEntity, updateEntity, removeEntity } from '@ngrx/signals/entities';
import { Account, AccountFilters } from '../models';
import { AccountHttpService } from './account-http.service';

type AccountState = {
  selectedAccountId: number | null;
  filters: AccountFilters;
  loading: boolean;
  error: string | null;
};

const initialState: AccountState = {
  selectedAccountId: null,
  filters: {},
  loading: false,
  error: null
};

export const AccountStore = signalStore(
  { providedIn: 'root' },
  withState(initialState),
  withEntities<Account>(),
  withComputed(({ entities, selectedAccountId, filters }) => ({
    selectedAccount: computed(() => {
      const id = selectedAccountId();
      return id ? entities()[id] : null;
    }),
    filteredAccounts: computed(() => {
      const allAccounts = Object.values(entities());
      const currentFilters = filters();

      return allAccounts.filter(account => {
        if (currentFilters.vendorId && account.vendorId !== currentFilters.vendorId) {
          return false;
        }
        if (currentFilters.accountNumber && !account.accountNumber.includes(currentFilters.accountNumber)) {
          return false;
        }
        return true;
      });
    }),
    hasActiveFilters: computed(() => Object.keys(filters()).length > 0),
    accountCount: computed(() => Object.keys(entities()).length)
  })),
  withMethods((store) => {
    const accountHttpService = inject(AccountHttpService);

    return {
      // Loading methods
      async loadAccounts(): Promise<void> {
        patchState(store, { loading: true, error: null });

        try {
          const accounts = await accountHttpService.getAccounts().toPromise();
          patchState(store, (state) => ({
            ...addEntity(accounts, state),
            loading: false
          }));
        } catch (error) {
          patchState(store, {
            loading: false,
            error: error instanceof Error ? error.message : 'Failed to load accounts'
          });
        }
      },

      async loadAccount(id: number): Promise<void> {
        patchState(store, { loading: true, error: null });

        try {
          const account = await accountHttpService.getAccount(id).toPromise();
          patchState(store, (state) => ({
            ...addEntity(account, state),
            loading: false
          }));
        } catch (error) {
          patchState(store, {
            loading: false,
            error: error instanceof Error ? error.message : 'Failed to load account'
          });
        }
      },

      // Selection methods
      selectAccount(accountId: number | null): void {
        patchState(store, { selectedAccountId: accountId });
      },

      // Filter methods
      updateFilters(filters: Partial<AccountFilters>): void {
        patchState(store, (state) => ({
          filters: { ...state.filters, ...filters }
        }));
      },

      clearFilters(): void {
        patchState(store, { filters: {} });
      },

      // CRUD methods
      async createAccount(accountData: Omit<Account, 'id'>): Promise<void> {
        patchState(store, { loading: true, error: null });

        try {
          const newAccount = await accountHttpService.createAccount(accountData).toPromise();
          patchState(store, (state) => ({
            ...addEntity(newAccount, state),
            loading: false,
            selectedAccountId: newAccount.id
          }));
        } catch (error) {
          patchState(store, {
            loading: false,
            error: error instanceof Error ? error.message : 'Failed to create account'
          });
        }
      },

      async updateAccount(id: number, changes: Partial<Account>): Promise<void> {
        patchState(store, { loading: true, error: null });

        try {
          const updatedAccount = await accountHttpService.updateAccount(id, changes).toPromise();
          patchState(store, (state) => ({
            ...updateEntity({ id, changes: updatedAccount }, state),
            loading: false
          }));
        } catch (error) {
          patchState(store, {
            loading: false,
            error: error instanceof Error ? error.message : 'Failed to update account'
          });
        }
      },

      async deleteAccount(id: number): Promise<void> {
        patchState(store, { loading: true, error: null });

        try {
          await accountHttpService.deleteAccount(id).toPromise();
          patchState(store, (state) => ({
            ...removeEntity(id, state),
            loading: false,
            selectedAccountId: state.selectedAccountId === id ? null : state.selectedAccountId
          }));
        } catch (error) {
          patchState(store, {
            loading: false,
            error: error instanceof Error ? error.message : 'Failed to delete account'
          });
        }
      },

      // Utility methods
      clearError(): void {
        patchState(store, { error: null });
      },

      resetStore(): void {
        patchState(store, () => ({
          ...initialState,
          entities: {},
          ids: []
        }));
      }
    };
  })
);
```

#### Custom Store Features

Create reusable store features following NGRX patterns:

```typescript
// libs/vendor-portal-libs/shared/src/lib/+state/features/with-request-status.ts
import { computed } from '@angular/core';
import { signalStoreFeature, withComputed, withState } from '@ngrx/signals';

export type RequestStatus = 'idle' | 'pending' | 'fulfilled' | { error: string };
export type RequestStatusState = { requestStatus: RequestStatus };

export function withRequestStatus() {
  return signalStoreFeature(
    withState<RequestStatusState>({ requestStatus: 'idle' }),
    withComputed(({ requestStatus }) => ({
      isPending: computed(() => requestStatus() === 'pending'),
      isFulfilled: computed(() => requestStatus() === 'fulfilled'),
      isError: computed(() => typeof requestStatus() === 'object'),
      error: computed(() => {
        const status = requestStatus();
        return typeof status === 'object' ? status.error : null;
      }),
    }))
  );
}
```

#### HTTP Services Integration

HTTP services should remain simple and focused on API communication:

```typescript
// libs/vendor-portal-libs/shared/src/lib/+state/account/services/account-http.service.ts
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';
import { Account } from '../models';

@Injectable({
  providedIn: 'root'
})
export class AccountHttpService {
  private readonly http = inject(HttpClient);
  private readonly baseUrl = '/api/accounts';

  getAccounts(): Observable<Account[]> {
    return this.http.get<Account[]>(this.baseUrl);
  }

  getAccount(id: number): Observable<Account> {
    return this.http.get<Account>(`${this.baseUrl}/${id}`);
  }

  createAccount(account: Omit<Account, 'id'>): Observable<Account> {
    return this.http.post<Account>(this.baseUrl, account);
  }

  updateAccount(id: number, changes: Partial<Account>): Observable<Account> {
    return this.http.put<Account>(`${this.baseUrl}/${id}`, changes);
  }

  deleteAccount(id: number): Observable<void> {
    return this.http.delete<void>(`${this.baseUrl}/${id}`);
  }
}
```

#### Component Integration

Components should inject and use the Signal Store:

```typescript
// libs/vendor-portal-libs/accounts/src/lib/components/account-list.component.ts
import { Component, inject, OnInit } from '@angular/core';
import { AccountStore } from '@avi-web/vendor-portal-libs/shared';

@Component({
  selector: 'vp-account-list',
  template: `
    <div>
      @if (store.loading()) {
        <mat-progress-spinner diameter="40"></mat-progress-spinner>
      }

      @if (store.error()) {
        <div class="error-message" data-testid="error-message">
          {{ store.error() }}
          <button mat-button (click)="store.clearError()">Dismiss</button>
        </div>
      }

      <div class="filter-controls">
        <mat-form-field>
          <mat-label>Search Account Number</mat-label>
          <input
            matInput
            [value]="store.filters().accountNumber || ''"
            (input)="updateAccountNumberFilter($event)"
            data-testid="account-number-filter"
          >
        </mat-form-field>

        @if (store.hasActiveFilters()) {
          <button mat-button (click)="store.clearFilters()">Clear Filters</button>
        }
      </div>

      <div class="account-list">
        @for (account of store.filteredAccounts(); track account.id) {
          <mat-card
            class="account-card"
            [class.selected]="store.selectedAccountId() === account.id"
            (click)="store.selectAccount(account.id)"
            [data-testid]="'account-card-' + account.id"
          >
            <mat-card-header>
              <mat-card-title>{{ account.name }}</mat-card-title>
              <mat-card-subtitle>{{ account.accountNumber }}</mat-card-subtitle>
            </mat-card-header>
          </mat-card>
        }
      </div>
    </div>
  `,
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class AccountListComponent implements OnInit {
  readonly store = inject(AccountStore);

  ngOnInit(): void {
    this.store.loadAccounts();
  }

  updateAccountNumberFilter(event: Event): void {
    const target = event.target as HTMLInputElement;
    this.store.updateFilters({ accountNumber: target.value });
  }
}
```

### 2.4 Component Organization

Each component should be in its own folder with related files:

```
components/vendor-typeahead/
├── vendor-typeahead.component.ts
├── vendor-typeahead.component.html
├── vendor-typeahead.component.scss
└── vendor-typeahead.component.spec.ts
```

For complex components with sub-components:

```
components/invoice-details-modal/
├── invoice-details-modal.component.ts
├── invoice-details-modal.component.html
├── invoice-details-modal.component.scss
├── invoice-details-modal.component.spec.ts
├── invoice-details/
│   ├── invoice-details.component.ts
│   ├── invoice-details.component.html
│   ├── invoice-details.component.scss
│   └── invoice-details.component.spec.ts
├── invoice-filelist/
└── invoice-history/
```

---

## 3. Naming Conventions

### 3.1 Files and Folders

- **Folders**: `kebab-case`
  ```
  vendor-typeahead/
  invoice-details-modal/
  account-delete-modal/
  ```

- **Files**: `kebab-case` with appropriate suffixes
  ```
  vendor-typeahead.component.ts
  invoice-http.service.ts
  account.reducer.ts
  vendor.selectors.ts
  ```

### 3.2 TypeScript Classes and Interfaces

- **Components**: `PascalCase` with `Component` suffix
  ```typescript
  export class VendorTypeaheadComponent
  export class InvoiceImportComponent
  export class AccountDeleteModalComponent
  ```

- **Services**: `PascalCase` with `Service` suffix
  ```typescript
  export class VendorService
  export class InvoiceHttpService
  export class DeliveryAccountHttpService
  ```

- **Interfaces**: `PascalCase` with descriptive names
  ```typescript
  export interface Vendor
  export interface Invoice
  export interface AccountFilters
  export interface ExtractedData
  ```

- **Models**: `PascalCase` with descriptive names
  ```typescript
  export interface InvoiceQueue
  export interface InvoiceProcessRecord
  export interface ReceiptHistoryEvent
  ```

### 3.3 Constants and Enums

- **Constants**: `UPPER_SNAKE_CASE`
  ```typescript
  export const API_ENDPOINTS = {
    ACCOUNTS: '/api/accounts',
    INVOICES: '/api/invoices'
  };
  
  export const DEFAULT_PAGE_SIZE = 50;
  ```

- **String Literals**: Preferred over enums for performance and type safety
  ```typescript
  // ✅ PREFERRED: Use string literal types (const assertions)
  export const InvoiceStatus = {
    Pending: 'PENDING',
    Processed: 'PROCESSED',
    Sent: 'SENT',
    Failed: 'FAILED'
  } as const;
  
  export type InvoiceStatus = typeof InvoiceStatus[keyof typeof InvoiceStatus];
  
  // ✅ PREFERRED: Union types for simple cases
  export type AccountType = 'vendor' | 'internal' | 'partner';
  export type SortOrder = 'asc' | 'desc';
  export type LoadingState = 'idle' | 'loading' | 'success' | 'error';
  
  // ✅ USAGE: Type-safe and performant
  function updateInvoiceStatus(status: InvoiceStatus) {
    // TypeScript provides full autocomplete and type checking
    if (status === InvoiceStatus.Pending) {
      // Handle pending status
    }
  }
  ```

- **Enums**: Only for rare open-ended cases with extensibility needs
  ```typescript
  // ❌ AVOID: Traditional enums (poor tree-shaking, larger bundle)
  export enum InvoiceStatus {
    Pending = 'PENDING',
    Processed = 'PROCESSED'
  }
  
  // ✅ RARE EXCEPTION: Only when you need extensible, open-ended values
  export enum LogLevel {
    Debug = 0,
    Info = 1,
    Warn = 2,
    Error = 3,
    Fatal = 4
  }
  ```

#### Benefits of String Literals over Enums

- **Performance**: Better tree-shaking and smaller bundle sizes
- **Type Safety**: Full TypeScript type checking and inference
- **Readability**: Clear intent with explicit string values
- **Flexibility**: Easy to extend with union types
- **Compatibility**: Works seamlessly with modern Angular patterns

### 3.4 Test ID Attributes

Use `data-testid` with descriptive, hierarchical names:

```html
<!-- ✅ Good -->
<button data-testid="submit-button">Submit</button>
<div data-testid="invoice-details-modal">
  <button data-testid="confirm-button">Confirm</button>
  <button data-testid="cancel-button">Cancel</button>
</div>

<!-- ❌ Avoid -->
<button data-testid="btn1">Submit</button>
<button id="submit">Submit</button>
```

### 3.5 NGRX Naming Conventions

#### When to Use Each Pattern

- **NGRX Signal Store**: Preferred for new development (local and feature state)
- **Classic NGRX**: Only for legacy code or when global state management with traditional patterns is required

#### Classic NGRX Naming (Legacy/Global State Only)

Use these patterns only for existing classic NGRX implementations:

- **Actions**: `[Feature] Action Description`
  ```typescript
  export const loadAccounts = createAction('[Account] Load Accounts');
  export const loadAccountsSuccess = createAction(
    '[Account] Load Accounts Success',
    props<{ accounts: Account[] }>()
  );
  export const loadAccountsFailure = createAction(
    '[Account] Load Accounts Failure',
    props<{ error: string }>()
  );
  ```

- **Selectors**: Must use `select` prefix
  ```typescript
  export const selectAllAccounts = createSelector(/* ... */);
  export const selectAccountsLoading = createSelector(/* ... */);
  export const selectAccountById = createSelector(/* ... */);
  ```

#### NGRX Signal Store Naming (Preferred)

For new development, use Signal Store patterns:

- **Store Name**: `PascalCase` with `Store` suffix
  ```typescript
  export const AccountStore = signalStore(/* ... */);
  export const InvoiceStore = signalStore(/* ... */);
  export const UserPreferencesStore = signalStore(/* ... */);
  ```

- **Store Methods**: Descriptive verb-based names using `camelCase`
  ```typescript
  export const AccountStore = signalStore(
    withMethods((store) => ({
      // Loading methods
      loadAccounts(): Promise<void> { /* ... */ },
      loadAccount(id: number): Promise<void> { /* ... */ },
  
      // CRUD methods
      createAccount(data: CreateAccountRequest): Promise<void> { /* ... */ },
      updateAccount(id: number, changes: Partial<Account>): Promise<void> { /* ... */ },
      deleteAccount(id: number): Promise<void> { /* ... */ },
  
      // Selection methods
      selectAccount(id: number): void { /* ... */ },
      clearSelection(): void { /* ... */ },
  
      // Filter methods
      updateFilters(filters: Partial<AccountFilters>): void { /* ... */ },
      clearFilters(): void { /* ... */ },
  
      // Utility methods
      resetStore(): void { /* ... */ },
      refreshData(): Promise<void> { /* ... */ }
    }))
  );
  ```

- **Computed Signals**: Descriptive names without prefixes
  ```typescript
  export const AccountStore = signalStore(
    withComputed(({ entities, selectedAccountId, filters }) => ({
      selectedAccount: computed(() => /* ... */),
      filteredAccounts: computed(() => /* ... */),
      accountCount: computed(() => /* ... */),
      hasActiveFilters: computed(() => /* ... */),
      isEmpty: computed(() => /* ... */),
      isLoading: computed(() => /* ... */)
    }))
  );
  ```

- **Custom Store Features**: `with` prefix + `PascalCase`
  ```typescript
  // ✅ Good: Custom feature naming
  export function withRequestStatus() { /* ... */ }
  export function withPagination() { /* ... */ }
  export function withSorting() { /* ... */ }
  export function withFiltering() { /* ... */ }
  export function withCaching() { /* ... */ }
  
  // ✅ Usage
  export const ProductStore = signalStore(
    withState(initialState),
    withEntities<Product>(),
    withRequestStatus(),
    withPagination(),
    withSorting(),
    withMethods(/* ... */)
  );
  ```

#### Signal Store Action Groups (When Actions Are Needed)

While Signal Store typically doesn't require traditional actions, use `createActionGroup` when you need to dispatch actions (e.g., for global state integration or effects):

```typescript
// libs/vendor-portal-libs/shared/src/lib/+state/auth/auth.actions.ts
import { createActionGroup, props, emptyProps } from '@ngrx/store';
import { HttpErrorResponse } from '@angular/common/http';
import { LoginRequest, AviJwtTokenModel, UserModel, AVIBranch } from '../models';

export const AuthActions = createActionGroup({
  source: 'Auth',
  events: {
    // Use PascalCase for single-word events
    Authenticating: props<{ login: LoginRequest }>(),

    // Use 'Title Case' for multi-word events
    'Authentication Success': props<{ token: AviJwtTokenModel }>(),
    'Authentication Failed': props<{ error: HttpErrorResponse }>(),
    'Load User Info': emptyProps(),
    'Load User Info Success': props<{
      userInfo?: UserModel;
      selectedBranch?: AVIBranch;
    }>(),
    'Load User Info Failed': props<{ error: HttpErrorResponse }>(),

    // Additional auth events
    'Logout': emptyProps(),
    'Token Refresh': emptyProps(),
    'Token Refresh Success': props<{ token: AviJwtTokenModel }>(),
    'Token Refresh Failed': props<{ error: HttpErrorResponse }>(),
  }
});

// Usage in Signal Store or Effects
export const AuthStore = signalStore(
  withMethods((store) => {
    const actions = inject(Store); // If dispatching to global store

    return {
      authenticate(loginRequest: LoginRequest): void {
        // Dispatch action if needed for global state or effects
        actions.dispatch(AuthActions.authenticating({ login: loginRequest }));

        // Or handle directly in Signal Store
        patchState(store, { loading: true, error: null });
      }
    };
  })
);
```

#### Action Group Naming Rules

- **Source**: Feature name in PascalCase (e.g., `'Auth'`, `'Invoice'`, `'Account'`)
- **Single Word Events**: PascalCase (e.g., `Authenticating`, `Loading`, `Creating`)
- **Multi-Word Events**: Title Case with spaces (e.g., `'Authentication Success'`, `'Load User Info'`)
- **Event Patterns**:
  - **Async Operations**: `Action`, `Action Success`, `Action Failed`
  - **State Changes**: Descriptive action name
  - **User Actions**: Use verb form (`'Login'`, `'Logout'`, `'Submit Form'`)

#### Method Naming Guidelines

- **Load/Fetch**: `load`, `loadAll`, `loadBy`, `fetch`, `refresh`
- **Create**: `create`, `add`, `insert`
- **Update**: `update`, `patch`, `modify`, `set`
- **Delete**: `delete`, `remove`, `clear`
- **Selection**: `select`, `deselect`, `toggle`
- **Filters**: `filter`, `updateFilters`, `clearFilters`, `setQuery`
- **Reset**: `reset`, `clear`, `initialize`

---

## 4. Angular Component Standards

### 4.1 Component Architecture

Use standalone components with modern Angular patterns and signal-based inputs:

```typescript
import { Component, input, output, signal, computed, OnInit, ChangeDetectionStrategy } from '@angular/core';
import { CommonModule } from '@angular/common';
import { ReactiveFormsModule, FormControl } from '@angular/forms';

@Component({
  selector: 'vp-vendor-typeahead',
  standalone: true,
  imports: [
    CommonModule,
    ReactiveFormsModule,
    // Angular Material modules
  ],
  templateUrl: './vendor-typeahead.component.html',
  styleUrls: ['./vendor-typeahead.component.scss'],
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class VendorTypeaheadComponent implements OnInit {
  // Signal-based inputs (preferred)
  source = input<'vendors' | 'internal-account-vendors'>('vendors');
  accountNumber = input.required<string>();
  placeholder = input<string>('Search vendors...');
  disabled = input<boolean>(false);

  // Signal-based outputs
  vendorChange = output<Vendor>();
  searchChange = output<string>();

  // Internal reactive state
  selectedVendor = signal<Vendor | null>(null);
  loading = signal<boolean>(false);
  filteredVendors = signal<Vendor[]>([]);

  // Computed signals for derived state
  hasSelection = computed(() => this.selectedVendor() !== null);
  isEmpty = computed(() => this.filteredVendors().length === 0);
  searchPlaceholder = computed(() =>
    this.disabled() ? 'Disabled' : this.placeholder()
  );

  // Form controls
  vendorSearchControl = new FormControl<string | null>(null);

  constructor(private vendorService: VendorService) {
    // Effects MUST be in constructor, never in ngOnInit
    effect(() => {
      const accountNum = this.accountNumber();
      if (accountNum) {
        this.loadVendorsForAccount(accountNum);
      }
    });

    // Setup form control reactions
    this.vendorSearchControl.valueChanges.pipe(
      debounceTime(300),
      distinctUntilChanged(),
      takeUntilDestroyed()
    ).subscribe(query => {
      this.searchChange.emit(query || '');
      this.filterVendors(query || '');
    });
  }

  ngOnInit(): void {
    // Initialization logic that doesn't involve effects
    // Effects are NOT allowed here - they must be in constructor
  }

  selectVendor(vendor: Vendor): void {
    this.selectedVendor.set(vendor);
    this.vendorChange.emit(vendor);
  }

  private async loadVendorsForAccount(accountNumber: string): Promise<void> {
    this.loading.set(true);
    try {
      const vendors = await this.vendorService.getVendorsByAccount(
        accountNumber,
        this.source()
      );
      this.filteredVendors.set(vendors);
    } catch (error) {
      console.error('Failed to load vendors:', error);
      this.filteredVendors.set([]);
    } finally {
      this.loading.set(false);
    }
  }

  private filterVendors(query: string): void {
    const vendors = this.filteredVendors();
    if (!query.trim()) {
      return;
    }

    const filtered = vendors.filter(vendor =>
      vendor.name.toLowerCase().includes(query.toLowerCase())
    );
    this.filteredVendors.set(filtered);
  }
}
```

#### Signal Input Benefits

- **Reactivity**: Automatic change detection when inputs change
- **Type Safety**: Full TypeScript type checking and inference
- **Performance**: Better change detection with OnPush strategy
- **Computed Values**: Easy derivation of computed properties from inputs
- **Effect Integration**: Seamless integration with Angular effects

#### Effects Placement Rule

**CRITICAL**: Effects MUST always be placed in the constructor, never in lifecycle methods:

```typescript
export class MyComponent {
  data = input.required<string>();

  constructor() {
    // ✅ CORRECT: Effects in constructor
    effect(() => {
      console.log('Data changed:', this.data());
    });

    // ✅ CORRECT: Complex effects with conditions
    effect(() => {
      const currentData = this.data();
      if (currentData) {
        this.processData(currentData);
      }
    });
  }

  ngOnInit(): void {
    // ❌ FORBIDDEN: Effects in ngOnInit
    // effect(() => { ... }); // This is NOT allowed

    // ✅ ALLOWED: Non-effect initialization
    this.setupFormValidation();
    this.loadInitialData();
  }
}
```

#### Input Types

```typescript
// Required inputs
accountId = input.required<number>();
userEmail = input.required<string>();

// Optional inputs with defaults
pageSize = input<number>(50);
sortDirection = input<'asc' | 'desc'>('asc');

// Optional inputs without defaults
filter = input<string>();
selectedItems = input<Item[]>();

// Transformed inputs
normalizedEmail = input('', {
  transform: (value: string) => value.toLowerCase().trim()
});

// Input aliases (for backward compatibility)
userId = input.required<number>({ alias: 'user-id' });
```

### 4.2 Component Selector Conventions

- **Application prefix**: Use consistent prefixes
  - **Core/Shared Libraries**: `core-` (for components in `libs/core/*` or shared across applications)
  - **Vendor Portal**: `vp-` (for components in `libs/vendor-portal-libs/*`)
  - **Drasi**: `ds-` (for components in `libs/drasi-libs/*`)
  - **Vending Routes**: `vr-` (for components in `libs/vending-routes-libs/*`)
  - **Agora**: `ag-` (for components in `libs/agora-libs/*`)

```typescript
// ✅ Good: Core/Shared components
@Component({
  selector: 'core-loading-spinner',
  // ...
})
// libs/core/ui/src/lib/components/loading-spinner/

@Component({
  selector: 'core-confirmation-dialog',
  // ...
})
// libs/core/ui/src/lib/components/confirmation-dialog/

@Component({
  selector: 'core-data-table',
  // ...
})
// libs/core/ui/src/lib/components/data-table/

// ✅ Good: Application-specific components
@Component({
  selector: 'vp-vendor-typeahead',
  // ...
})
// libs/vendor-portal-libs/shared/src/lib/components/

@Component({
  selector: 'ds-task-card',
  // ...
})
// libs/drasi-libs/shared/src/lib/components/

// ❌ Avoid generic selectors without prefixes
@Component({
  selector: 'typeahead',
  // ...
})

// ❌ Avoid wrong prefixes for shared components
@Component({
  selector: 'vp-loading-spinner', // Should be 'core-' if in core libs
  // ...
})
```

#### Prefix Guidelines

- **Core components** (`core-`): Reusable UI components, utilities, and shared functionality
- **Application components**: Use app-specific prefixes for domain-specific components
- **Consistency**: All components within the same library should use the same prefix
- **Descriptive**: Selector should clearly indicate the component's purpose

### 4.3 Template Patterns

#### Use Angular Material Consistently

```html
<!-- Form controls -->
<mat-form-field appearance="outline">
  <mat-label>Vendor</mat-label>
  <input
    matInput
    [formControl]="vendorSearchControl"
    [matAutocomplete]="vendorAutocomplete"
    data-testid="vendor-search-input"
  />
  <mat-autocomplete #vendorAutocomplete="matAutocomplete">
    <mat-option
      *ngFor="let vendor of filteredVendors$ | async"
      [value]="vendor"
      (onSelectionChange)="setSelectedVendor(vendor)"
      [data-testid]="'vendor-option-' + vendor.id"
    >
      {{ vendor.name }}
    </mat-option>
  </mat-autocomplete>
</mat-form-field>
```

#### Template Structure

Use Angular's modern control flow syntax with preference for `@switch` for state management:

```html
<!-- Preferred: Use @switch for state-based rendering -->
@switch (viewState()) {
  @case ('loading') {
    <div class="loading-container" data-testid="loading-spinner">
      <mat-progress-spinner diameter="40"></mat-progress-spinner>
      <p>Loading data...</p>
    </div>
  }
  @case ('error') {
    <div class="error-container" data-testid="error-message">
      <mat-icon>error</mat-icon>
      <h3>Something went wrong</h3>
      <p>{{ error() }}</p>
      <button mat-raised-button color="primary" (click)="retry()">
        Try Again
      </button>
    </div>
  }
  @case ('empty') {
    <div class="empty-state" data-testid="empty-state">
      <mat-icon>inbox</mat-icon>
      <h3>No items found</h3>
      <p>Try adjusting your search criteria</p>
    </div>
  }
  @case ('success') {
    <div class="content" data-testid="content">
      @for (item of items(); track item.id) {
        <mat-card class="item-card" [data-testid]="'item-' + item.id">
          <mat-card-header>
            <mat-card-title>{{ item.name }}</mat-card-title>
            <mat-card-subtitle>{{ item.description }}</mat-card-subtitle>
          </mat-card-header>
          <mat-card-actions>
            <button mat-button (click)="selectItem(item)">Select</button>
            <button mat-button (click)="editItem(item)">Edit</button>
          </mat-card-actions>
        </mat-card>
      }
      @empty {
        <div class="no-results" data-testid="no-results">
          <p>No items match your criteria</p>
        </div>
      }
    </div>
  }
  @default {
    <div class="unknown-state" data-testid="unknown-state">
      <p>Unknown application state</p>
    </div>
  }
}
```

#### Alternative: Simple Conditional Rendering

For simpler cases, use `@if` with clear conditions:

```html
<!-- Simple loading state -->
@if (loading()) {
  <core-loading-spinner />
}

<!-- Error handling -->
@if (error()) {
  <core-error-message [error]="error()" (retry)="reload()" />
}

<!-- Content with data -->
@if (!loading() && !error() && hasData()) {
  <div class="data-container">
    @for (item of filteredItems(); track item.id) {
      <vp-item-card
        [item]="item"
        [selected]="selectedId() === item.id"
        (itemSelected)="selectItem($event)"
      />
    }
    @empty {
      <div class="no-matches">
        <p>No items match your filters</p>
        <button mat-button (click)="clearFilters()">Clear Filters</button>
      </div>
    }
  </div>
}
```

#### Control Flow Best Practices

1. **Prefer @switch for state management**:
   ```typescript
   // Component
   viewState = computed(() => {
     if (this.loading()) return 'loading';
     if (this.error()) return 'error';
     if (this.items().length === 0) return 'empty';
     return 'success';
   });
   ```

2. **Use track functions for @for loops**:
   ```html
   @for (item of items(); track item.id) {
     <!-- content -->
   }
   
   <!-- For primitive arrays -->
   @for (name of names(); track $index) {
     <p>{{ name }}</p>
   }
   ```

3. **Leverage @empty for better UX**:
   ```html
   @for (product of products(); track product.id) {
     <vp-product-card [product]="product" />
   }
   @empty {
     <div class="empty-products">
       <mat-icon>shopping_cart</mat-icon>
       <h3>No products available</h3>
       <button mat-raised-button (click)="addProduct()">Add Product</button>
     </div>
   }
   ```

4. **Use contextual variables**:
   ```html
   @for (item of items(); track item.id; let idx = $index; let isFirst = $first; let isLast = $last) {
     <div class="item" [class.first]="isFirst" [class.last]="isLast">
       <span class="index">{{ idx + 1 }}</span>
       <span class="name">{{ item.name }}</span>
     </div>
   }
   ```

### 4.4 Change Detection Strategy

Always use `OnPush` change detection:

```typescript
@Component({
  // ...
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class MyComponent {
  // Use signals for reactive state
  data = signal<MyData[]>([]);

  // Use observables for async data
  data$ = this.dataService.getData();

  constructor(private cdr: ChangeDetectorRef) {}

  // Manually trigger change detection when needed
  updateData(newData: MyData[]): void {
    this.data.set(newData);
    // No need to call detectChanges() with signals
  }
}
```

### 4.5 Component Communication

#### Parent to Child Communication

```typescript
// Child component
@Component({
  selector: 'vp-child',
  template: `<div>{{ data().name }}</div>`
})
export class ChildComponent {
  // Use input signals
  data = input.required<MyData>();

  // Traditional @Input for compatibility
  @Input() legacyData!: MyData;
}

// Parent template
<vp-child [data]="parentData()" [legacyData]="legacyData" />
```

#### Child to Parent Communication

Use signal-based outputs with the `output()` function:

```typescript
// Child component
@Component({
  selector: 'vp-child',
  template: `
    <button (click)="handleClick()" [disabled]="loading()">
      {{ buttonText() }}
    </button>
  `
})
export class ChildComponent {
  // Signal-based inputs
  data = input.required<MyData>();
  loading = input<boolean>(false);

  // Signal-based outputs (preferred)
  itemSelected = output<MyData>();
  actionCompleted = output<{ success: boolean; message: string }>();
  statusChanged = output<'idle' | 'processing' | 'complete'>();

  // Computed signals
  buttonText = computed(() =>
    this.loading() ? 'Processing...' : 'Select Item'
  );

  handleClick(): void {
    if (this.loading()) return;

    // Emit the selected item
    this.itemSelected.emit(this.data());

    // Emit additional event data
    this.actionCompleted.emit({
      success: true,
      message: `Selected ${this.data().name}`
    });

    // Update status
    this.statusChanged.emit('complete');
  }
}

// Parent template
<vp-child
  [data]="selectedData()"
  [loading]="isProcessing()"
  (itemSelected)="onItemSelected($event)"
  (actionCompleted)="onActionCompleted($event)"
  (statusChanged)="onStatusChanged($event)"
/>
```

#### Output Types and Patterns

```typescript
export class MyComponent {
  // Simple value outputs
  valueChanged = output<string>();
  itemSelected = output<Item>();

  // Event-like outputs with no data
  saveClicked = output<void>();
  cancelled = output<void>();

  // Complex event data
  formSubmitted = output<{
    data: FormData;
    isValid: boolean;
    timestamp: Date;
  }>();

  // Status/state changes
  loadingStateChanged = output<'idle' | 'loading' | 'success' | 'error'>();

  // Error handling
  errorOccurred = output<{
    error: Error;
    context: string;
    recoverable: boolean;
  }>();

  // Usage examples
  emitSimpleValue(): void {
    this.valueChanged.emit('new value');
  }

  emitVoidEvent(): void {
    this.saveClicked.emit();
  }

  emitComplexData(): void {
    this.formSubmitted.emit({
      data: this.formData,
      isValid: this.form.valid,
      timestamp: new Date()
    });
  }
}
```

#### Parent Component Handling

```typescript
// Parent component
@Component({
  selector: 'vp-parent',
  template: `
    <vp-form-component
      [initialData]="formData()"
      [readonly]="isReadonly()"
      (dataChanged)="handleDataChange($event)"
      (validationChanged)="handleValidationChange($event)"
      (submitted)="handleFormSubmit($event)"
      (cancelled)="handleFormCancel()"
    />

    @if (showConfirmation()) {
      <vp-confirmation-dialog
        [message]="confirmationMessage()"
        (confirmed)="handleConfirmation($event)"
        (dismissed)="hideConfirmation()"
      />
    }
  `
})
export class ParentComponent {
  // Parent state
  formData = signal<FormData>({});
  isReadonly = signal<boolean>(false);
  showConfirmation = signal<boolean>(false);
  confirmationMessage = signal<string>('');

  // Event handlers
  handleDataChange(newData: FormData): void {
    this.formData.set(newData);
  }

  handleValidationChange(isValid: boolean): void {
    console.log('Form validation changed:', isValid);
  }

  handleFormSubmit(event: { data: FormData; isValid: boolean }): void {
    if (event.isValid) {
      this.saveData(event.data);
    } else {
      this.showValidationErrors();
    }
  }

  handleFormCancel(): void {
    if (this.hasUnsavedChanges()) {
      this.confirmationMessage.set('You have unsaved changes. Are you sure?');
      this.showConfirmation.set(true);
    } else {
      this.navigateAway();
    }
  }

  handleConfirmation(confirmed: boolean): void {
    this.showConfirmation.set(false);
    if (confirmed) {
      this.navigateAway();
    }
  }

  hideConfirmation(): void {
    this.showConfirmation.set(false);
  }
}
```

---

## 5. State Management (NGRX)

### 5.1 State Management Strategy

**Preferred Approach**: Use NGRX Signal Store for new development
**Legacy Support**: Classic NGRX Store patterns for existing features during migration

#### When to Use Each Pattern

- **NGRX Signal Store**:
  - ✅ New feature development
  - ✅ Local component state
  - ✅ Feature-specific state management
  - ✅ Better performance and developer experience

- **Classic NGRX Store**:
  - 🔄 Existing features during migration period
  - 🔄 Global application state (until migrated)
  - 🔄 Complex effect chains (until refactored)

### 5.2 NGRX Signal Store Structure (Preferred)

Organize Signal Store by feature with clean boundaries:

```
libs/vendor-portal-libs/shared/src/lib/+state/
├── account/
│   ├── services/
│   │   ├── account.store.ts          # Signal Store
│   │   ├── account-http.service.ts   # HTTP Service
│   │   └── index.ts
│   ├── models/
│   │   ├── account.model.ts
│   │   ├── account-filters.model.ts
│   │   └── index.ts
│   ├── features/                     # Custom store features
│   │   ├── with-account-filters.ts
│   │   ├── with-account-selection.ts
│   │   └── index.ts
│   └── index.ts
├── features/                         # Shared store features
│   ├── with-request-status.ts
│   ├── with-pagination.ts
│   └── index.ts
└── index.ts
```

#### Signal Store Implementation

```typescript
// libs/vendor-portal-libs/shared/src/lib/+state/account/services/account.store.ts
import { computed, inject } from '@angular/core';
import { patchState, signalStore, withComputed, withMethods, withState } from '@ngrx/signals';
import { withEntities, addEntity, updateEntity, removeEntity } from '@ngrx/signals/entities';
import { withRequestStatus } from '../../features';
import { Account, AccountFilters } from '../models';
import { AccountHttpService } from './account-http.service';

type AccountState = {
  selectedAccountId: number | null;
  filters: AccountFilters;
};

const initialState: AccountState = {
  selectedAccountId: null,
  filters: {}
};

export const AccountStore = signalStore(
  { providedIn: 'root' },
  withState(initialState),
  withEntities<Account>(),
  withRequestStatus(),
  withComputed(({ entities, selectedAccountId, filters, requestStatus }) => ({
    selectedAccount: computed(() => {
      const id = selectedAccountId();
      return id ? entities()[id] : null;
    }),
    filteredAccounts: computed(() => {
      const allAccounts = Object.values(entities());
      const currentFilters = filters();

      return allAccounts.filter(account => {
        if (currentFilters.vendorId && account.vendorId !== currentFilters.vendorId) {
          return false;
        }
        if (currentFilters.accountNumber && !account.accountNumber.includes(currentFilters.accountNumber)) {
          return false;
        }
        return true;
      });
    }),
    hasActiveFilters: computed(() => Object.keys(filters()).length > 0),
    accountCount: computed(() => Object.keys(entities()).length),
    isEmpty: computed(() => Object.keys(entities()).length === 0 && requestStatus() === 'fulfilled')
  })),
  withMethods((store) => {
    const accountHttpService = inject(AccountHttpService);

    return {
      // Loading methods
      async loadAccounts(): Promise<void> {
        patchState(store, { requestStatus: 'pending' });

        try {
          const accounts = await accountHttpService.getAccounts().toPromise();
          patchState(store, (state) => ({
            ...addEntity(accounts, state),
            requestStatus: 'fulfilled'
          }));
        } catch (error) {
          patchState(store, {
            requestStatus: { error: error instanceof Error ? error.message : 'Failed to load accounts' }
          });
        }
      },

      // Selection methods
      selectAccount(accountId: number | null): void {
        patchState(store, { selectedAccountId: accountId });
      },

      // Filter methods
      updateFilters(filters: Partial<AccountFilters>): void {
        patchState(store, (state) => ({
          filters: { ...state.filters, ...filters }
        }));
      },

      clearFilters(): void {
        patchState(store, { filters: {} });
      },

      // CRUD methods
      async createAccount(accountData: Omit<Account, 'id'>): Promise<void> {
        patchState(store, { requestStatus: 'pending' });

        try {
          const newAccount = await accountHttpService.createAccount(accountData).toPromise();
          patchState(store, (state) => ({
            ...addEntity(newAccount, state),
            requestStatus: 'fulfilled',
            selectedAccountId: newAccount.id
          }));
        } catch (error) {
          patchState(store, {
            requestStatus: { error: error instanceof Error ? error.message : 'Failed to create account' }
          });
        }
      },

      // Reset methods
      resetStore(): void {
        patchState(store, () => ({
          ...initialState,
          entities: {},
          ids: [],
          requestStatus: 'idle'
        }));
      }
    };
  })
);
```

### 5.3 Classic NGRX Store Structure (Legacy Support)

**Note**: Use only for existing features during migration. New features should use Signal Store.

```
libs/vendor-portal-libs/shared/src/lib/+state/
├── legacy-account/                   # Classic NGRX pattern
│   ├── actions/
│   │   ├── account.load.actions.ts
│   │   ├── account.upsert.actions.ts
│   │   ├── account.delete.actions.ts
│   │   └── index.ts
│   ├── effects/
│   │   └── account.effects.ts
│   ├── models/
│   │   ├── account.model.ts
│   │   └── index.ts
│   ├── reducers/
│   │   └── account.reducer.ts
│   ├── selectors/
│   │   └── account.selectors.ts
│   └── index.ts
└── index.ts
```

#### Classic Action Patterns (Legacy)

```typescript
// account.load.actions.ts
import { createAction, props } from '@ngrx/store';
import { Account } from '../models';

export const loadAccounts = createAction('[Account] Load Accounts');

export const loadAccountsSuccess = createAction(
  '[Account] Load Accounts Success',
  props<{ accounts: Account[] }>()
);

export const loadAccountsFailure = createAction(
  '[Account] Load Accounts Failure',
  props<{ error: string }>()
);
```

#### Classic Reducer Patterns (Legacy)

```typescript
import { createReducer, on } from '@ngrx/store';
import { EntityState, EntityAdapter, createEntityAdapter } from '@ngrx/entity';
import { Account } from '../models';
import * as AccountActions from '../actions';

export interface AccountState extends EntityState<Account> {
  loading: boolean;
  error: string | null;
  selectedAccountId: number | null;
  filters: AccountFilters;
}

export const accountAdapter: EntityAdapter<Account> = createEntityAdapter<Account>();

export const initialState: AccountState = accountAdapter.getInitialState({
  loading: false,
  error: null,
  selectedAccountId: null,
  filters: {}
});

export const accountReducer = createReducer(
  initialState,
  on(AccountActions.loadAccounts, (state) => ({
    ...state,
    loading: true,
    error: null
  })),
  on(AccountActions.loadAccountsSuccess, (state, { accounts }) =>
    accountAdapter.setAll(accounts, {
      ...state,
      loading: false,
      error: null
    })
  ),
  on(AccountActions.loadAccountsFailure, (state, { error }) => ({
    ...state,
    loading: false,
    error
  }))
);
```

### 5.4 Migration Strategy

#### Phase 1: New Development
- All new features use NGRX Signal Store
- No new classic NGRX store features

#### Phase 2: Gradual Migration
- Migrate isolated features to Signal Store
- Maintain classic NGRX for complex interdependent features

#### Phase 3: Complete Migration
- All features use Signal Store
- Remove classic NGRX infrastructure

#### Migration Checklist

```typescript
// Before (Classic NGRX)
export class MyComponent {
  accounts$ = this.store.select(selectAllAccounts);
  loading$ = this.store.select(selectAccountsLoading);

  constructor(private store: Store) {}

  loadAccounts(): void {
    this.store.dispatch(loadAccounts());
  }
}

// After (Signal Store)
export class MyComponent {
  readonly store = inject(AccountStore);

  constructor() {
    // Effects in constructor only
    effect(() => {
      if (this.shouldLoadAccounts()) {
        this.store.loadAccounts();
      }
    });
  }
}
```

---

## 6. TypeScript Standards

### 6.1 Type Definitions

#### Interface vs Type Usage

```typescript
// ✅ Use interfaces for object shapes that might be extended
export interface Account {
  id: number;
  name: string;
  accountNumber: string;
  address?: Address;
  vendorId?: number;
}

// ✅ Use types for unions, primitives, and computed types
export type AccountStatus = 'active' | 'inactive' | 'suspended';
export type AccountFilters = Partial<Pick<Account, 'vendorId' | 'accountNumber'>>;
```

### 6.2 Strict TypeScript Configuration

Ensure strict mode is enabled in `tsconfig.json`:

```json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "noImplicitReturns": true,
    "noImplicitThis": true,
    "noImplicitOverride": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noPropertyAccessFromIndexSignature": true
  }
}
```

---

## 7. Testing Standards

### 7.1 Class-Based Testing with Jest

**Testing Philosophy**: Use class-based testing approach without fixtures. Components, Services, and Directives are added to the `providers` array in TestBed configuration.

#### 7.1.1 Test File Organization and Setup

```typescript
// account.service.spec.ts
import { TestBed } from '@angular/core/testing';
import { provideAutoSpy, Spy } from 'jest-auto-spies';
import { SubscriberSpy, subscribeSpyTo } from '@hirez_io/observer-spy';
import { MockStore, provideMockStore } from '@ngrx/store/testing';
import { signal, InputSignal } from '@angular/core';
import { AccountService } from './account.service';
import { AccountHttpService } from './account-http.service';

describe('Service: AccountService', () => {
  let service: AccountService;
  let accountHttpServiceSpy: Spy<AccountHttpService>;
  let storeSpy: MockStore;
  let observerSpy: SubscriberSpy<any> | undefined;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        AccountService, // Class under test in providers array
        provideAutoSpy(AccountHttpService, {
          observablePropsToSpyOn: ['accounts$', 'loading$'],
          methodsToSpyOn: ['getAccounts', 'createAccount', 'updateAccount']
        }),
        provideMockStore(), // For NGRX Store dependencies
      ],
    }).compileComponents();

    service = TestBed.inject(AccountService);
    accountHttpServiceSpy = TestBed.inject(AccountHttpService) as Spy<AccountHttpService>;
    storeSpy = TestBed.inject(MockStore);

    // CRITICAL: Mock dispatch to prevent test failures
    const dispatchSpy = jest.spyOn(storeSpy, 'dispatch').mockImplementation(() => {});

    observerSpy = undefined;
  });

  afterEach(() => {
    observerSpy?.unsubscribe();
  });

  it('should be truthy', () => {
    expect(service).toBeTruthy();
  });

  describe('loadAccounts', () => {
    it('should dispatch load accounts action', () => {
      // GIVEN
      const dispatchSpy = jest.spyOn(storeSpy, 'dispatch');

      // WHEN
      service.loadAccounts();

      // THEN
      expect(dispatchSpy).toHaveBeenCalledWith(
        expect.objectContaining({ type: '[Account] Load Accounts' })
      );
    });
  });

  describe('filteredAccounts$', () => {
    it('should filter accounts based on current filters', () => {
      // GIVEN
      const mockAccounts = [
        createFakeAccount({ id: 1, name: 'Test Account 1', vendorId: 100 }),
        createFakeAccount({ id: 2, name: 'Test Account 2', vendorId: 200 })
      ];
      accountHttpServiceSpy.accounts$.nextWith(mockAccounts);
      service.updateFilters({ vendorId: 100 });

      // WHEN
      observerSpy = subscribeSpyTo(service.filteredAccounts$);
      const result = observerSpy.getLastValue();

      // THEN
      expect(result).toHaveLength(1);
      expect(result[0].vendorId).toBe(100);
    });

    it('should handle service errors gracefully', () => {
      // GIVEN
      const errorMessage = 'Network connection failed';
      accountHttpServiceSpy.accounts$.throwWith(new Error(errorMessage));

      // WHEN
      observerSpy = subscribeSpyTo(service.filteredAccounts$);

      // THEN
      expect(observerSpy.receivedError()).toBe(true);
      expect(observerSpy.getError().message).toBe(errorMessage);
    });
  });

  describe('loadAccounts', () => {
    it('should handle HTTP errors and dispatch failure action', () => {
      // GIVEN
      const errorResponse = new Error('HTTP 500: Internal Server Error');
      accountHttpServiceSpy.getAccounts.throwWith(errorResponse);

      // WHEN
      service.loadAccounts();

      // THEN
      expect(dispatchSpy).toHaveBeenCalledWith(
        expect.objectContaining({
          type: '[Account] Load Accounts Failure',
          error: errorResponse.message
        })
      );
    });
  });
});
```

#### 7.1.2 Component Testing Patterns

```typescript
// vendor-typeahead.component.spec.ts
import { TestBed } from '@angular/core/testing';
import { provideAutoSpy, Spy } from 'jest-auto-spies';
import { SubscriberSpy, subscribeSpyTo } from '@hirez_io/observer-spy';
import { signal, InputSignal } from '@angular/core';
import { VendorTypeaheadComponent } from './vendor-typeahead.component';
import { VendorService } from '../../services';
import { Vendor } from '../../models';

describe('Component: VendorTypeaheadComponent', () => {
  let component: VendorTypeaheadComponent;
  let vendorServiceSpy: Spy<VendorService>;
  let observerSpy: SubscriberSpy<any> | undefined;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        VendorTypeaheadComponent, // Component in providers, not declarations
        provideAutoSpy(VendorService, {
          observablePropsToSpyOn: ['vendors$', 'loading$'],
          methodsToSpyOn: ['searchVendors', 'selectVendor']
        }),
      ],
    }).compileComponents();

    component = TestBed.inject(VendorTypeaheadComponent);
    vendorServiceSpy = TestBed.inject(VendorService) as Spy<VendorService>;
    observerSpy = undefined;
  });

  afterEach(() => {
    observerSpy?.unsubscribe();
  });

  it('should be truthy', () => {
    expect(component).toBeTruthy();
  });

  describe('accountNumber input signal', () => {
    it('should trigger vendor loading when account number changes', () => {
      // GIVEN
      const mockAccountNumber = 'ACC123';
      const mockInputSignal = jest.fn().mockReturnValue(mockAccountNumber) as unknown as InputSignal<string>;
      component.accountNumber = mockInputSignal;

      // WHEN
      component.ngOnInit();

      // THEN
      expect(vendorServiceSpy.searchVendors).toHaveBeenCalledWith(mockAccountNumber);
    });
  });

  describe('source input signal', () => {
    it('should use correct source for vendor search', () => {
      // GIVEN
      const mockSource = 'internal-account-vendors';
      const mockInputSignal = jest.fn().mockReturnValue(mockSource) as unknown as InputSignal<string>;
      component.source = mockInputSignal;

      // WHEN
      component.searchVendors('test');

      // THEN
      expect(vendorServiceSpy.searchVendors).toHaveBeenCalledWith('test', mockSource);
    });
  });

  describe('readonly computed signals', () => {
    it('should calculate hasSelection correctly', () => {
      // GIVEN
      const mockVendor = createFakeVendor({ id: 1, name: 'Test Vendor' });
      Object.defineProperty(component, 'selectedVendor', {
        value: signal(mockVendor),
        writable: false,
        configurable: true
      });

      // WHEN
      const result = component.hasSelection();

      // THEN
      expect(result).toBe(true);
    });
  });

  describe('selectVendor', () => {
    it('should emit vendor selection and update internal state', () => {
      // GIVEN
      const mockVendor = createFakeVendor({ id: 1, name: 'Test Vendor' });
      const emitSpy = jest.spyOn(component.vendorChange, 'emit').mockImplementation(() => ({}));;

      // WHEN
      component.selectVendor(mockVendor);

      // THEN
      expect(component.selectedVendor()).toBe(mockVendor);
      expect(emitSpy).toHaveBeenCalledWith(mockVendor);
    });
  });
});
```

#### 7.1.3 Signal Store Testing Patterns

```typescript
// account.store.spec.ts
import { TestBed } from '@angular/core/testing';
import { provideAutoSpy, Spy } from 'jest-auto-spies';
import { SubscriberSpy, subscribeSpyTo } from '@hirez_io/observer-spy';
import { AccountStore } from './account.store';
import { AccountHttpService } from './account-http.service';

describe('Store: AccountStore', () => {
  let store: AccountStore;
  let accountHttpServiceSpy: Spy<AccountHttpService>;
  let observerSpy: SubscriberSpy<any> | undefined;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        AccountStore,
        provideAutoSpy(AccountHttpService, {
          methodsToSpyOn: ['getAccounts', 'createAccount', 'updateAccount', 'deleteAccount']
        }),
      ],
    }).compileComponents();

    store = TestBed.inject(AccountStore);
    accountHttpServiceSpy = TestBed.inject(AccountHttpService) as Spy<AccountHttpService>;
    observerSpy = undefined;
  });

  afterEach(() => {
    observerSpy?.unsubscribe();
  });

  it('should be truthy', () => {
    expect(store).toBeTruthy();
  });

  describe('loadAccounts', () => {
    it('should load accounts and update state on success', async () => {
      // GIVEN
      const mockAccounts = [
        createFakeAccount({ id: 1, name: 'Account 1' }),
        createFakeAccount({ id: 2, name: 'Account 2' })
      ];
      accountHttpServiceSpy.getAccounts.mockReturnValue(of(mockAccounts));

      // WHEN
      await store.loadAccounts();

      // THEN
      expect(store.isPending()).toBe(false);
      expect(store.isFulfilled()).toBe(true);
      expect(store.entities()).toEqual(expect.objectContaining({
        1: mockAccounts[0],
        2: mockAccounts[1]
      }));
    });

    it('should handle errors and update error state', async () => {
      // GIVEN
      const errorMessage = 'Failed to load accounts';
      accountHttpServiceSpy.getAccounts.mockReturnValue(throwError(() => new Error(errorMessage)));

      // WHEN
      await store.loadAccounts();

      // THEN
      expect(store.isPending()).toBe(false);
      expect(store.isError()).toBe(true);
      expect(store.error()).toBe(errorMessage);
    });
  });

  describe('selectAccount', () => {
    it('should update selected account ID', () => {
      // GIVEN
      const accountId = 123;

      // WHEN
      store.selectAccount(accountId);

      // THEN
      expect(store.selectedAccountId()).toBe(accountId);
    });
  });

  describe('computed signals', () => {
    it('should calculate filteredAccounts based on filters', () => {
      // GIVEN
      const mockAccounts = [
        createFakeAccount({ id: 1, vendorId: 100 }),
        createFakeAccount({ id: 2, vendorId: 200 })
      ];
      // Setup initial state with accounts
      store.loadAccounts();
      accountHttpServiceSpy.getAccounts.mockReturnValue(of(mockAccounts));

      // WHEN
      store.updateFilters({ vendorId: 100 });

      // THEN
      expect(store.filteredAccounts()).toHaveLength(1);
      expect(store.filteredAccounts()[0].vendorId).toBe(100);
    });
  });
});
```

#### 7.1.4 Testing Rules and Patterns

##### 7.1.4.1 Setup Rules

1. **No Fixtures**: Never use `ComponentFixture` - components go in `providers` array
2. **Class-Based**: Add class under test to `providers` array
3. **Spy Dependencies**: All injected services must have spies created
4. **Observable Props**: Add observable properties to `observablePropsToSpyOn`
5. **Method Spies**: Add called methods to `methodsToSpyOn`

##### 7.1.4.2 Signal Mocking Patterns

```typescript
// Input signals (writable)
const mockInputSignal = jest.fn().mockReturnValue(mockValue) as unknown as InputSignal<Type>;
component.inputProperty = mockInputSignal;

// Readonly signals
Object.defineProperty(component, 'readonlySignal', {
  value: signal(mockValue),
  writable: false,
  configurable: true
});

// Output signals
const emitSpy = jest.spyOn(component.outputSignal, 'emit');
expect(emitSpy).toHaveBeenCalledWith(expectedValue);
```

##### 7.1.4.3 Jest Auto Spy Error Mocking

Use Jest Auto Spy's `throwWith` method to mock error scenarios:

```typescript
// Mock observable errors
accountHttpServiceSpy.accounts$.throwWith(new Error('Network timeout'));
accountHttpServiceSpy.loading$.throwWith(new Error('Service unavailable'));

// Mock method errors
accountHttpServiceSpy.getAccounts.throwWith(new Error('HTTP 500: Internal Server Error'));
accountHttpServiceSpy.createAccount.throwWith(new Error('Validation failed'));

// Mock with specific error types
const httpError = new HttpErrorResponse({
  error: { message: 'Bad Request' },
  status: 400,
  statusText: 'Bad Request'
});
accountHttpServiceSpy.updateAccount.throwWith(httpError);

// Testing error handling in observables
it('should handle observable errors', () => {
  // GIVEN
  const errorMessage = 'Service connection failed';
  vendorServiceSpy.vendors$.throwWith(new Error(errorMessage));

  // WHEN
  observerSpy = subscribeSpyTo(component.vendorsList$);

  // THEN
  expect(observerSpy.receivedError()).toBe(true);
  expect(observerSpy.getError().message).toBe(errorMessage);
});

// Testing error handling in async methods
it('should handle method errors and show error state', async () => {
  // GIVEN
  const error = new Error('Failed to save account');
  accountHttpServiceSpy.createAccount.throwWith(error);

  // WHEN
  await component.saveAccount();

  // THEN
  expect(component.errorMessage()).toBe(error.message);
  expect(component.isSaving()).toBe(false);
});

// Mock different error types for comprehensive testing
it('should handle different HTTP error codes', () => {
  // GIVEN - 401 Unauthorized
  const unauthorizedError = new HttpErrorResponse({ status: 401 });
  accountHttpServiceSpy.getAccounts.throwWith(unauthorizedError);

  // WHEN
  service.loadAccounts();

  // THEN
  expect(service.errorType()).toBe('unauthorized');
});
```

##### 7.1.4.4 NGRX Store Mocking

```typescript
// Always use MockStore for NGRX Store dependencies
beforeEach(() => {
  TestBed.configureTestingModule({
    providers: [
      ServiceUnderTest,
      provideMockStore(), // Required for Store dependencies
      // ... other providers
    ],
  });

  storeSpy = TestBed.inject(MockStore);

  // CRITICAL: Mock dispatch to prevent test failures (3/4 tests fail without this)
  const dispatchSpy = jest.spyOn(storeSpy, 'dispatch').mockImplementation(() => {});
});

// Testing store dispatches
const dispatchSpy = jest.spyOn(storeSpy, 'dispatch').mockImplementation(() => {});
expect(dispatchSpy).toHaveBeenCalledWith(expectedAction);

// Alternative: If you need to test specific dispatch behavior
const dispatchSpy = jest.spyOn(storeSpy, 'dispatch').mockImplementation((action) => {
  console.log('Dispatched action:', action);
  return action; // Return the action if needed
});
```

##### 7.1.4.5 Test Structure

```typescript
describe('ClassName', () => {
  // Setup variables

  beforeEach(() => {
    // TestBed configuration
  });

  afterEach(() => {
    // Cleanup observerSpy
  });

  it('should be truthy', () => {
    // Basic existence test
  });

  describe('methodName', () => {
    it('should do something specific', () => {
      // GIVEN
      // Test setup

      // WHEN
      // Execute the method

      // THEN
      // Verify expectations
    });
  });
});
```

##### 7.1.4.6 Comments and Documentation

- **Only Cucumber Comments**: Use `// GIVEN`, `// WHEN`, `// THEN` for test structure
- **No Commentary**: Omit explanatory comments - code should be self-documenting
- **Minimal Output**: Provide only the test code, no additional explanations

##### 7.1.4.7 Fake Data Helpers

```typescript
// Create helper functions for generating test data
function createFakeAccount(overrides: Partial<Account> = {}): Account {
  return {
    id: 1,
    name: 'Test Account',
    accountNumber: 'ACC123',
    vendorId: 100,
    ...overrides
  };
}

function createFakeVendor(overrides: Partial<Vendor> = {}): Vendor {
  return {
    id: 1,
    name: 'Test Vendor',
    code: 'VEN123',
    ...overrides
  };
}
```

---

## 8. E2E Testing with Playwright & Page Object Model

### 8.1 Project Structure and Philosophy

Our E2E testing strategy follows a three-tier approach: **Smoke Tests** for quick health checks, **Flow Tests** for complete user journeys, and **API Tests** for backend verification. This structure provides fast feedback while ensuring comprehensive coverage of critical user paths.

```
e2e/
├── src/
│   ├── specs/
│   │   ├── smoke/          # Quick "is it up?" checks
│   │   ├── flows/          # Multi-page user journeys
│   │   └── api/            # API-only tests
│   ├── pages/              # Page objects for reuse
│   ├── fixtures/           # Shared fixtures like auth
│   └── utils/              # Helper functions
├── playwright.config.ts    # Central configuration
└── package.json
```

### 8.2 Configuration Standards

```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

const BASE_URL = process.env.BASE_URL || 'http://localhost:4200';
const API_URL = process.env.API_URL || 'http://localhost:3000';
const E2E_TAG = process.env.E2E_TAG; // e.g., "@smoke"

export default defineConfig({
  testDir: './src',
  timeout: 120_000,
  expect: { timeout: 10_000 },
  reporter: [
    ['list'],
    ['html', { outputFolder: 'playwright-report', open: 'never' }]
  ],
  use: {
    baseURL: BASE_URL,
    trace: 'retain-on-failure',
    video: 'retain-on-failure',
    screenshot: 'only-on-failure',
    extraHTTPHeaders: { 'x-api-base': API_URL },
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox', use: { ...devices['Desktop Firefox'] } },
    { name: 'webkit', use: { ...devices['Desktop Safari'] } },
    { name: 'api', testDir: './src/api', use: { baseURL: API_URL } },
  ],
  grep: E2E_TAG ? new RegExp(E2E_TAG) : undefined,
});
```

### 8.3 Fixtures for Reusable Setup

Fixtures provide clean dependency injection and setup helpers for tests. Use them for authentication, test data, and shared configurations.

#### Authentication Fixture

```typescript
// src/fixtures/auth.ts
import { test as base } from '@playwright/test';

type AuthFixtures = {
  loginAs: (email: string, password: string) => Promise<void>;
};

export const test = base.extend<AuthFixtures>({
  loginAs: async ({ page }, use) => {
    await use(async (email: string, password: string) => {
      await page.goto('/');
      await page.getByRole('textbox', { name: 'Email address' }).fill(email);
      await page.getByRole('textbox', { name: 'Password' }).fill(password);
      await page.getByRole('button', { name: 'Sign in' }).click();
      await page.waitForURL(/dashboard/);
    });
  },
});
```

#### Test Data Fixture

```typescript
// src/fixtures/test-data.ts
import { test as base } from '@playwright/test';

type TestDataFixtures = {
  createAccount: () => Promise<{ id: number; name: string }>;
  cleanupAccount: (id: number) => Promise<void>;
};

export const test = base.extend<TestDataFixtures>({
  createAccount: async ({ request }, use) => {
    await use(async () => {
      const response = await request.post('/api/accounts', {
        data: {
          name: `Test Account ${Date.now()}`,
          accountNumber: `ACC${Date.now()}`,
        }
      });
      return await response.json();
    });
  },

  cleanupAccount: async ({ request }, use) => {
    await use(async (id: number) => {
      await request.delete(`/api/accounts/${id}`);
    });
  },
});
```

### 8.4 Page Object Model (POM) Standards

#### Core POM Principles

1. **Role-based locators**: Use `getByRole()` with accessible names
2. **Private selectors**: Keep locators internal to the page object
3. **Task-oriented methods**: Describe what the user accomplishes
4. **Return page objects**: Chain navigation for readable flows
5. **No assertions in POMs**: Keep expectations in tests

#### Base Page Pattern

```typescript
// src/pages/base-page.ts
import { Page, Locator, expect } from '@playwright/test';

export abstract class BasePage {
  constructor(protected page: Page) {}

  async waitForAngularToSettle(): Promise<void> {
    await this.page.waitForFunction(() => {
      const testabilities = (window as any).getAllAngularTestabilities?.();
      return !testabilities || testabilities.every((t: any) => t.isStable());
    });
  }

  async goto(path: string): Promise<void> {
    await this.page.goto(path);
    await this.waitForAngularToSettle();
  }
}
```

#### Feature Page Implementation

```typescript
// src/pages/accounts.page.ts
import { Page, Locator, expect } from '@playwright/test';
import { BasePage } from './base-page';

export class AccountsPage extends BasePage {
  private readonly newAccountButton: Locator;
  private readonly nameInput: Locator;
  private readonly accountNumberInput: Locator;
  private readonly saveButton: Locator;
  private readonly accountsTable: Locator;

  constructor(page: Page) {
    super(page);
    this.newAccountButton = page.getByRole('button', { name: 'New Account' });
    this.nameInput = page.getByRole('textbox', { name: 'Account Name' });
    this.accountNumberInput = page.getByRole('textbox', { name: 'Account Number' });
    this.saveButton = page.getByRole('button', { name: 'Save' });
    this.accountsTable = page.getByRole('table', { name: 'Accounts' });
  }

  async navigate(): Promise<void> {
    await this.page.getByRole('link', { name: 'Accounts' }).click();
    await expect(this.page).toHaveURL(/\/accounts/);
    await this.waitForAngularToSettle();
  }

  async createAccount(name: string, accountNumber: string): Promise<void> {
    await this.newAccountButton.click();
    await this.nameInput.fill(name);
    await this.accountNumberInput.fill(accountNumber);
    await this.saveButton.click();
    await this.waitForAngularToSettle();
  }

  async searchAccount(query: string): Promise<void> {
    const searchInput = this.page.getByRole('searchbox', { name: 'Search accounts' });
    await searchInput.fill(query);
    await this.page.keyboard.press('Enter');
    await this.waitForAngularToSettle();
  }

  getAccountRow(accountName: string): Locator {
    return this.accountsTable.getByRole('row', { name: new RegExp(accountName) });
  }
}
```

### 8.5 Test Categories and Patterns

#### 8.5.1 Smoke Tests - Quick Health Checks

Smoke tests verify basic functionality and critical UI rendering. Keep them under 10 seconds each.

```typescript
// src/specs/smoke/accounts.spec.ts
import { test, expect } from '@playwright/test';

test.describe('@smoke Accounts page', () => {
  test('loads and shows accounts table', async ({ page }) => {
    await page.goto('/accounts');
    await expect(page.getByRole('heading', { name: 'Accounts' })).toBeVisible();
    await expect(page.getByRole('table', { name: 'Accounts' })).toBeVisible();
    await expect(page.getByRole('button', { name: 'New Account' })).toBeVisible();
  });

  test('navigation menu renders correctly', async ({ page }) => {
    await page.goto('/');
    await expect(page.getByRole('link', { name: 'Brand' })).toBeVisible();
    await expect(page.getByRole('navigation')).toBeVisible();
    await expect(page.getByRole('link', { name: 'Accounts' })).toBeVisible();
  });
});
```

#### 8.5.2 Flow Tests - Complete User Journeys

Flow tests cover multi-step processes that prove real user value. Use Arrange-Act-Assert pattern.

```typescript
// src/specs/flows/account-management.spec.ts
import { expect } from '@playwright/test';
import { test } from '../../fixtures/auth';
import { AccountsPage } from '../../pages/accounts.page';

const USER = process.env.E2E_USER!;
const PASS = process.env.E2E_PASS!;

test.describe('Account Management Flow', () => {
  test('create → view → edit account lifecycle', async ({ page, loginAs }) => {
    // Arrange: Login and setup unique data
    const accountName = `Test Account ${Date.now()}`;
    const accountNumber = `ACC${Date.now()}`;
    await loginAs(USER, PASS);

    const accountsPage = new AccountsPage(page);

    // Act: Navigate and create account
    await accountsPage.navigate();
    await accountsPage.createAccount(accountName, accountNumber);

    // Assert: Account created successfully
    await expect(page).toHaveURL(/\/accounts\/\d+$/);
    await expect(page.getByRole('heading', { name: accountName })).toBeVisible();

    // Act: Edit account name
    await page.getByRole('button', { name: 'Edit' }).click();
    const updatedName = accountName + ' Updated';
    await page.getByRole('textbox', { name: 'Account Name' }).fill(updatedName);
    await page.getByRole('button', { name: 'Save' }).click();

    // Assert: Changes persisted
    await expect(page.getByRole('heading', { name: updatedName })).toBeVisible();

    // Act: Return to accounts list and verify
    await accountsPage.navigate();
    await accountsPage.searchAccount(updatedName);

    // Assert: Account appears in search results
    await expect(accountsPage.getAccountRow(updatedName)).toBeVisible();
  });

  test('account filtering and search', async ({ page, loginAs }) => {
    // Arrange
    await loginAs(USER, PASS);
    const accountsPage = new AccountsPage(page);
    await accountsPage.navigate();

    // Act: Apply vendor filter
    await page.getByRole('combobox', { name: 'Filter by Vendor' }).click();
    await page.getByRole('option', { name: 'Test Vendor' }).click();

    // Assert: Results filtered
    await expect(page.getByText('Showing filtered results')).toBeVisible();

    // Act: Search within filtered results
    await accountsPage.searchAccount('Account 123');

    // Assert: Search applied to filtered results
    const results = page.getByRole('table').getByRole('row');
    await expect(results).toHaveCount(2); // Header + 1 data row
  });
});
```

#### 8.5.3 API Tests - Backend Health Checks

API tests verify service contracts and health without browser overhead.

```typescript
// src/specs/api/accounts.spec.ts
import { test, expect } from '@playwright/test';

test.describe('@api Account API', () => {
  test('health endpoint returns 200', async ({ request }) => {
    const response = await request.get('/api/health');
    expect(response.status()).toBe(200);
  });

  test('accounts list has required structure', async ({ request }) => {
    const response = await request.get('/api/accounts');
    const accounts = await response.json();

    expect(Array.isArray(accounts)).toBeTruthy();
    if (accounts.length > 0) {
      expect(accounts[0]).toHaveProperty('id');
      expect(accounts[0]).toHaveProperty('name');
      expect(accounts[0]).toHaveProperty('accountNumber');
    }
  });

  test('create account via API', async ({ request }) => {
    const accountData = {
      name: `API Test Account ${Date.now()}`,
      accountNumber: `API${Date.now()}`,
    };

    const response = await request.post('/api/accounts', {
      data: accountData
    });

    expect(response.status()).toBe(201);
    const createdAccount = await response.json();
    expect(createdAccount.name).toBe(accountData.name);
    expect(createdAccount.accountNumber).toBe(accountData.accountNumber);
  });
});
```

### 8.6 Locator Strategy and Best Practices

#### Preferred Locator Hierarchy

1. **Role-based with name**: `getByRole('button', { name: 'Save' })`
2. **Label**: `getByLabel('Email address')`
3. **Placeholder**: `getByPlaceholder('Enter account name')`
4. **Test ID**: `getByTestId('account-form')` (as fallback)
5. **CSS/XPath**: Only when absolutely necessary

```typescript
// ✅ Good: Role-based locators
await page.getByRole('button', { name: 'Create Account' }).click();
await page.getByRole('textbox', { name: 'Account Name' }).fill('Test');
await page.getByRole('combobox', { name: 'Select Vendor' }).selectOption('Vendor 1');

// ✅ Good: Labels and placeholders
await page.getByLabel('Email address').fill('user@example.com');
await page.getByPlaceholder('Search accounts...').fill('Test Account');

// ⚠️ Acceptable: Test IDs for complex components
await page.getByTestId('account-data-grid').getByRole('row').first().click();

// ❌ Avoid: Fragile CSS selectors
await page.locator('.btn.btn-primary').click(); // Breaks with styling changes
await page.locator('div:nth-child(3) > button').click(); // Breaks with layout changes
```

### 8.7 Running Tests

#### Environment Setup

```powershell
# Set environment variables
$env:BASE_URL = 'http://localhost:4200'
$env:API_URL = 'http://localhost:3000'
$env:E2E_USER = 'test@example.com'
$env:E2E_PASS = 'password123'

# Install dependencies
npm ci
npx playwright install --with-deps

# Run all tests
npm test

# Run only smoke tests
$env:E2E_TAG = '@smoke'
npm test

# Run specific test file
npx playwright test src/specs/flows/account-management.spec.ts

# Run with UI mode
npx playwright test --ui
```

#### CI/CD Integration

```yaml
# .github/workflows/e2e.yml
name: E2E Tests
on:
  pull_request:
  push:
    branches: [main]

jobs:
  e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npm test
        env:
          BASE_URL: ${{ secrets.BASE_URL }}
          API_URL: ${{ secrets.API_URL }}
          E2E_USER: ${{ secrets.E2E_USER }}
          E2E_PASS: ${{ secrets.E2E_PASS }}
          E2E_TAG: '@smoke'
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-artifacts
          path: |
            playwright-report
            test-results
```

### 8.8 Debugging and Troubleshooting

#### Debug Tools

```typescript
// Pause test execution for interactive debugging
test('debug example', async ({ page }) => {
  await page.goto('/accounts');
  await page.pause(); // Opens Playwright Inspector
});

// Take screenshots for visual debugging
await page.screenshot({ path: 'debug-screenshot.png' });

// Console logging
page.on('console', msg => console.log('PAGE LOG:', msg.text()));
```

#### Common Issues and Solutions

```typescript
// ❌ Flaky waits
await page.waitForTimeout(5000); // Unreliable

// ✅ Wait for specific conditions
await expect(page.getByRole('button', { name: 'Save' })).toBeVisible();
await page.waitForLoadState('networkidle');

// ❌ Race conditions
await page.click('button');
await page.fill('input', 'value'); // May execute before modal opens

// ✅ Wait for elements to be ready
await page.getByRole('button', { name: 'Open Modal' }).click();
await expect(page.getByRole('dialog')).toBeVisible();
await page.getByRole('textbox', { name: 'Name' }).fill('value');
```

### 8.9 Test Data Management

#### Data Isolation Strategies

```typescript
// Use unique identifiers
const timestamp = Date.now();
const uniqueName = `Test Account ${timestamp}`;

// Clean setup and teardown
test.beforeEach(async ({ createAccount }) => {
  // Setup fresh data for each test
  testAccount = await createAccount();
});

test.afterEach(async ({ cleanupAccount }) => {
  // Clean up test data
  if (testAccount?.id) {
    await cleanupAccount(testAccount.id);
  }
});
```

#### API-First Data Management

```typescript
// Prefer API for data setup, UI for verification
test('account creation workflow', async ({ page, request, loginAs }) => {
  // Arrange: Create test data via API
  const vendor = await request.post('/api/vendors', {
    data: { name: 'Test Vendor' }
  });

  // Act: Use UI for the actual user workflow
  await loginAs(USER, PASS);
  const accountsPage = new AccountsPage(page);
  await accountsPage.navigate();
  await accountsPage.createAccount('New Account', 'ACC123');

  // Assert: Verify through UI
  await expect(page.getByText('Account created successfully')).toBeVisible();
});
```

---

## 9. Code Quality & Formatting

### 9.1 ESLint Configuration

```javascript
// eslint.config.mjs
import js from '@eslint/js';
import typescript from '@typescript-eslint/eslint-plugin';
import angular from '@angular-eslint/eslint-plugin';

export default [
  js.configs.recommended,
  {
    files: ['**/*.ts'],
    languageOptions: {
      parser: '@typescript-eslint/parser',
      parserOptions: {
        project: './tsconfig.json',
        ecmaVersion: 2022,
        sourceType: 'module'
      }
    },
    plugins: {
      '@typescript-eslint': typescript,
      '@angular-eslint': angular
    },
    rules: {
      '@typescript-eslint/no-unused-vars': 'error',
      '@typescript-eslint/no-explicit-any': 'warn',
      '@angular-eslint/component-class-suffix': 'error',
      '@angular-eslint/directive-class-suffix': 'error',
      '@angular-eslint/prefer-on-push-component-change-detection': 'warn',
      'no-console': ['warn', { allow: ['warn', 'error'] }],
      'prefer-const': 'error',
      'curly': 'error'
    }
  }
];
```

### 9.2 Prettier Configuration

```json
// .prettierrc
{
  "printWidth": 120,
  "tabWidth": 2,
  "useTabs": false,
  "semi": true,
  "singleQuote": true,
  "quoteProps": "as-needed",
  "trailingComma": "es5",
  "bracketSpacing": true,
  "arrowParens": "avoid",
  "endOfLine": "lf"
}
```

---

## 10. Performance & Best Practices

### 10.1 Bundle Size Optimization

#### Lazy Loading Patterns

```typescript
// app.routes.ts
import { Routes } from '@angular/router';

export const routes: Routes = [
  {
    path: 'home',
    loadComponent: () => import('@avi-web/vendor-portal-libs/home').then(m => m.HomeComponent)
  },
  {
    path: 'accounts',
    loadChildren: () => import('@avi-web/vendor-portal-libs/accounts').then(m => m.AccountRoutes)
  },
  {
    path: 'invoices',
    loadChildren: () => import('@avi-web/vendor-portal-libs/invoices').then(m => m.InvoiceRoutes)
  }
];
```

### 10.2 Change Detection Optimization

#### OnPush Strategy with Signals

```typescript
import { Component, ChangeDetectionStrategy, signal, computed } from '@angular/core';

@Component({
  selector: 'vp-optimized-component',
  template: `
    <div>
      <h2>{{ title() }}</h2>
      <p>Items: {{ itemCount() }}</p>
      <div *ngFor="let item of items$ | async">{{ item.name }}</div>
    </div>
  `,
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class OptimizedComponent {
  private data = signal<Item[]>([]);
  private loading = signal<boolean>(false);

  title = computed(() =>
    this.loading() ? 'Loading...' : `Items (${this.data().length})`
  );

  itemCount = computed(() => this.data().length);
  items$ = this.dataService.getItems();

  updateData(newData: Item[]): void {
    this.data.set(newData);
  }
}
```

---

## 11. Security & Accessibility

### 11.1 Security Patterns

#### XSS Prevention

```typescript
import { Injectable } from '@angular/core';
import { DomSanitizer, SafeHtml } from '@angular/platform-browser';

@Injectable({
  providedIn: 'root'
})
export class SafeContentService {

  constructor(private sanitizer: DomSanitizer) {}

  sanitizeHtml(html: string): SafeHtml {
    return this.sanitizer.sanitize(SecurityContext.HTML, html) || '';
  }

  sanitizeUrl(url: string): SafeUrl {
    return this.sanitizer.sanitize(SecurityContext.URL, url) || '';
  }
}
```

### 11.2 Accessibility Standards

#### Semantic HTML and ARIA

```html
<!-- ✅ Good: Semantic HTML with proper ARIA -->
<main role="main" aria-labelledby="main-heading">
  <h1 id="main-heading">Invoice Management</h1>

  <form [formGroup]="invoiceForm" (ngSubmit)="onSubmit()">
    <mat-form-field>
      <mat-label>Invoice Number</mat-label>
      <input
        matInput
        formControlName="invoiceNo"
        aria-describedby="invoice-no-help"
        data-testid="invoice-no-input"
      >
      <mat-hint id="invoice-no-help">Enter the invoice number</mat-hint>
      <mat-error *ngIf="invoiceForm.get('invoiceNo')?.hasError('required')">
        Invoice number is required
      </mat-error>
    </mat-form-field>

    <button
      type="submit"
      mat-raised-button
      color="primary"
      [disabled]="invoiceForm.invalid"
      data-testid="submit-button"
    >
      Save Invoice
    </button>
  </form>
</main>
```

---

## 12. Documentation Standards

### 12.1 Code Comments

#### When to Comment

```typescript
// ✅ Good: Complex business logic
export class InvoiceCalculationService {

  /**
   * Calculates the total invoice amount including tax and discounts.
   *
   * @param lineItems - Array of invoice line items
   * @param invoiceDiscount - Percentage discount (0-100)
   * @param taxRate - Tax percentage (0-100)
   * @param shippingCost - Fixed shipping cost
   * @returns The calculated total amount
   */
  calculateTotal(
    lineItems: LineItem[],
    invoiceDiscount: number,
    taxRate: number,
    shippingCost: number
  ): number {
    // Implementation details...
  }
}
```

### 12.2 README Requirements

#### Library README Template

```markdown
# @avi-web/vendor-portal-libs/invoices

Invoice management library for the vendor portal application.

## Overview

This library provides components, services, and state management for invoice-related functionality.

## Usage

```typescript
import { InvoiceImportComponent } from '@avi-web/vendor-portal-libs/invoices';

@Component({
  template: `
    <vp-invoice-import
      [jobId]="selectedJobId"
      (invoiceVerified)="onInvoiceVerified($event)"
    ></vp-invoice-import>
  `
})
export class MyComponent {
  selectedJobId = 123;

  onInvoiceVerified(invoice: Invoice) {
    console.log('Invoice verified:', invoice);
  }
}
```

## API Reference

### Components

#### InvoiceImportComponent

Handles invoice import and verification workflow.

**Inputs:**
- `jobId: number` - The invoice queue job ID to process

**Outputs:**
- `invoiceVerified: EventEmitter<Invoice>` - Emitted when an invoice is verified

## Testing

Run unit tests:
```bash
npx nx test vendor-portal-libs-invoices
```

## Contributing

1. Follow the [Angular Coding Standards](../../ANGULAR_CODING_STANDARDS.md)
2. Write tests for new functionality
3. Update documentation for API changes
```

---

## Conclusion

This comprehensive coding standard provides the foundation for consistent, maintainable, and scalable Angular development within the AVI Web monorepo. All team members should reference this document when developing new features or refactoring existing code.

### Key Benefits

1. **Consistency**: Uniform code structure across all projects
2. **Quality**: Improved code maintainability and readability
3. **Onboarding**: Faster developer onboarding with clear standards
4. **Testing**: Comprehensive testing strategy with clear patterns
5. **Scalability**: Standards that support monorepo growth
6. **Team Productivity**: Reduced decision fatigue and faster development

### Enforcement

- ESLint and Prettier configurations enforce formatting and basic rules
- Code review process ensures adherence to patterns and practices
- Automated testing validates functionality and prevents regressions
- Documentation requirements ensure knowledge transfer and maintenance

### Evolution

This document is living and should be updated as:
- Angular framework evolves with new versions
- Team discovers better patterns and practices
- New tools and technologies are adopted
- Project requirements change and grow

Regular review and updates ensure these standards remain relevant and valuable for the team's continued success.