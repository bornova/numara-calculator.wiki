In addition to all [constants](https://mathjs.org/docs/reference/constants.html), [functions](https://mathjs.org/docs/reference/functions.html), and [units](https://mathjs.org/docs/datatypes/units.html) provided by Math.js, the following functionalities are provided:

### Variables and data structures

You can assign numbers, units, currencies, strings, dates, objects, arrays, and matrices to variables and reference them on subsequent lines. Variable names also support Unicode letters (including accented and non-Latin characters such as `ücret` or `π_val`):

    price = $25                   | $25.00
    qty = 4                       | 4
    price * qty                   | $100.00
    item = { w: 10 cm, h: 5 cm }  | {"w": 10 cm, "h": 5 cm}
    item.w * item.h               | 50 cm^2
    π_val = 10                    | 10

### Shortcut keywords

`ans` or `_` Returns the answer from the previous calculated line.

`total` Totals all numeric (or compatible unit) values up to this keyword.

`subtotal` Totals numeric (or compatible unit) values within a calculation block after a blank line.

`avg` Averages all numeric (or compatible unit) values up to this keyword.

`subavg` Averages numeric (or compatible unit) values within a calculation block after a blank line.

`lineX` Returns the answer from a specific line, where `X` is the line number. Ex. `line4` returns the answer from line 4. Clicking a line number in the gutter (above the active line) inserts `lineX` at the cursor.

`today` Returns today's date.

`now` Returns today's date and time.

> `total`, `subtotal`, `avg`, and `subavg` can also be used inside larger expressions (e.g. `total * 1.15` or `subtotal + 10%`).

### Percentage calculations

Numara supports natural percentage expressions, percentage offsets on numbers/variables/units, and percentage ratio queries:

    10% of 100                    | 10
    100 + 20%                     | 120
    100 - 20%                     | 80
    15% of (50 + 50)              | 15
    20 as % of 80                 | 25%
    30 is what % of 120           | 25%
    0.25 in %                     | 25%

### Number base conversions

You can enter binary (`0b`), octal (`0o`), and hexadecimal (`0x`) literals and convert expressions to another base using `in` or `to` followed by `bin`, `oct`, or `hex`:

    255 in hex                    | 0xff
    10 in bin                     | 0b1010
    64 to oct                     | 0o100
    0xff + 0b1010                 | 265

### Simple date calculations

Numara allows you to do simple date additions and subtractions such as `today + 3 weeks`, `now + 36 hours`, or chained durations like `today + 1 year + 2 months - 3 days`. You can also add or subtract durations from a specific date (or date variable) such as `7/31/2023 + 4 days`, or subtract two dates to find the duration between them (e.g. `01/20/2026 - 01/15/2026` outputs `5 days`, and `01/20/2026 - 01/15/2026 in hours` outputs `120 hours`), where the date matches your configured **Date format** setting (`MM/DD/YYYY`, `DD/MM/YYYY`, or `YYYY-MM-DD`). Supported duration units include `millisecond`, `second`, `minute`, `hour`, `day`, `week`, `month`, `quarter`, `year`, `decade`, `century` (`centuries`), and `millennium` (`millennia`). If a date is entered without a duration operator or second date, the expression is evaluated as division (e.g. `7 / 31 / 2023`).

### Function plotting

When an expression is entered as a single-variable function such as `f(x) = 2x^2 + 3x - 5`, Numara outputs a plot button on the output panel. Clicking the button displays an interactive plot in a dialog where you can:

- Toggle function chips in the header to overlay and compare multiple functions from the current page on the same graph.
- Pan and zoom the viewport, or click **Reset View** to restore the initial view.
- Toggle **Cross** (crosshair lines), **Derivative** (first derivative curve and slope tooltip), and **Grid**.
- Open **Axis Settings** to configure **X-Axis Precision** (`0 - 16`), toggle **Auto Range** (which automatically scales around roots, vertices, and intersections), or set custom `x` and `y` axis domain bounds.
- Click **Export SVG** to download the plot as an `.svg` file.

Plot functions can also reference numeric variables defined earlier on the page (e.g. `a = 2` followed by `f(x) = a * x^2`).

### Currency calculations

Currency symbols (`$`, `€`, `£`, `¥`, `₹`, `₩`, `₽`, `₺`, `R$`, `₪`, `₱`, `฿`, `₫`, `₴`, `₦`, `zł`, `Kč`, `₿`, etc.) and three-letter ISO currency codes (case-insensitive) work as calculation units (e.g. `$10 + $5`, `100 EUR + 50 EUR`, or `25 hours * $50/hr`). When **Currency** is enabled in settings, Numara fetches exchange rates from [frankfurter.dev](https://frankfurter.dev) so you can convert between currencies such as `1 usd to eur`, `$10 to EUR`, `10 € to USD`, and `R$50 to USD`. When disabled, rate fetching and cross-currency conversions are turned off while currency symbols and codes remain usable as standalone units.

### Commenting

Any text starting with `//` or `#` will be treated as a comment. You can comment an entire line:

    // This is a comment line
    # So is this

Or add comments to the end of an expression:

    1 + 2 // Add 1 and 2          | 3
    1 + 2 # Add 1 and 2           | 3

### Line labels

You can prefix any line with a descriptive label followed by a colon `:`. Numara ignores the label and evaluates the expression after the colon:

    Rent: 1200                    | 1200
    Food: 300                     | 300
    total                         | 1500

### Collapsible sections

Lines starting with Markdown-style headings (`# Heading`, `## Subheading`, up to `######`, or `// # Heading`) define collapsible sections in the editor. Clicking the fold arrow in the gutter (or pressing `Ctrl+Q`) collapses or expands all lines under the heading until the next heading of equal or higher level, or until an explicit end-of-section marker (`#`, `#!`, or `// #!`).

### Selection statistics

Selecting multiple lines in the editor automatically displays live summary statistics (**Sum**, **Avg**, and **Count**) in the bottom status bar for numeric answers in the selection. Clicking the statistics summary copies the sum to the clipboard.

### Pages and cross-page references

Numara supports multiple calculation pages accessible from the page list or as horizontal tabs in the bottom bar (when **Page list position** is set to `Tabs`):

- Create new pages using the **New page** button, rename pages inline (via the rename button, by double-clicking a page in the page list, or by double-clicking/right-clicking a page tab), and duplicate or delete pages.
- Sort pages by date (`Older to newer`, `Newer to older`) or alphabetically (`A to Z`, `Z to A`) in the page list, or reorder them via drag-and-drop in both the page list and page tabs.
- Each page preserves its own undo/redo history, cursor position, and folded sections when switching pages.
- Copy or print page calculations, and import/export `.num` files in the desktop app.

You can import variables from another page using the `page()` function (with autocomplete support for both page names and exported page variables):

    r = page("Rates")             | Rates
    6 * r.hourly * (1 + r.gst)    | 535.5
    page("Rates").hourly * 2      | 170

Clicking the page name in the output panel opens that page directly, and hovering over it displays the count and names of its exported variables.

### User defined functions and units

#### Functions

Custom functions, constants, and objects can be added and managed in the **User Defined Functions & Units** dialog under the **Functions** tab (or switched to **Code** view to write definitions in v7-style JavaScript object syntax, which is synced with **Form** view and remembered across sessions):

- **Name**: Identifier for the function, constant, or object (e.g. `xyz`, `myConstant`, or `rates`).
- **Parameters** *(optional)*: Comma-separated parameter names for functions (e.g. `x, y, z`). Leave blank for constants or objects (or enter `()` for zero-argument functions).
- **Expression or multi-line JS body**: A single expression (e.g. `x + y + z`, `123`, or `{ base: 300, bonus: 1.25 }`) or a multi-line JavaScript function body (e.g. `return x + y + z`).

For example, with `xyz(x, y, z) = x + y + z`, `myConstant = 123`, and `rates = { base: 300, bonus: 1.25 }`, `xyz(1, 2, 3)` outputs `6`, `myConstant` outputs `123`, and `rates.base * rates.bonus` outputs `375`. User-defined functions also have access to all Math.js functions and constants directly (e.g. `sum(x, y)`) or via `math`, as well as `luxon` (`DateTime`), `nerdamer`, and `formulajs` in their scope. Saved items can be edited (by clicking the edit icon or double-clicking the item) or deleted from the list.

#### Units

Custom units can be added and managed under the **Units** tab (in either **Form** or **Code** view):

- **Unit name**: Identifier for the unit (e.g. `xunit`).
- **Definition**: Base unit definition (e.g. `12 foot`).
- **Aliases** *(optional)*: Comma-separated alternative names for the unit (e.g. `xunits, xu`).
- **Prefixes**: Unit prefix support (`None`, `Short (k, M, G...)`, `Long (kilo, mega...)`, `Binary short (Ki, Mi...)`, or `Binary long (kibi, mebi...)`).

For example, defining `xunit` as `12 foot` allows you to write `5 xunit to ft`, which outputs `60 ft`.

More information on creating units can be found here: [Math.js User-Defined Units](https://mathjs.org/docs/datatypes/units.html#userdefined-units)

### Find and replace

Click **Search** in the menu or press `Cmd/Ctrl+F` to open the search panel, or `Cmd+Alt+F` (macOS) / `Ctrl+H` (Windows/Linux) to open Find and Replace. The search panel supports both plain text and regular expression queries (e.g. `/\d+/i`).

### Offline web app (PWA) and desktop updates

- **Progressive Web App (PWA)**: The web app at [numara.io](https://numara.io) can be installed to your desktop or home screen and works offline via a service worker.
- **Automatic desktop updates**: The desktop app automatically checks for updates in the background and displays a notification indicator dot in the bottom bar when a new version is available, with a one-click **Update** / **Install Now** option in the menu and **About** dialog.

## 3rd Party Library Integration

### Formula.js
- Numara can process Excel functions based on the [formulajs](https://github.com/formulajs/formulajs) library. For more information about available functions, please visit [https://formulajs.info](https://formulajs.info)

  Example:
  ```javascript
  formulajs.ABS(-2)    // 2
  ```

### Nerdamer
- Numara can process [Nerdamer](https://nerdamer.com/) functions for symbolic math expression evaluation support. For more information about Nerdamer, please visit [https://nerdamer.com/](https://nerdamer.com/)

  Example:
  ```javascript
  nerdamer.solve("x^3-10x^2+31x-30", "x")    // [3,5,2]
  ```

### Luxon
- Numara integrates [Luxon](https://moment.github.io/luxon/) via the `DateTime` object for advanced date and time parsing, formatting, and manipulation.

  Example:
  ```javascript
  DateTime.fromISO("2026-05-01").plus({ days: 5 }).toFormat("yyyy-MM-dd")    // 2026-05-06
  ```
