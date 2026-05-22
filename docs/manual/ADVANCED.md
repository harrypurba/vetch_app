# Advanced Features

Vetch includes several advanced features designed to speed up your workflow and keep your data safe.

## Cloud Sync (Google Drive)

Because Vetch is local-first, your data (Collections, Environments, Scripts) lives entirely on your own computer. 

To ensure you never lose your data, or to sync it across multiple computers, Vetch offers a built-in **Google Drive Sync**.

1. Click on the user profile icon in the bottom left corner.
2. Sign in with your Google account.
3. Once authenticated, you can click **Backup to Drive** to securely upload an encrypted snapshot of your database to your personal Google Drive (in a dedicated app-data folder invisible to other apps).
4. On a new computer, simply log in and click **Restore from Drive** to instantly pull down your workspace.

*Note: Vetch never sends your data to any third-party servers. The backup goes directly from your local machine to your own Google Drive.*

## Request History

Have you ever tweaked a request, hit send, and immediately wished you could see the response from the previous run?

Vetch automatically saves a history of your requests. Every time you hit Send, the response is saved. 

- To view past responses, click the **History** tab in the Response section (next to Headers and Body).
- Vetch automatically prunes this list to the **last 50 runs** per request, ensuring your database stays lean and fast.

## Global Find and Replace

When an API changes—like a domain name shift or a widespread variable rename—updating hundreds of requests manually is painful.

Vetch includes a powerful **Find and Replace** panel.

1. Click the **Search** icon (or use the `Ctrl+F` / `Cmd+F` shortcut) to open the Bottom Panel in Find & Replace mode.
2. Enter your search term. Vetch will instantly scan all Collections, Requests, URLs, Headers, and Scripts.
3. You can click on any result to jump straight to that request, or use the Replace feature to update them all in bulk.
