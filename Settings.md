> Any setting modified from its default value displays an orange indicator dot next to its control. Clicking the indicator dot resets that individual setting back to its default.

### General

`Theme` System (Default) | Light | Dark
- Set the visual theme of the application (`System` follows your OS appearance).
- Click the **Customize theme** palette button to customize individual syntax highlighting colors (`Answers`, `Comments`, `Constants`, `Currencies`, `Errors`, `Excel`, `Functions`, `Keywords`, `Numbers`, `Text`, `Operators`, `Units`, `Variables`, and `Plain` when syntax highlighting is off) for both Light and Dark themes using live color pickers, with per-color reset buttons and a **Restore defaults** option.

`Zoom level` Smaller | Normal (Default) | Larger
- Set the overall UI zoom level across typography, icons, controls, and panels.

`Page list position` Auto (Default) | Floating | Docked | Tabs *(Auto and Docked are desktop-only; Floating is default on mobile)*
- Set the position and display mode of the page list:
  - `Auto` (Default on desktop): Automatically docks the page list side panel when the window is wider than `900px` and switches to a floating slide-out drawer on narrower windows. Not available on mobile.
  - `Floating` (Default on mobile): Always displays the page list as a slide-out overlay drawer when clicking the page name in the bottom bar (or pressing `Shift+Tab`).
  - `Docked` *(Desktop only)*: Keeps the page list permanently docked on the left side of the window. Drag the page list border to resize its width (`210px` – `510px`), or double-click the border to reset it to the default width (`265px`). On narrower windows, a toggle button in the page list header switches between `Docked` and `Auto`. Not available on mobile.
  - `Tabs`: Displays pages as horizontal scrollable tabs directly in the bottom bar instead of a side panel, with left/right scroll arrows when tabs overflow.

`Always on top` On | Off (Default) *(Desktop only)*
- Keep the Numara window floating on top of all other application windows on the screen.

`Start at login` On | Off (Default) *(macOS and Windows only)*
- Start Numara automatically when logging into your computer.

`Start with blank page` On | Off (Default)
- Open an existing blank page (or create a new blank page if none exists) when the app starts instead of reopening the last used page.

`Keep in menu bar` / `Keep in system tray` On | Off (Default) *(Desktop only)*
- Keep Numara running in the macOS menu bar or Windows/Linux system tray. When enabled, closing the window hides Numara instead of quitting; click the tray/menu bar icon to show Numara, or right-click it to **Show Numara**, **Hide Numara**, or **Quit**.

`Close app on Esc key` On | Off (Default) *(Desktop only)*
- Close or hide the Numara window when pressing the `Esc` key (when no modal, dropdown, search panel, inline rename input, or autocomplete menu is open).

#### Notifications

`Position` Top Left | Top Center | Top Right | Bottom Left | Bottom Center (Default) | Bottom Right
- Set the position on the screen where toast notifications (e.g. clipboard copy confirmations, import/export messages, and warnings) appear.

`Duration` 1 second | 3 seconds | 5 seconds (Default) | 10 seconds | 30 seconds | Close manually
- Set how long toast notifications remain visible before automatically dismissing, or set to `Close manually` to keep them visible until clicked.

### Editor

#### Typography

`Font size` Tiny | Small | Normal (Default) | Large | X-Large
- Set the font size of calculation text in the input and output panels (`12px` to `16px`).

`Font weight` Light | Thin | Normal (Default) | Semi Bold | Bold
- Set the font weight of calculation text in the input and output panels (`200` to `700`).

`Line height` Tiny | Small | Normal (Default) | Large | X-Large
- Set the vertical height of each calculation line in the input and output panels (`17px` to `34px`).

#### Display & Behavior

`Answer position` Left (with divider) (Default) | Right (no divider) | Below Expression
- Set where answers are displayed:
  - `Left (with divider)` (Default): Left-aligns answers in the output panel with a draggable vertical divider between the input and output panels. Drag the divider to resize the panel width ratio, or double-click it to reset to the default (`60%` / `40%`).
  - `Right (no divider)`: Right-aligns answers on the far right of the output panel without a vertical divider.
  - `Below Expression`: Displays each answer directly below its corresponding input line inside the editor instead of in a side-by-side output column.

`Wrap input expressions` On (Default) | Off
- Wrap long input expressions onto multiple visual lines while keeping each corresponding output row vertically aligned. When Off, overflowing lines scroll horizontally.

