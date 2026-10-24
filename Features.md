In addition to all [constants](https://mathjs.org/docs/reference/constants.html), [functions](https://mathjs.org/docs/reference/functions.html), and [units](https://mathjs.org/docs/datatypes/units.html) provided by Math.js, the following functionalities are provided:

### Shortcut keywords

`ans` or `_` Returns the answer from the previous calculated line.

`total` Totals all numeric values up to this keyword.

`subtotal` Totals numeric values within a calculation block after a blank line.

`avg` Averages all numeric values up to this keyword.

`subavg` Averages numeric values within a calculation block after a blank line.

`lineX` Returns the answer from a specific line, where `X` is the line number. Ex. `line4` returns the answer from line 4. Clicking a line number in the gutter (above the active line) inserts `lineX` at the cursor.

`today` Returns today's date.

`now` Returns today's date and time.

### Percentage calculations

Numara supports natural percentage expressions in addition to standard arithmetic:

    10% of 100                    | 10
    100 + 20%                     | 120
    100 - 20%                     | 80
    15% of (50 + 50)              | 15

### Simple date calculations

Numara allows you to do simple date additions and subtractions such as `today + 3 weeks` and `now + 36 hours`. You can also add or subtract durations from a specific date such as `7/31/2023 + 4 days`, where the date matches your configured **Date format** setting (`System`, `MM/DD/YYYY`, `DD/MM/YYYY`, or `YYYY-MM-DD`). Supported duration units include `millisecond`, `second`, `minute`, `hour`, `day`, `week`, `month`, `quarter`, `year`, `decade`, `century` (`centuries`), and `millennium` (`millennia`). If a date is entered without a duration operator, the expression is evaluated as division (e.g. `7 / 31 / 2023`).

### Function plotting

When an expression is entered as a single-variable function such as `f(x) = 2x^2 + 3x - 5`, Numara outputs a plot button on the output panel. Clicking the button displays an interactive plot in a dialog where you can:

- Pan and zoom the viewport, or click **Reset View** to restore the initial view.
- Toggle **Cross** (crosshair lines), **Derivative** (first derivative curve and slope tooltip), and **Grid**.
- Open **Axis Settings** to configure **X-Axis Precision** (`0 - 16`), toggle **Auto Range**, or set custom `x` and `y` axis domain bounds.
- Click **Export SVG** to download the plot as an `.svg` file.

Plot functions can also reference numeric variables defined earlier on the page (e.g. `a = 2` followed by `f(x) = a * x^2`).

### Currency calculations

When enabled, Numara fetches exchange rates from [frankfurter.dev](https://frankfurter.dev) and registers currencies as units. You can use three-letter ISO currency codes (case-insensitive) or currency symbols (`$`, `€`, `£`, `¥`, `₽`, `₺`, etc.) in calculations such as `1 usd to eur`, `$10 to EUR`, `10 € to USD`, and `25 hours * $50/hr`.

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

### Pages and cross-page references

Numara supports multiple calculation pages accessible from the sidebar:

- Create, rename (or double-click the page title in the bottom bar), duplicate, and delete pages.
- Sort pages by date (`Older to newer`, `Newer to older`), alphabetically (`A to Z`, `Z to A`), or reorder them via drag-and-drop.
- Copy or print page calculations, and import/export `.num` files in the desktop app.

You can import variables from another page using the `page()` function:

    r = page("Rates")             | Rates
    6 * r.hourly * (1 + r.gst)    | 535.5

Clicking the page name in the output panel opens that page directly, and hovering over it displays the count and names of its exported variables.

### User defined functions and units

#### Functions

Custom functions, constants, and objects can be defined to be used in the calculator. Each entry must be typed as an object property (`name: function | value | object`) and separated by a comma `,`:

    xyz: (x, y, z) => {
      return x + y + z
    },
    myConstant: 123,
    rates: {
      base: 300,
      bonus: 1.25
    }

The above examples can then be used in Numara where `xyz(1, 2, 3)` outputs `6`, `myConstant` outputs `123`, and `rates.base * rates.bonus` outputs `375`. User-defined functions also have access to `math`, `luxon`, `nerdamer`, and `formulajs` in their scope.

#### Units

Custom units can be defined to be used in the calculator. Each custom unit must be typed as an object property (`name: unit | unit object`) and separated by a comma `,`:

    xunit: '12 foot',

The above example can then be used in Numara where `5 xunit to ft` outputs `60 ft`.

More information on creating units can be found here: [Math.js User-Defined Units](https://mathjs.org/docs/datatypes/units.html#userdefined-units)

### Find and replace

Press `Cmd/Ctrl+F` to open the search panel, or `Cmd+Alt+F` (macOS) / `Ctrl+H` (Windows/Linux) to open Find and Replace. The search panel supports both plain text and regular expression queries (e.g. `/\d+/i`).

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
