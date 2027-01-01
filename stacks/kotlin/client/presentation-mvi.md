# Presentation: MVI

**Status:** Active
**Last updated:** 2026-12-26

## Page layout

```text
presentation/component/page/<page>/
  screen/<Page>Screen.kt
  screen/<Page>ScreenViewModel.kt
  state/<Page>ScreenState.kt
  action/<Page>ScreenAction.kt
  action/<Page>ScreenActionHandler.kt
  event/<Page>ScreenEvent.kt
  event/<Page>ScreenEventHandler.kt
  observer/<Page>ScreenLifecycleObserver.kt   (only when the screen reacts to lifecycle)
```

Every screen with behaviour has a ViewModel. A screen with no one-off effects
has no `event/` folder; a screen is never wired with loose callbacks instead of
actions.

## Action and event flow

Both directions have one path, so a bug is found by reading one function.

```mermaid
flowchart LR
  UI["Drawing composable"] -- "onScreenAction(action)" --> AH["ScreenActionHandler"]
  AH -- "navigation or platform intent" --> App["AppEvent: shell / app root"]
  AH -- "everything else" --> VM["ViewModel.onScreenAction"]
  VM -- "new screenState" --> UI
  VM -- "onScreenEvent(event)" --> Flow["screenEvent"]
  Flow --> EH["ScreenEventHandler"]
  EH -- "navigate, snackbar, open URL" --> App
  EH -- "dialog or sheet state it owns" --> UI
```

Rules:

- A composable never calls a ViewModel method, use case or repository. It sends
  an action through `onScreenAction`.
- The only ViewModel members a caller composable touches are `screenState`,
  `screenEvent`, `onScreenAction`, and the event-reset and navigation-key binding
  functions where the screen needs them.
- Lifecycle and launch effects dispatch actions too.
- `private fun onScreenEvent(event)` is the only place a ViewModel emits.
- Local state in a composable is limited to how something looks (expanded, a
  focus or scroll position), not what the screen knows.

## Contract

| Type | Role |
|---|---|
| `State` | An immutable data class exposed as `screenState`; the single source of what the screen shows |
| `Action` | A sealed interface of user and lifecycle intents |
| `Event` | A sealed interface of one-off effects (navigation, errors, snackbars) on a `SharedFlow` named `screenEvent` |
| `AppEvent` | A sealed interface owned by the design system for what only the app root can do (navigation, URL, permission, snackbar) |
| `ViewModel` | `onScreenAction` reduces actions into state and calls use cases; `onScreenEvent` emits events; never holds DTOs |
| `ActionHandler` | Wraps the screen content. Turns navigation or platform actions into app events and forwards every other action to the ViewModel |
| `EventHandler` | Takes `screenEvent` and draws nothing of the screen itself. Maps events to app events, or shows the transient dialog or sheet an event asks for |
| `Screen` (caller) | Collects state with lifecycle and wires the ViewModel, handlers and observer |
| `Screen` (drawing) | `private` composable that renders the UI from `screenState` and sends `onScreenAction`; tested by previews |

### Dual Screen Composable Pattern

Every screen page file must implement the dual-function composable structure:
1. **Middleware / Caller Composable**: Public/internal entry point for navigation. Collects state with lifecycle, binds the handlers, and passes state down. It does **not** draw UI and does **not** have a preview.
2. **Drawing Composable**: `private` composable with the identical function name taking `(screenState: <Page>ScreenState, onScreenAction: (<Page>ScreenAction) -> Unit)`. Renders all visual components.
3. **Previews**: Every drawing composable must have dual-locale/theme previews (`@PreviewDarkEn` and `@PreviewLightFa`), with function names ending in `Preview` (e.g., `<Page>ScreenDarkEnPreview`).

```kotlin
@Composable
internal fun LoginScreen(
    onAppEvent: (AppEvent) -> Unit,
    viewModel: LoginScreenViewModel = koinViewModel(),
) {
    val screenState by viewModel.screenState.collectAsStateWithLifecycle()

    LoginScreenActionHandler(
        onAppEvent = onAppEvent,
        onScreenAction = viewModel::onScreenAction,
    ) { onScreenAction ->
        LoginScreenEventHandler(
            screenEvent = viewModel.screenEvent,
            onAppEvent = onAppEvent,
        )

        LoginScreen(
            screenState = screenState,
            onScreenAction = onScreenAction,
        )
    }
}

@Composable
internal fun LoginScreenActionHandler(
    onAppEvent: (AppEvent) -> Unit,
    onScreenAction: (LoginScreenAction) -> Unit,
    content: @Composable ((LoginScreenAction) -> Unit) -> Unit,
) {
    content { action ->
        when (action) {
            LoginScreenAction.ContactSupport -> onAppEvent(AppEvent.OpenSupport)
            else -> onScreenAction(action)
        }
    }
}

@Composable
internal fun LoginScreenEventHandler(
    screenEvent: Flow<LoginScreenEvent>,
    onAppEvent: (AppEvent) -> Unit,
) {
    val currentOnAppEvent by rememberUpdatedState(onAppEvent)
    LaunchedEffect(screenEvent) {
        screenEvent.collect { event ->
            when (event) {
                LoginScreenEvent.SignedIn -> currentOnAppEvent(AppEvent.Navigate.ClearToHome)
                is LoginScreenEvent.ShowError -> currentOnAppEvent(AppEvent.ShowSnack(event.message))
            }
        }
    }
}

@Composable
private fun LoginScreen(
    screenState: LoginScreenState,
    onScreenAction: (LoginScreenAction) -> Unit,
) {
    val locale = LocalAppLocale.current
    Surface(modifier = Modifier.fillMaxSize()) {
        Column {
            Text(text = AppStrings.authPhoneLoginTitle(locale))
            // UI elements...
        }
    }
}

@PreviewDarkEn
@Composable
private fun LoginScreenDarkEnPreview() {
    AppPreviewDarkEn {
        LoginScreen(screenState = LoginScreenState(), onScreenAction = {})
    }
}

@PreviewLightFa
@Composable
private fun LoginScreenLightFaPreview() {
    AppPreviewLightFa {
        LoginScreen(screenState = LoginScreenState(), onScreenAction = {})
    }
}
```