`Truncate answers` On (Default) | Off
- Truncate long answers on the output panel with ellipses (`...`) instead of showing a horizontal scrollbar. Hovering over a truncated answer displays the full value in a tooltip.

`Line numbers` On (Default) | Off
- Show line numbers in the left gutter of the input panel. Clicking a line number above the active line inserts `lineX` at the cursor; clicking a red line number displays the error details for that line.

`Show rulers` On | Off (Default)
- Show horizontal ruler lines across the input and output panels to visually separate each calculation row.

`Line errors` On | Off (Default)
- Show an `Error` link in the output panel whenever a calculation error occurs on a line (in addition to highlighting the line number in red). Clicking `Error` or the red line number opens a dialog with details about the error.

`Syntax highlighting` On (Default) | Off
- Enable syntax highlighting for functions, units, constants, currencies, keywords, line references, variables, numbers, operators, and comments. When Off, all text uses the `Plain` theme color and both `Keyword tooltips` and `Highlight matching brackets` are disabled.

  - `Keyword tooltips` On (Default) | Off
    Display hover tooltips with descriptions, syntax, or live evaluated values when hovering over functions, units, constants, currencies, keywords, variables, and `lineX` references (requires `Syntax highlighting` to be On).

  - `Highlight matching brackets` On (Default) | Off
    When the cursor is next to a parenthesis `()`, square bracket `[]`, or curly brace `{}`, highlight the matching bracket (requires `Syntax highlighting` to be On).

`Autocomplete hints` On (Default) | Off
- Automatically show autocomplete suggestions while typing for built-in functions, units, constants, currencies, keywords, user-defined functions/units, variables, `page("...")` names and exported variables, `formulajs.*` functions, and `DateTime` methods (can also be triggered manually with `Ctrl+Space`).

`Close matching brackets` On (Default) | Off
- Automatically insert matching closing brackets and quotes (`()`, `[]`, `{}`, `""`, `''`) when typed.

### Calculator

#### Output

`Numeric output` Number (Default) | BigNumber | Fraction
- The type of numeric output for functions which cannot determine the numeric type from the inputs. For most functions, the type of output is determined from the input: a number as input will return a number as output, a BigNumber as input returns a BigNumber as output.

  For example, `'2+3'`, `parse('2+3')`, `range('1:10')`, and `unit('5cm')` use the numeric output setting, whereas `sqrt(4)` will always return the number `2` regardless of the setting because the input is a number.

  - `Number` (Default): Standard JavaScript double-precision (`64-bit` floating-point) numbers.
  - `BigNumber`: Arbitrary-precision decimal numbers with higher precision than standard JavaScript numbers. *(Caution: Using `BigNumber` may break function plotting for some expressions, is not compatible with some Math.js functions, and may affect performance.)*
  - `Fraction`: Exact rational numbers stored in terms of a numerator and denominator (e.g. `1/3 + 1/6` outputs `1/2`).

`Matrix type` Matrix (Default) | Array
- The default type of matrix output for functions. Where possible, the type of matrix output from functions is determined from the function input: an Array as input returns an Array, a Matrix as input returns a Matrix. In case of no matrix as input, the type of output is determined by this option. In case of mixed matrix inputs, a Matrix is always returned.

`Precision` (0 - 16) Default 4
- Maximum number of decimal places to display for formatted answers (and the fixed decimal precision when `Notation` is set to `Fixed`).

`Notation` Auto (Default) | Engineering | Exponential | Fixed | Binary | Hexadecimal | Octal
- Numeric notation format for answers:

  - `Auto` (Default): Regular number notation for numbers having an absolute value between the lower and upper exponent bounds, and exponential notation elsewhere. Lower bound is included, upper bound is excluded. For example `123.4` and `1.4e7`.
  - `Engineering`: Always use engineering notation (exponential notation with the exponent selected to be a multiple of 3). For example `123.4e+0` and `14.0e+6`.
  - `Exponential`: Always use exponential notation. For example `1.234e+2` and `1.4e+7`.
  - `Fixed`: Always use regular number notation with the configured `Precision` regardless of the exponent limits.
  - `Binary`, `Hexadecimal`, or `Octal`: Format numbers using binary, hexadecimal, or octal notation. For example `0b1101`, `0x10fe`, and `0o23`.

  - `Lower exponent limit` (-32 - 0) Default -12
    Lower exponent threshold for formatting a value in scientific notation when `Notation` is set to `Auto`.

  - `Upper exponent limit` (0 - 32) Default 12
    Upper exponent threshold for formatting a value in scientific notation when `Notation` is set to `Auto`.

