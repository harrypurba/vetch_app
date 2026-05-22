# Scripting API

Vetch includes a powerful Javascript engine that allows you to run code before a request is sent (**Pre-request Script**) and after a response is received (**Post-request Script**).

Scripts can be written at the **Request** level or the **Collection** level. If placed on a Collection, the script will run for *every* request inside that collection.

When a request is sent, Vetch executes scripts top-to-bottom recursively. It starts by running scripts on the most ascendant (root) collection, cascades down through any nested sub-collections, and finally executes the script directly attached to the Request itself.

## The `v` Object

All scripts have access to a global `v` object, which acts as the bridge between your Javascript and Vetch's core engine.

### `v.env`
Manage environment variables dynamically.
- `v.env.Get("key")` - Returns the value of a variable.
- `v.env.Set("key", "value")` - Sets a variable. This instantly saves to the database!

### `v.request`
Modify the outgoing HTTP request.
- `v.request.Method` - Get or set the HTTP method.
- `v.request.Url.SetPath("/new-path")` - Modify the URL.
- `v.request.Headers.Set("Authorization", "Bearer token")` - Add or update a header.
- `v.request.Body.Update(JSON.stringify(data))` - Overwrite the request body.

### `v.response`
*Only available in Post-request scripts.*
Read the incoming HTTP response.
- `v.response.Code` - The HTTP status code (e.g., 200, 404).
- `v.response.Text()` - The raw response body as a string.
- `v.response.Json()` - The response body parsed as a Javascript Object.

### `v.crypto`
Vetch provides a full suite of native cryptographic functions, so you don't need to import external libraries to generate auth signatures.
- **Hashing**: `v.crypto.hash.Sha256("data", "hex")`, `v.crypto.hash.HmacSha256("data", "secret", "base64")`
- **Encoding**: `v.crypto.enc.Base64Encode("data")`
- **AES**: `v.crypto.aes.Encrypt("data", "key", {iv: "iv", format: "base64"})`
- **JWT**: `v.crypto.jwt.Sign(payloadObj, "secret", "HS256")`
- **Utilities**: `v.crypto.util.RandomHex(16)`

### `v.time`
Advanced date manipulation.
- `v.time.Now().Format("YYYY-MM-DD")`
- `v.time.UtcNow().StartOfDay().Add(2, "days").Format("iso")`

### `console`
You can log data to Vetch's built-in console (visible in the Bottom Panel).
- `console.Log("Hello world")`
- `console.Warning("Watch out")`
- `console.Error("Something broke")`

### `v.execution`
- `v.execution.SkipRequest()` - Call this in a Pre-request script. It immediately halts the execution pipeline. No HTTP request will be sent. Useful for caching logic!

## Example: Saving a Token from a Login Request

```javascript
// Post-request script on a Login request
const data = v.response.Json();

if (v.response.Code === 200 && data.token) {
    // Save the token to the active environment
    v.env.Set("auth_token", data.token);
    console.Log("Successfully saved auth token!");
} else {
    console.Error("Failed to login");
}
```

Now, other requests can simply use `Bearer {{auth_token}}` in their Authorization tab!