### Component Placement & Design System

- Screen files contain **only** the screen composables and their previews.
- Non-screen components (cards, badges, tables, item rows, form dialogs, bypass panels) must **never** be defined inside the screen file. They must live in `:core:design_system` in their own dedicated files with their own previews.
- Only tightly-coupled extension functions may share a file. All classes, interfaces, and objects must have dedicated files in their appropriate Clean Architecture layer.

### KMP Multiplatform Resource & String Management

- Hardcoding user-facing strings in presentation code is strictly prohibited.
- Do not rely on Android-specific platform resource systems (`R.string`) in `commonMain`.
- Provide a multiplatform localization provider (e.g. `AppStrings` with `LocalAppLocale`), fully supporting English (LTR) and Persian (RTL) paired keys, dynamic placeholders, and directional text formatting across all supported targets.

```kotlin
private val _screenEvent = MutableSharedFlow<LoginScreenEvent>(extraBufferCapacity = 8)
val screenEvent: SharedFlow<LoginScreenEvent> = _screenEvent.asSharedFlow()

fun onScreenAction(action: LoginScreenAction) {
    when (action) {
        is LoginScreenAction.UpdateEmail -> _screenState.update { it.copy(email = action.email) }
        is LoginScreenAction.UpdatePassword -> _screenState.update { it.copy(password = action.password) }
        LoginScreenAction.Login -> signIn()
        LoginScreenAction.ContactSupport -> Unit // handled by the action handler
    }
}

private fun onScreenEvent(event: LoginScreenEvent) {
    _screenEvent.tryEmit(event)
}
```

A screen that loads content wraps it in one shared `UiState<T>` (idle, loading,
success, empty, error, refreshing) and draws it with one shared state-content
composable, so every screen handles retry and refresh the same way.

A long-running flow that would swell the ViewModel moves into
`presentation/handler/<flow>/` as an interface and its implementation; the
ViewModel still owns the actions and events. Design-system mapping goes in
`presentation/mapper/`, large page sections in
`presentation/component/organism/`.

## Navigation

### Navigation 3 (Nav3) Standard Architecture

Navigation in KMP follows the AndroidX Navigation 3 typed-key paradigm, decoupled from platform AARs through the `:core:design_system:navigation` facade (`NavKey`, `NavBackStack<K : NavKey>`, `FeatureNavigationDisplay`).

Every feature module owns a dedicated `presentation/navigation/` directory with:
1. **`<Feature>NavigationKey.kt`**:
   - A `@Serializable` sealed class implementing `NavKey`.
   - Every destination within the feature is a typed subclass: `@Serializable data object <Name> : <Feature>NavigationKey()` for static pages, or `@Serializable data class <Name>(val id: String) : <Feature>NavigationKey()` for parameterized destinations.
   - Defines a `START` destination in its companion object.
2. **`<Feature>Navigation.kt`**:
   - A public `@Composable fun <Feature>Navigation(...)` that serves as the entry point into the feature's UI.
   - Observes or manages the feature's navigation key backstack and renders the corresponding screens (`FeatureNavigationDisplay` or `when(key)`).
   - Receives `onAppEvent: (AppEvent) -> Unit` for bubbling cross-feature navigation intents to the shared shell.
3. **Internal Backstack State (Optional)**:
   - For multi-step feature flows, `<Feature>NavigationViewModel` (extending `FeatureNavigationViewModel<K>`) and `<Feature>NavigationAction` handle local push, pop, and stack replacement within the feature. `onNavigationAction` is the only place the back stack changes, and the action file maps `AppEvent.Navigate` to the feature's actions.

```text
feature/<name>/src/commonMain/kotlin/.../presentation/navigation/
  <Feature>NavigationKey.kt
  <Feature>Navigation.kt
  <Feature>NavigationViewModel.kt (optional)
  <Feature>NavigationAction.kt (optional)
```

### Shared Shell Root Graph (`:shared`)

- The root application shell defines `AppNavigationKey.kt` (sealed class: `Authentication`, `Home`, `Settings`) and `AppNavigation.kt`.
- The shell composes the top-level feature entry points (`AuthenticationNavigation`, `MessagesNavigation`, `ProfileNavigation`). The app navigation ViewModel maps each `AppEvent.Navigate` to the owning feature.
- Features never import or navigate another feature directly; cross-feature hops are communicated through `AppEvent`.
- Deep links are validated (IDs, capability state) before navigation.

## States every screen designs

Loading, empty, content, error with retry, unauthorized, offline or stale, and
destructive confirmation. Strings come from localization resources, and layouts
hold up at compact and expanded widths and large font sizes.

## Navigation

- Up: [Kotlin Multiplatform client](README.md) · [Kotlin](../README.md)