#### Evaluation

`Continue from previous line` On (Default) | Off
- Choose whether a calculation on a new line starting with `+`, `-`, `*`, or `/` (immediately following a non-empty line) should automatically continue from the previous line's answer (`ans`).

`Predictable output` On | Off (Default)
- When On, output type depends only on the input types. When Off (Default), output type can vary depending on input values. For example `sqrt(-4)` returns `complex('2i')` when predictable is Off, and returns `NaN` when On. Predictable output can be needed when programmatically handling the result of a calculation, but can be inconvenient for users when evaluating dynamic equations.

`Calculation timeout (seconds)` (1 - 60) Default 10
- Set the timeout in seconds for long-running calculations before displaying a **Calculation Timeout** dialog for the slow line, where you can choose **Wait** (continue waiting) or **Ignore Line** (cancel the calculation, comment out that line with `// `, and recalculate).

### Format

#### Numbers

`Number format` 1,234.56 (Default) | 1.234,56 | 1 234.56 | 1 234,56
- Set the thousands grouping and decimal separator format used for both input expressions and formatted output answers. When a comma-decimal format (`1.234,56` or `1 234,56`) is selected, comma (`,`) is used as the decimal separator, so you must use a semicolon (`;`) as the argument separator in functions (e.g. `sum(1,5; 2,5)`).

`Mixed input format` On | Off (Default) *(Experimental)*
- Accept all number formats (`1,234.56`, `1.234,56`, `1 234.56`, `1 234,56`) in input expressions while formatting answers with `Number format`. When Off, this adds zero overhead to standard parsing. Because commas can be used as decimal separators, you must use a semicolon (`;`) as the argument separator in functions (e.g. `sum(1,5; 2.5)`). *(Caution: Ambiguous 3-digit values such as `1,234` or `1.234` follow the decimal convention of the selected `Number format` and may be misinterpreted by 1000× when pasting across locales.)*

`Thousands separator` On (Default) | Off
- Show thousands grouping separators in output answers and formatted currency amounts.

  - `Copy with answer` On | Off (Default)
    Choose whether to include the thousands separator when copying answers to the clipboard (requires `Thousands separator` to be On).

#### Dates

`Date format` MM/DD/YYYY (Default) | DD/MM/YYYY | YYYY-MM-DD
- Set the date format used for parsing date literals in date calculations and formatting date outputs (`today`, `now`, and date arithmetic).

`Show day with date` On | Off (Default)
- If On, the abbreviated day of the week is prepended to formatted date outputs when performing date calculations and using keywords such as `today` and `now` (e.g. `Fri, 05/01/2026`).

#### Currency

`Enabled` On (Default) | Off
- Enable exchange rate updates and cross-currency conversions (rates provided by [frankfurter.dev](https://frankfurter.dev)). When Off, currency symbols and ISO codes remain usable as standalone units without exchange-rate conversions.

`Rate update interval` On start (Default) | 1 hour | 3 hours | 6 hours | 12 hours | Manual
- Set how often currency exchange rates are updated in the background, or select `Manual` to update only when clicking the **Update now** refresh button next to the selector (requires `Currency` to be Enabled).

### Sync *(Desktop only)*

`Enable sync` On | Off (Default)
- Enable real-time two-way synchronization between calculation pages and `.num` files in a local folder:
  - Local page edits, creations, renames, and deletions are automatically saved to `.num` files in the sync folder, and external file additions, edits, renames, or deletions in the folder automatically update your pages in Numara.
  - If a `.num` file in the sync folder has different content than an existing local page of the same name when initializing sync, Numara prompts you to **Overwrite Local** or **Sync Local**.
  - If the sync folder is deleted or becomes inaccessible, Numara prompts you to **Disable Sync** or **Select New Folder**.

`Sync folder`
- Click **Choose Folder** (or the current folder path) to select or change the local folder used to synchronize `.num` page files. Right-click the folder path to open it in your system file manager.

### Reset Actions

- **Reset all data**: Clear all user settings, custom theme colors, user-defined functions/units, saved pages, and local storage data.
- **Restore defaults**: Revert all settings and panel widths back to their default values (with a **Keep sync enabled** option when folder sync is active).
- **Reset window size** *(Desktop only)*: Restore the application window to its default dimensions when resized.
