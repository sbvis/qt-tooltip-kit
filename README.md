# Qt Tooltip Kit

Qt Tooltip Kit is a header-only C++17 library for rich tooltips and interactive
popups in Qt 6 Widgets applications. It has no compiled library of its own.

![Qt tooltip showing a summary table and bar chart](docs/tooltip-preview.png)

## Requirements

- CMake 3.18 or newer
- A C++17 compiler
- Qt 6 Widgets

The library can be used on platforms supported by Qt 6 Widgets. Popup window
behavior depends on the window system; on Wayland, popups are contained within
the anchor window. Test placement and interaction on each platform you ship.
The current vcpkg `qtbase` port does not support UWP.

## Install

### vcpkg

Once `qt-tooltip-kit` is available in your vcpkg registry, install it with your
triplet, for example:

```powershell
vcpkg install qt-tooltip-kit --triplet x64-windows
```

In manifest mode, add the port to your application's `vcpkg.json`:

```json
{
  "name": "my-app",
  "version-string": "1.0.0",
  "dependencies": [
    "qt-tooltip-kit"
  ]
}
```

Replace the example application name and version with your own.

Configure your application with the vcpkg toolchain, then use
`find_package(QtTooltipKit CONFIG REQUIRED)` as shown below. This project’s
port recipe is staged in `vcpkg/ports/qt-tooltip-kit`; it is not available in
the built-in registry until its vcpkg port is accepted. See [the vcpkg
submission notes](vcpkg/README.md) to use the staged recipe as an overlay.

### CMake package

If Qt 6 Widgets is available to CMake, you can build and install this
repository directly:

```sh
cmake -S . -B build
cmake --build build --config Release
cmake --install build --config Release --prefix build/install
```

Then point your application at that install prefix (or install the package in
a prefix already searched by CMake) and link the exported target. For example,
configure the consumer with `-DCMAKE_PREFIX_PATH=/path/to/build/install`:

```cmake
find_package(QtTooltipKit CONFIG REQUIRED)

add_executable(my_app main.cpp)
target_link_libraries(my_app PRIVATE QtTooltipKit::Tooltips)
```

The package exports both headers: `QtTooltipKit.h` and
`QtTooltipKitPopup.h`.

If you already have a local checkout, add it as a subdirectory:

```cmake
add_subdirectory(path/to/qt-tooltip-kit)
target_link_libraries(my_app PRIVATE QtTooltipKit::Tooltips)
```

Or fetch a released version with `FetchContent`:

```cmake
include(FetchContent)
FetchContent_Declare(QtTooltipKit
    GIT_REPOSITORY https://github.com/sbvis/qt-tooltip-kit.git
    GIT_TAG v0.1.0)
FetchContent_MakeAvailable(QtTooltipKit)

target_link_libraries(my_app PRIVATE QtTooltipKit::Tooltips)
```

Use a release tag in `GIT_TAG` so your build stays reproducible.
The `v0.1.0` example tag must exist in the upstream repository before this
snippet can fetch it.

### Existing plugin repositories

For plugin projects that already use the Qt Tooltip Kit repository/revision
settings, point them at this repository and pin a full commit SHA:

```text
-DQT_TOOLTIP_KIT_REPOSITORY=https://github.com/sbvis/qt-tooltip-kit.git
-DQT_TOOLTIP_KIT_REVISION=<full-commit-sha>
```

These are options consumed by the plugin project's build, not by this
library's standalone CMake project.

## Rich tooltips

Include `QtTooltipKit.h`, prepare `qttooltipkit::Options`, and attach the
tooltip to any `QWidget`:

```cpp
#include <QtTooltipKit.h>
#include <QPushButton>

void configureUpdateButton(QPushButton& button)
{
    qttooltipkit::Options options;
    options.widthPixels = 380;
    options.fontPoints = 11;
    options.durationMs = 15000;
    options.accent = QColor(QStringLiteral("#357ec7"));

    options.sections = {
        {QStringLiteral("Inputs"), {
            QStringLiteral("Uses the files in the selected folder.")
        }}
    };
    options.tables = {
        {QStringLiteral("Summary"),
         {QStringLiteral("Category"), QStringLiteral("Files")},
         {{QStringLiteral("Images"), QStringLiteral("240")},
          {QStringLiteral("Text"), QStringLiteral("180")}}}
    };
    options.charts = {
        {QStringLiteral("Files by category"),
         {QStringLiteral("Images"), QStringLiteral("Text")},
         {240.0, 180.0}}
    };
    options.shortcut = QStringLiteral("Ctrl+Enter");
    options.note = QStringLiteral("Unsupported file types are skipped.");

    qttooltipkit::set(button, QStringLiteral("Update"),
                      QStringLiteral("Refresh the file summary."), options);
}
```

