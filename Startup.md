In Fahrenheit, startup is a two-stage process from a module's perspective. First comes _construction_, then _initialization_.

It is important to understand which actions are valid to take at which time.

### Construction
Construction, true to its name, is the stage at which module constructors run.

During the construction phase, you **must**:
- Initialize your module's local variables.
- If your module has settings, create an instance of its `FhSettingProvider<T>`. See [Settings](Settings).

During the construction phase, you **cannot**:
- Link with other modules.
- Call or hook game functions.

### Initialization
Initialization, true to its name, is the stage at which modules' `init` methods run. It has several special properties.

During the initialization phase, you **must**:
- Subscribe to any events you wish to respond to.

During the initialization phase, you **can**:
- Link with other modules.
  - All modules have loaded by this point. If a module is not loaded by now, then it never will be, and vice versa.

During the initialization phase, you **cannot**:
- Call or hook game functions.
