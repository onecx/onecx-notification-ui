# Coding Standards — onecx-notification-ui

This project is a notification micro-frontend built as a Module Federation remote. The architecture and conventions below reflect the real structure of this repository and should be treated as the source of truth.

---

## Architecture

```text
src/
  app/
    app.module.ts                         # Root application module
    app-routing.module.ts                 # Application routing
    app.component.ts                     # Root application component
    app.component.spec.ts                 # Root component tests
    app-entrypoint.component.ts           # Host entry component
    app-entrypoint.component.html         # Host integration wrapper
    onecx-notification.remote.module.ts   # Notification remote bootstrap
    app.reducers.ts                       # NgRx reducers
    app.state.ts                          # Shared application state
    remotes/
      notification-connector/
        notification-connector.component.ts
        notification-connector.component.spec.ts
        notification-connector.component.main.ts
        notification-connector.component.bootstrap.ts
    shared/
      generated/                          # Auto-generated API layer; do not edit manually
      selectors/
        onecx.selectors.ts
        router.selectors.ts
      utils/
        apiConfigProvider.utils.ts
        logger.utils.ts
        notification-session.utils.ts
        sockjs.utils.ts
  assets/
    api/
    i18n/
    images/
  environments/
    environment.ts
    environment.prod.ts
```

### Generated API layer

`src/app/shared/generated/` is generated from the OpenAPI contract and must not be edited manually. Run `npm run apigen` after changing `src/assets/api/openapi-bff.yaml` or the configured OpenAPI specification.

### Nx project structure

The application is defined in `project.json` and built by Nx. Use the existing `notification` project name and its configured build, lint, and test targets. Do not add a second application configuration for the remote.

---

## Angular 20 code style

The project uses Angular 20, Nx, Jest, Prettier, and the ESLinT flat configuration.

- Component selectors use the `app-` prefix and kebab-case names, for example `app-notification-connector`.
- Directive selectors use the `app` prefix and camelCase naming.
- Prefer typed code over `any`.
- Keep imports ordered by Angular, RxJS interop, RxJS, third-party, OneCX, and local imports.
- Use English for comments and documentation.
- Every interactive element must have a stable `id`, `[ariaLabel]`, and `[pTooltip]` when applicable.
- Use standalone components and OnPush change detection.
- Use `inject()` for dependency injection instead of constructor parameters.
- Do not use `CommonModule` or `BrowserModule` in standalone component templates; import only the specific directives or pipes needed.

## Component patterns

Use short inline section comments to group class members consistently:

```typescript
// signals
public readonly visible = signal(false)
// data
private readonly dataSubject$ = new BehaviorSubject<Notification[]>([])
public readonly data$ = this.dataSubject$.asObservable()
// state
public loading = false
public exceptionKey: string | undefined = undefined
// dependencies
private readonly notificationApi = inject(NotificationAPIService)
```

### Signals and component API

Use signals for local and derived component state:

```typescript
public readonly count = signal(0)
public readonly doubled = computed(() => this.count() * 2)
```

Use the modern signal APIs for normal component inputs and outputs:

```typescript
public readonly items = input.required<Notification[]>()
public readonly itemSelected = output<Notification>()
```

Do not introduce signal inputs or outputs in remote components that implement `ocxRemoteComponent` / `ocxRemoteWebcomponent` unless they are separate fields outside the web-component interface contract. Those components must keep `@Input()` for the required remote configuration.

### Computed state and effects

- Mark writable signals and computed signals `readonly`.
- Keep `computed()` pure: no signal writes, side effects, or DOM access.
- Use `effect()` for side effects reacting to signal changes.
- Prefer effects without signal writes.
- Convert observables to signals with `toSignal()` from `@angular/core/rxjs-interop`.

```typescript
// ✅ correct
public readonly visible = signal(false)

constructor() {
  effect(() => {
    if (this.visible()) this.refreshState()
  })
}

// ❌ wrong
public readonly invalid = computed(() => {
  this.refreshState()
  return true
})
```

### Templates

- Use `@if`, `@for`, and `@switch` instead of `*ngIf`, `*ngFor`, and `*ngSwitch`.
- Extract conditions with more than one operand into named `computed()` signals.
- Bind signal values directly, for example `[prop]="mySignal()"`.
- Use the `async` pipe only for an observable that is not converted to a signal.

### Observables and subscriptions

- Use `takeUntilDestroyed(this.destroyRef)` for subscriptions that must be cleaned up.
- Do not use `@UntilDestroy()` from `@ngneat/until-destroy`.
- Use a `Subject` plus `switchMap` for cancellable HTTP loading pipelines.
- Single-emission HTTP calls may use `.subscribe()` without additional cleanup.
- Use `Subject` for internal event streams.
- `EventEmitter` is valid for `@Output()` or when an external OneCX API explicitly requires it.

```typescript
private readonly destroyRef = inject(DestroyRef)
private readonly loadTrigger$ = new Subject<void>()

constructor() {
  this.loadTrigger$
    .pipe(
      switchMap(() => this.api.load()),
      takeUntilDestroyed(this.destroyRef)
    )
    .subscribe((result) => this.dataSubject$.next(result))
}
```

### Data loading and errors

Use a `BehaviorSubject` for reloadable data and a `Subject` as the reload trigger. Keep `exceptionKey` as a string property and map API errors through `Utils.mapping_error_status()` when the project exposes that helper.