Call `configureUpdateButton()` after creating the button, such as during your
window or dialog setup.

`set()` creates rich text and assigns it to the widget. Text values are HTML
escaped and newline characters become line breaks. To generate the rich text
without attaching it to a widget, call
`qttooltipkit::markup(heading, description, options)`.
Qt hides the tooltip when the pointer leaves the widget.

### Tooltip options

| Option | Purpose | Default |
| --- | --- | --- |
| `widthPixels` | Tooltip width | 320 |
| `fontPoints` | Text size in points | 10 |
| `durationMs` | Qt tooltip display duration in milliseconds | `INT_MAX` |
| `sections` | Headings with one or more paragraphs | Empty |
| `tables` | Headed tables with columns and rows | Empty |
| `charts` | Compact static bar charts | Empty |
| `shortcut`, `note` | Optional shortcut hint and note | Empty |
| `accent` | Heading color | Theme default |
| `background`, `foreground` | Tooltip background and text colors | Theme defaults |
| `maxRows` | Maximum table/chart rows per block | 12 |
| `paddingPixels` | Outer content padding | 10 |
| `tableCellPadding` | Table cell padding | 5 |
| `tableBorders` | Draw table borders | `false` |
| `tableHeaderBackground` | Table header background | Theme default |
| `alternateRowBackground` | Alternating table row background | Theme default |

The implementation clamps width to 120–900 pixels, font size to 8–28 points,
padding to 0–32 pixels, table cell padding to 0–24 pixels, and `maxRows` to
1–50. Charts are static bars scaled against the largest absolute value shown.
Negative values keep their sign; non-finite values are omitted. Each
`BarChart` can set its own `color`.

`qttooltipkit::set()` also has an overload for action-like types that provide
`getWidgetConfigurationFunction()` and `setWidgetConfigurationFunction()`.
It applies the tooltip and duration to the action’s generated widget and its
child widgets.

## Interactive popups

Use `QtTooltipKitPopup.h` when the popup needs interactive Qt widgets rather
than rich tooltip text. The popup takes ownership of its content widget and
is parented to the anchor:

```cpp
#include <QtTooltipKitPopup.h>
#include <QLabel>
#include <QPushButton>
#include <QVBoxLayout>

void attachSummaryPopup(QWidget& anchor)
{
    auto* panel = new QWidget;
    auto* layout = new QVBoxLayout(panel);
    layout->addWidget(new QLabel(QStringLiteral("Folder summary")));
    layout->addWidget(new QPushButton(QStringLiteral("Refresh")));

    qttooltipkit::PopupOptions options;
    options.placement = qttooltipkit::Placement::Right;
    options.alignment = qttooltipkit::Alignment::Start;
    options.hoverDelayMs = 400;

    new qttooltipkit::Popup(anchor, panel, options);
}
```

The anchor must outlive the popup. Popup options include placement (`Above`,
`Below`, `Left`, or `Right`), alignment (`Start`, `Center`, or `End`), hover
and leave delays, fade duration, gap, and whether to show the pointer arrow.
The popup flips to the opposite side when needed and clamps to the available
area. On Wayland, it is a child overlay bounded by the anchor window. Keyboard
focus and window behavior can vary by platform.

Popup content can use ordinary Qt layouts and widgets, including custom
charts. If your application links Qt WebEngine, it can also place a
`QWebEngineView` in the popup. Rich tooltips use Qt's rich-text subset.

## Build and tests

```sh
cmake -S . -B build -DQT_TOOLTIP_KIT_BUILD_TESTS=ON
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

## License

Apache License 2.0. See [LICENSE](LICENSE).
