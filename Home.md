Welcome to the numara-calculator wiki!

In addition to all [constants](https://mathjs.org/docs/reference/constants.html), [functions](https://mathjs.org/docs/reference/functions.html), and [units](https://mathjs.org/docs/datatypes/units.html) provided by Math.js, following functionalities are provided:

### Shortcut keywords

`ans` Returns the answer from the previous line

`total` Total all numeric values up to this keyword.

`subtotal` Total numeric values within a calculation block after a blank line.

`avg` Average all numeric values up to this keyword

`lineX` Return answer from a specific line, where X is the line number. Ex. Line4 would return the answer from line 4.

`today` Return today's date

`now` Return todays's date and time

### Simple date calculations

Numara allows you to do simple date additions/substractions such as `today + 3 weeks` and `now + 36 hours`. You can also do a date plus/minus a duration such as `7/31/2023 + 4 days` where the date provided must be in user's locale format. If the date is not followed by an operator, the expession is evaluated as 7 divided by 31 divided by 2023.

### Function plotting

When an expression is entered as a function such as `f(x) = 2x^2 + 3x - 5`, Numara will output `Plot` as an answer and clicking the 'Plot' link will display the plot in a dialog.

### Currency calculations

When enabled, Numara imports currency rates from floatrates.com as units and these units can then be used to do currency calculations such as `1 usd to eur` and `25 hours * 50 usd/hr` (1250 usd)

### Commenting

Any text starting with `//` or `#` will be treated as a comment. You cn comment an entiire line:

    // This is a comment line
    # So is this

Or, comments can be added to the end of an expression:

    1 + 2 // Add 1 and 2          | 3
    1 + 2 # Add 1 and 2           | 3

## Numara UI

### App buttons

<svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-eraser"><path d="m7 21-4.3-4.3c-1-1-1-2.5 0-3.4l9.6-9.6c1-1 2.5-1 3.4 0l5.6 5.6c1 1 1 2.5 0 3.4L13 21"/><path d="M22 21H7"/><path d="m5 11 9 9"/></svg> -
Clear all calculations from the panel.

<svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-printer"><polyline points="6 9 6 2 18 2 18 9"/><path d="M6 18H4a2 2 0 0 1-2-2v-5a2 2 0 0 1 2-2h16a2 2 0 0 1 2 2v5a2 2 0 0 1-2 2h-2"/><rect width="12" height="8" x="6" y="14"/></svg> -
Send calculations to printer.

<svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy"><rect width="14" height="14" x="8" y="8" rx="2" ry="2"/><path d="M4 16c-1.1 0-2-.9-2-2V4c0-1.1.9-2 2-2h10c1.1 0 2 .9 2 2"/></svg> -
Copy all calculations with answers to clipboard.

<svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-save"><path d="M19 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11l5 5v11a2 2 0 0 1-2 2z"/><polyline points="17 21 17 13 7 13 7 21"/><polyline points="7 3 7 8 15 8"/></svg> -
Save calculations internally on localStorage so they can be recalled a later time. Also allows to export the calculations to be saved on user's local drive (desktop app only).

<svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-folder"><path d="M4 20h16a2 2 0 0 0 2-2V8a2 2 0 0 0-2-2h-7.93a2 2 0 0 1-1.66-.9l-.82-1.2A2 2 0 0 0 7.93 3H4a2 2 0 0 0-2 2v13c0 1.1.9 2 2 2Z"/></svg> -
Open calculations which are saved internally in localStorage. Also allows to import calculations from a previously exported file from user's local drive (desktop app only).

<svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-braces"><path d="M8 3H7a2 2 0 0 0-2 2v5a2 2 0 0 1-2 2 2 2 0 0 1 2 2v5c0 1.1.9 2 2 2h1"/><path d="M16 21h1a2 2 0 0 0 2-2v-5c0-1.1.9-2 2-2a2 2 0 0 1-2-2V5a2 2 0 0 0-2-2h-1"/></svg> -
User defined functions and units.

<svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-settings"><path d="M12.22 2h-.44a2 2 0 0 0-2 2v.18a2 2 0 0 1-1 1.73l-.43.25a2 2 0 0 1-2 0l-.15-.08a2 2 0 0 0-2.73.73l-.22.38a2 2 0 0 0 .73 2.73l.15.1a2 2 0 0 1 1 1.72v.51a2 2 0 0 1-1 1.74l-.15.09a2 2 0 0 0-.73 2.73l.22.38a2 2 0 0 0 2.73.73l.15-.08a2 2 0 0 1 2 0l.43.25a2 2 0 0 1 1 1.73V20a2 2 0 0 0 2 2h.44a2 2 0 0 0 2-2v-.18a2 2 0 0 1 1-1.73l.43-.25a2 2 0 0 1 2 0l.15.08a2 2 0 0 0 2.73-.73l.22-.39a2 2 0 0 0-.73-2.73l-.15-.08a2 2 0 0 1-1-1.74v-.5a2 2 0 0 1 1-1.74l.15-.09a2 2 0 0 0 .73-2.73l-.22-.38a2 2 0 0 0-2.73-.73l-.15.08a2 2 0 0 1-2 0l-.43-.25a2 2 0 0 1-1-1.73V4a2 2 0 0 0-2-2z"/><circle cx="12" cy="12" r="3"/></svg> -
Open app settings dialog.

<svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-info"><circle cx="12" cy="12" r="10"/><path d="M12 16v-4"/><path d="M12 8h.01"/></svg> -
Shows information about Numara such as version information and related links.
App update information is also displayed here. If an update is available, the update status will be displayed in this dialog.

### Panel divider

Verticle line that separates input values from the answers. It can be dragged left/right to reposition or turned off completely in Settings which will align the answers to the right.

### User defined functions and units

#### Functions

Custom functions can be defined to be used in the calculator. Each custom function must be a typed as an object (name: function | value) and separated by a comma `,`

    xyz: (x, y, z) => {
      return x+y+z
    },
    test: 123,

Above examples can be then used in Numara where `xyz(1, 2, 3)` outputs `6` and `test` outputs `123`

#### Units

Custom units can be defined to be used in the calculator. Each custom unit must be a typed as an object (name: unit | unit object) and separated by a comma `,`.

    xunit: 12 foot,

Above examples can be then used in Numara where `5 xunit to ft` outputs `60 ft`

More information on creating units can be found here: [Math.js User-Defined Units](https://mathjs.org/docs/datatypes/units.html#userdefined-units)

## Settings

### Apperance

`Theme` System (Default) | Light | Dark

- Set the app theme.

`Always on top` On | Off (Default)

- Keep Numara on top off all others on the screen.

### Notifications

`Location` Top Left | Top Center | Top Right | Bottom Left | Bottom Center (Default) | Bottom Right

- Set the location of the notification pop up on the screen

`Duration (seconds)` 1 | 3 | 5 | 10 | 30 | Close manually

- Set the duration of the notification pop up on the screen or set to close it manually.

### Typography

`Font size` Tiny | Small | Normal (Default) | Large | X-Large

- Set the font size of the calculation text.

`Font weight` Light | Thin | Normal (Default) | Semi Bold | Bold

- Set the font weight of the calculation text.

`Line height` Tiny | Small | Normal (Default) | Large | X-Large

- Set the height of each calculation line.

### Locale

`User Locale` System (Default) | Chinese (PRC) | English (Canada) | English (UK) | English (US) | French (France) | German (Germany) | Italian (Italy) | Japanese (Japan) | Portuguese (Brazil) | Russian (Russia) | Spanish (Mexico) | Spanish (Spain) | Turkish (Turkey)

- Set the locale of the calculator. The type of decimal place and thousands separator, as well as the display of dates, will match the chosen locale. Choosing `System` will use the user's operating system locale.

`Show day with date` On | Off

- If 'On', the day of the week will be prepended to the date output when performing date calculations and using keywords such as 'today' and 'now'.

`Thousand separator` On | Off

- Choose whether to use thousand seprators for numbers grater than 999.

  - `Copy with answer` On | Off
    Choose whether to include the thousand separator with the copied answer.

### Calculator

`Numeric output` Number | BigNumber | Fraction

- The type of numeric output for functions which cannot determine the numeric type from the inputs. For most functions though, the type of output is determined from the the input: a number as input will return a number as output, a BigNumber as input returns a BigNumber as output.

  For example the functions '2+3', parse('2+3'), range('1:10'), and unit('5cm') use the number configuration setting. But sqrt(4) will always return the number 2 regardless of the number configuration, because the input is a number.

  BigNumbers have higher precision than the default numbers of JavaScript, and Fractions store values in terms of a numerator and denominator.

`Matrix type` Matrix (Default) | Array

- The default type of matrix output for functions. Where possible, the type of matrix output from functions is determined from the function input: An array as input will return an Array, a Matrix as input will return a Matrix. In case of no matrix as input, the type of output is determined by the option matrix. In case of mixed matrix inputs, a matrix will be returned always.

`Precision` (0 - 16) Default 4

- Number of decimal points to display for the answer.

`Upper exponent limit` (0 - 16) Default 12

- Number determining the upper boundary for formatting a value with an exponent.

`Lower exponent limit` (-12 - 0) Default -12

- Number determining the lower boundary for formatting a value with an exponent.

`Always use exponential notation` On | Off (Default)

- Set to always use exponential notation. For example '1.234e+2' and '1.4e+7'

`Predictable output` On | Off (Default)

- When On, output type depends only on the input types. When Off (default), output type can vary depending on input values. For example math.sqrt(-4) returns complex('2i') when predictable is Off, and returns NaN when On. Predictable output can be needed when programmatically handling the result of a calculation, but can be inconvenient for users when evaluating dynamic equations.

`Continue previous line` On (Default) | Off

- Choose whether the calculation on a new line should continue from the previous line.

### Editor

`Syntax highlighting` On (Default) | Off

- Enable syntax highlighting for typed expressions.

`Keyword tooltips` On (Default) | Off

- Display tooltips where available when hovered over keywords such as function names, units, and constants.

`Highlight matching brackets` On (Default) | Off

- When cursor is next to a bracket, highlight the matching bracket.

`Autocomplete hints` On (Default) | Off

- Show autocompletion hints as a list while typing an expression.

`Close matching brackets` On (Default) | Off

- Auto-close brackets and quotes when typed.

`Panel divider` On (Default) | Off

- Show a divider line between input and output panels. When Off, the text will be right aligned on the output panel.

`Line numbers` On (Default) | Off

- Show line numbers for each line on the input panel.

`Rulers` On | Off (Default)

- Show rulers to visually separate each line.

`Line errors` On (Default) | Off

- Show 'Error' in the output panel if a calculation error occurs. User can then click the Error link to see details about the error. This will also highlight the line number red where the error is present.

`Wrap lines (input only)` On (Default) | Off

- This is setting applies to the input panel only. Allows the overflown text to wrap to the next line. Answers on the output panel will always be displayed on a single line.

### Function Plots

`Show cross` On | Off (Default)

- Show a cross that spans the plot area with the mouse pointer.

`Show grid` On | Off (Default)

- Show a grid on the plot area.

### Currency Conversion

`Enabled` On (Default) | Off

- Enable currency conversions. Currency rates are provided by floatrates.com and updates daily (once in 12 hours at 12 AM/PM)
