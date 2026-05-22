# Dynamic Values & Smart Dates

Beyond standard environment variables (`{{var}}`), Vetch has a powerful engine for generating dynamic data on the fly. This is incredibly useful for testing APIs that require unique emails, names, or specific timestamps on every request.

Dynamic values are prefixed with a `$` sign: `{{$value_name}}`.

## Custom Generated Templates

Vetch does not ship with a hardcoded list of built-in fakes. Instead, the generation of fake data is entirely controlled by you through **Custom Templates**. 

You define the exact format of the dynamic data you need, and Vetch will generate a brand new, unique value matching that format every single time you hit Send.

### Creating a Template
To set up a dynamic value:
1. Open the **Generated Values** view (via the left sidebar).
2. Click **Add Value**.
3. Give it a key (e.g., `my_custom_id`).
4. Provide a template format using the underlying Faker engine (e.g., `USR-{{$number.number:1000,9999}}` or `{{$internet.email}}`).
5. Now you can use `{{$my_custom_id}}` anywhere in your requests (URL, Headers, Body)!

> [!TIP]
> **Available Tokens**
> Vetch's fake data engine is powered by the `gofakeit` library under the hood. You can find the complete, extensive list of available template tokens (for names, addresses, credit cards, UUIDs, and more) in the official [gofakeit documentation](https://github.com/brianvoe/gofakeit).
## Smart Dates

Sometimes you need a date that is relative to right now. Vetch provides a robust Smart Date engine via the `{{$time:...}}` syntax.

The syntax is chainable, separated by colons `:`.

### Base Times
- `{{$time:now}}` - The current local time.
- `{{$time:utc}}` - The current UTC time.
- `{{$time:today}}` - The start of today (midnight).
- `{{$time:tomorrow}}` - The start of tomorrow.
- `{{$time:yesterday}}` - The start of yesterday.
- `{{$time:random}}` - A random date.

### Modifiers
You can chain modifiers to adjust the base time:
- `...:startOfMonth`
- `...:endOfWeek`
- `...:add:5:days`
- `...:sub:2:business_days`

### Formatting
If the very last part of your chain isn't a recognized command, Vetch treats it as a custom format string.

### Putting it Together
- "Next Friday at midnight": `{{$time:now:startOfWeek:add:4:days:YYYY-MM-DD HH:mm:ss}}`
- "Two months ago (ISO format)": `{{$time:utc:sub:2:months:iso}}`
- "Unix Timestamp in milliseconds": `{{$time:now:x}}`

This eliminates the need to write pre-request scripts just to generate timestamps!
