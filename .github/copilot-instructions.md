# Coding Standards

All code changes and architectural decisions must strictly adhere to the rules in [coding_standards.md](../coding_standards.md).

## Project overview

Angular 20 micro-frontend with **standalone components**, **OnPush change detection**.

Testing framework: **Jest** — do NOT replace with Karma + Jasmine and do NOT add Karma + Jasmine dependencies.

Linting uses the ESLint **flat config** (`eslint.config.mjs`).

## Before changing code

- Read `package.json` and `project.json` before any change.
- Follow the existing coding style precisely.
- Remove unused imports. Before removing a module import, verify it is not used in the template.
- After changing a component, check the template, the spec file, and every usage of the component's public API.
- Explain all breaking changes before modifying code.
- Use English for all comments and documentation.

### Import section order

```typescript
Angular (@angular/core, @angular/common, @angular/forms, …)
RxJS interop (@angular/core/rxjs-interop)
RxJS (rxjs, rxjs/operators)
Third-party (primeng/*, ngx-translate/*, file-saver, …)
OneCX (@onecx/*)
Local (src/app/*)
```

### Module imports

- Add a blank line between import sections.
- Do not suggest legacy NgModules.
- Avoid redundant template imports in spec files because standalone components contain their own template dependencies.
- Combine imports from the same module and order them alphabetically.

---

## Angular 20 patterns (mandatory)

### Components

- All components are **standalone** (`standalone: true` in `@Component`).
- Always use **`ChangeDetectionStrategy.OnPush`**.
- Use **`inject()`** for dependency injection — never inject via constructor parameters.
- Do not use `CommonModule` or `BrowserModule` in component templates. Import only the specific standalone pipes or directives needed.

### Component API

| Decorator (old) | Modern equivalent |
|---|---|
| `@Input()` | `input<T>()` / `input.required<T>()` |
| `@Output() EventEmitter` | `output<T>()` |
| Two-way `@Input()` + `@Output()` | `model<T>()` / `model.required<T>()` |
| `@ViewChild()` | `viewChild<T>()` |
| `@ViewChildren()` | `viewChildren<T>()` |
| `@ContentChildren()` | `contentChildren<T>()` |

**Exception:** Remote components that implement `ocxRemoteComponent` / `ocxRemoteWebcomponent` keep `@Input()` for the web-component interface contract.

### Signals — local state

- Writable state → `signal<T>(initialValue)` — always mark `readonly`.
- Derived state → `computed(() => ...)` — always mark `readonly`.
- `computed()` must be pure: no side effects, signal writes, or DOM access.
- Convert observables to signals with `toSignal()` from `@angular/core/rxjs-interop`.
- React to signal changes with `effect()`; prefer effects without signal writes.
- The app remains zone-based (`zone.js` + `provideZoneChangeDetection`). Do not migrate to zoneless change detection without an explicit decision.

```typescript
// ✅ correct
public readonly count = signal(0)
public readonly doubled = computed(() => this.count() * 2)

constructor() {
  effect(() => {
    if (this.visible()) this.resetState()
  })
}

// ❌ wrong — side effect in computed
public readonly headers = computed(() => {
  this.resetState()
  return new HttpHeaders()
})
```

### Observables and subscriptions

- Prefer `toSignal()` over the `async` pipe for observable-to-template binding.
- Use `takeUntilDestroyed(this.destroyRef)` for subscriptions that must be cleaned up.
- Do not use `@UntilDestroy()` from `@ngneat/until-destroy`; use Angular-native lifecycle APIs.
- For cancellable HTTP calls, use a `Subject` + `switchMap` pipeline instead of a manually stored `Subscription`.
- Single-emission HTTP calls may use `.subscribe()` without explicit cleanup.
- Use `Subject` for internal event streams. `EventEmitter` is valid only for `@Output()` or external APIs that require it, such as `ocx-slot [outputs]`.

### Templates

- Use `@if`, `@for`, and `@switch`; never use `*ngIf`, `*ngFor`, or `*ngSwitch`.
- Extract conditions with more than one operand into named `computed()` signals.
- Bind signal values directly, for example `[prop]="mySignal()"`.
- Use the `async` pipe only for observables that are not converted to signals.

### Angular 20 migration rules

- `BrowserAnimationsModule` and `provideAnimations()` are removed. Do not re-add them.
- Use functional ngx-translate providers: `provideTranslateService()`, `provideTranslateLoader(OnecxTranslateLoader)`, and `provideMissingTranslationHandler(MultiLanguageMissingTranslationHandler)` instead of `TranslateModule.forRoot(...)`.
- PrimeNG components do not require local animation module setup.
- Prefer `inject()` field initializers over constructor-parameter DI.
- `eslint.config.mjs` is the flat lint configuration.
- `src/app/shared/generated/**` and `src/assets/api/*` are lint-ignored generated content.

### Notifications (OneCX)

- Use `PortalMessageService` from `@onecx/angular-integration-interface` for user-visible messages.
- Do not import `ToastModule` or place `<p-toast>` in component templates. The portal shell owns the global toast outlet.
- Notification topic payloads and WebSocket registration frames must preserve their typed contracts.
- Keep WebSocket reconnections and session handling independent of notification payload parsing.

---

## Testing (Jest)

- **100% coverage** is required for statements, branches, functions, and lines in changed code.
- Use `TestBed.createComponent()`; do not use shallow rendering or `NO_ERRORS_SCHEMA`.
- Do not stub templates with `overrideComponent({ set: { template: '' } })`.
- Set signal inputs with `fixture.componentRef.setInput('name', value)` and call `fixture.detectChanges()`.
- Prefer `fixture.detectChanges()` over `TestBed.flushEffects()` in zone-based Jest tests.
- Use `jest.spyOn(...).and.callThrough()` or equivalent Jest spy APIs only when the real implementation must execute.
- Test one behavior per `it()` block and do not combine unrelated assertions.
- Name tests: `should <behavior> when <condition>`.
- Mock services with `jest.fn()`, `jest.Mock`, or `jest.SpyInstance` and typed mock objects.

### Test setup

- Inject API and remote dependencies through `overrideComponent(..., { add: { providers: [...] } })` when the component has a host TestBed context.
- For standalone remote bootstrap components that cannot use `overrideComponent`, provide collaborators in root `providers`.
- Reset all spy call counters and re-set default return values in `beforeEach()` before creating the component.
- Keep a local `initFixture()` or `initTestComponent()` helper so tests can recreate the component after changing spy defaults.
- Use `TranslateTestingModule.withTranslations(...)` with translation JSON loaded from `src/assets/i18n`.
- Always add `provideNoopAnimations()` and `providePermissionService()` for relevant TestBed setups.
- Use native `async/await` with `await fixture.whenStable()` for asynchronous tasks.
- Use `jest.advanceTimersByTimeAsync()` for timer-driven behavior instead of `fakeAsync` or `tick()`.

### PrimeNG and JSDOM

- JSDOM lacks a native `ResizeObserver`; use the global mock in `setup-jest.ts`.
- Only add mock or polyfill configuration in `setup-jest.ts`.
- Do not disable `@typescript-eslint/no-empty-function` outside `setup-jest.ts`.
