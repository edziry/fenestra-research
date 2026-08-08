# SRC-0133: Qt Quick control styles and customization

Status: complete
Source tier: maintained project documentation
Publisher: The Qt Company and Qt Project contributors
Documentation version: Qt 6.11.1
Source tag: v6.11.1 at commit a02bed441965ee1f18f856352c7d5ee5ba35d795
Accessed: 2026-08-07
Documentation license: GNU Free Documentation License 1.3
URLs:

- https://github.com/qt/qtdeclarative/blob/a02bed441965ee1f18f856352c7d5ee5ba35d795/src/quickcontrols/doc/src/qtquickcontrols-windows.qdoc
- https://github.com/qt/qtdeclarative/blob/a02bed441965ee1f18f856352c7d5ee5ba35d795/src/quickcontrols/doc/src/qtquickcontrols-customize.qdoc
- https://github.com/qt/qtdeclarative/blob/a02bed441965ee1f18f856352c7d5ee5ba35d795/src/quickcontrols/doc/src/qtquickcontrols-styles.qdoc
- https://github.com/qt/qtdeclarative/blob/a02bed441965ee1f18f856352c7d5ee5ba35d795/src/quickcontrols/doc/src/includes/customizing-native-styles.qdocinc

Rendered versioned documentation for readability:

- https://doc.qt.io/qt-6.11/qtquickcontrols-windows.html
- https://doc.qt.io/qt-6.11/qtquickcontrols-customize.html
- https://doc.qt.io/qt-6.11/qtquickcontrols-styles.html

## Relevance

Qt Quick Controls exposes the tradeoff between a platform-native-looking style,
a portable customizable style, and a complete application-owned style. Its
documented customization costs are relevant to Fenestra's two explicit control
families and drawn-control design-system experiment.

## Documented facts

- The Qt Windows style draws controls at runtime with native libraries, follows
  the Windows theme and colors, and is available only on Windows.
- The appearance may change between minor Qt releases, and unsupported controls
  can fall back to a different Qt style.
- Qt documents that its Windows style has no separate customization API and is
  unsuitable as a base for customized controls because content and background
  can be combined and its padding and insets can differ from other styles.
- Qt recommends a single cross-platform style or a complete custom style when
  consistent customization is required across platforms.
- Qt Quick controls are item trees whose visual delegates can be replaced by a
  style. A custom style can provide only selected controls and use a fallback.
- Qt documents a case where an implementation detail prevents replacement of a
  default delegate, creating both the default and custom item and retaining the
  unused item longer than intended. It explicitly calls out creation and memory
  cost.

## Inferences for Fenestra

- Platform-native appearance and unrestricted custom theming are separate
  strategies; neither should be a silent mode of the other.
- Fenestra-drawn controls need an owned, cross-platform appearance contract,
  while hosted native controls must preserve their real platform restrictions.
- Style recipes, delegates, and overrides need measured instance and retention
  costs. A visually correct control can still fail the memory gate.

## Limitations

- Qt's QML object model, native libraries, fallback rules, and licenses are not
  Fenestra implementation decisions.
- The documentation describes Qt behavior and provides no Fenestra workload,
  memory, accessibility, or user-review measurements.
- Rendered minor-version documentation may move; decision claims rely on the
  immutable source files at the recorded Qt tag commit.
- Native-looking output is not evidence that a control exposes the exact native
  widget implementation or every operating-system behavior.
- Qt's Windows style is a native-library-drawn, native-looking style; it is not
  evidence for Fenestra's separately hosted native-control family.

## Follow-up

- Exercise native-looking, portable customized, and fully custom lanes in
  EXP-0010 without making Qt pixels a conformance oracle.
- Record style storage, creation, replacement, and retained memory explicitly.
