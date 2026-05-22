# Authentication

Vetch provides a streamlined way to handle API authentication, ensuring that you don't have to manually copy and paste tokens into every single request.

## Supported Authentication Types

You can configure authentication by opening the **Authorization** tab on any Request or Collection. Vetch natively supports:

1. **No Authentication**: The request will be sent without any authorization headers.
2. **Bearer Token**: You provide a token (e.g., `{{my_token}}`), and Vetch will automatically inject the `Authorization: Bearer <token>` header into your request when sent.
3. **Inherit Auth from Parent**: The request will dynamically inherit its authentication settings from the folder/collection it lives inside.

## Auth Inheritance

The most powerful way to manage authentication in Vetch is through **Inheritance**. 

Instead of configuring a Bearer Token on 50 different requests, you can configure it once at the root:
1. Select the **Collection** that contains your requests.
2. Go to the Collection's **Authorization** tab.
3. Set the type to **Bearer Token** and provide your token (or an environment variable like `{{auth_token}}`).
4. Ensure all requests inside that collection have their Authorization set to **Inherit Auth from Parent** (this is the default).

When you send a request, Vetch traverses up the tree. If a request is set to Inherit, it will look at its parent folder. If the parent folder is also set to Inherit, it will keep going up until it finds the first Collection that has a specific Authentication type configured, and apply it instantly!