```typescript
catchError((err) => {
  this.exceptionKey = 'EXCEPTIONS.HTTP_STATUS_' + Utils.mapping_error_status(err.status) + '.NOTIFICATION'
  console.error('loadNotifications', err)
  return of([])
})
```

Always log the raw error with `console.error('<methodName>', err)`.

### Notification remote components

Components in `src/app/remotes/` implement `ocxRemoteComponent` and `ocxRemoteWebcomponent`. Preserve the required decorator-based interface:

```typescript
@Input() set ocxRemoteComponentConfig(config: RemoteComponentConfig) {
  this.ocxInitRemoteComponent(config)
}
```

The notification connector must:

- configure the event-bus URL from `RemoteComponentConfig.baseUrl`;
- preserve the session ID across retries and connector recreation;
- refresh authentication tokens before opening a connection;
- register the current user on the WebSocket;
- parse incoming `rec` notification frames and publish the typed `Notification` payload to `NotificationTopic`;
- close the socket and topic and mark the component destroyed during cleanup.

Each remote component keeps the following entry structure:

- `*.component.ts` — implementation;
- `*.component.spec.ts` — Jest tests;
- `*.component.main.ts` — dynamic import entry;
- `*.component.bootstrap.ts` — custom-element registration.

### Slots

Use `injectInitializedSlotService()` instead of injecting `SlotService` directly. Convert slot observables to signals with `toSignal()` when used in templates:

```typescript
private readonly slotService = injectInitializedSlotService()
public readonly isComponentDefined = toSignal(
  this.slotService.isSomeComponentDefinedForSlot('slot-name'),
  { initialValue: false }
)
```

Use `EventEmitter` only when `ocx-slot [outputs]` receives data through an output instance:

```typescript
public readonly slotEmitter = new EventEmitter<Notification[]>()
```

### PrimeNG and OneCX

- Do not re-add `BrowserAnimationsModule` or `provideAnimations()`.
- Do not import `ToastModule` or place `<p-toast>` in component templates.
- Use `PortalMessageService` for all user-visible messages.
- Use functional ngx-translate providers in application bootstrap.
- Keep the existing OneCX theme and shared styles instead of overriding PrimeNG internals with `::ng-deep`.

---

## Testing standards (Jest)

### Standard TestBed setup

Use `TestBed.createComponent()` and configure collaborators explicitly:

```typescript
describe('NotificationComponent', () => {
  let component: NotificationComponent
  let fixture: ComponentFixture<NotificationComponent>

  const apiSpy = {
    load: jest.fn()
  }

  function initTestComponent(): void {
    fixture = TestBed.createComponent(NotificationComponent)
    component = fixture.componentInstance
    fixture.detectChanges()
  }

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [
        NotificationComponent,
        TranslateTestingModule.withTranslations({
          de: require('src/assets/i18n/de.json'),
          en: require('src/assets/i18n/en.json')
        }).withDefaultLanguage('en')
      ],
      providers: [
        provideHttpClient(),
        provideHttpClientTesting(),
        providePermissionService(),
        provideNoopAnimations(),
        provideRouter([{ path: '', component: NotificationComponent }])
      ]
    })
      .overrideComponent(NotificationComponent, {
        add: {
          providers: [
            { provide: NotificationAPIService, useValue: apiSpy },
            { provide: PortalMessageService, useValue: messageSpy }
          ]
        }
      })
      .compileComponents()
  })

  beforeEach(() => {
    apiSpy.load.mockReset()
    apiSpy.load.mockReturnValue(of([]))
    initTestComponent()
  })
})
```

### Testing rules

- Inject API services through `overrideComponent(..., { add: { providers: [...] } })`, not in root `providers`.
- In remote components with standalone bootstrap and no hosting module, provide spies in root `providers` instead.
- Reset all spy call counters and re-set default return values before `initTestComponent()`.
- Use `TranslateTestingModule.withTranslations(...)` with translation JSON from `src/assets/i18n`.
- Always add `provideNoopAnimations()` and `providePermissionService()` to relevant TestBed setups.
- Keep `initTestComponent()` or `initFixture()` as a local helper so tests can recreate the component after changing spy defaults.
- Use 100% statement, branch, function, and line coverage for all new or changed code.
- Use `TestBed.createComponent()`; do not use shallow rendering or `NO_ERRORS_SCHEMA`.
- Do not stub templates with `overrideComponent({ set: { template: '' } })`.
- Set signal inputs with `fixture.componentRef.setInput('name', value)` followed by `fixture.detectChanges()`.
- Use native `async/await` with `await fixture.whenStable()` for standard asynchronous tasks.
- Use `jest.advanceTimersByTimeAsync()` for timer-driven behavior.
- Test one behavior per `it()` block and name tests `should <behavior> when <condition>`.
- Mock collaborators with `jest.fn()`, typed mock objects, `jest.Mock`, or `jest.SpyInstance`.
- Verify public methods and signal properties exist before writing tests for them.

### Testing signals and effects

- Set signal inputs through `fixture.componentRef.setInput()` and trigger `fixture.detectChanges()`.
- Test constructor effects by changing the controlling spy or signal before recreating the fixture.
- Avoid `fakeAsync` and `tick()` in new tests.
- Use `jest.useFakeTimers()` only for behavior that intentionally depends on timers.

### PrimeNG and JSDOM

- JSDOM lacks a native `ResizeObserver`. The global mock is defined in `setup-jest.ts`.
- Keep polyfills and global mocks in `setup-jest.ts`, not in `jest.config.ts`.
- Do not disable `@typescript-eslint/no-empty-function` outside `setup-jest.ts`.
