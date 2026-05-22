# Getting Started with Vetch

Welcome to Vetch! Vetch is a fast, local-first API client designed to help you build, test, and document your HTTP requests. Because Vetch is local-first, your data stays on your machine.

## Core Concepts

Vetch is built around two main concepts: **Collections** and **Requests**.

### Collections
A Collection is like a folder. It groups related requests together. 
But Collections in Vetch are powerful: they can hold **Pre-request Scripts**, **Post-request Scripts**, **Headers**, and **Authorization** details. 
Any Request placed inside a Collection will automatically inherit these settings. You can even nest Collections inside other Collections!

### Requests
A Request represents a single HTTP call to an API. It contains the URL, Method (GET, POST, etc.), Authorization, Headers, and Body.

## Your First Request

1. **Create a Collection**: In the left sidebar, click the `+` icon to create a new Collection. Name it "My First API".
2. **Create a Request**: Hover over your new Collection, click the three-dot menu, and select **Add Request**.
3. **Configure the Request**:
   - Select a method (e.g., `GET`).
   - Enter a URL (e.g., `https://jsonplaceholder.typicode.com/todos/1`).
4. **Send**: Click the **Send** button in the top right.

The response panel (bottom) will immediately display the response from the server, including the status code, time taken, headers, and the JSON body.



## Importing Existing Data

If you are migrating from Postman or another developer's Vetch setup, you don't have to start from scratch.

1. Click the **Import** button in the top left of the workspace.
2. Select either **Postman Collection (v2.1)** or **Vetch Export**.
3. Paste the JSON contents or drag and drop the file.
4. Click Import. Your entire tree of collections, requests, and scripts will instantly appear in the sidebar.

> [!WARNING]
> **Script Compatibility**  
> If you are importing from Postman, be aware that Postman scripts often rely on the `pm.*` global object or `require('CryptoJS')`. These will not work out of the box in Vetch. You will need to adjust your scripts to use Vetch's built-in `v.*` API (like `v.env` and `v.crypto`) for a faster, native experience.

## Exporting Data

If you need to share your work with a teammate or back up a specific folder without using the Google Drive Cloud Sync, you can easily export your data:

1. Right-click on any **Collection** or **Environment** in the sidebar.
2. Select **Export**.
3. Save the `.json` file to your computer.

You can safely share this file; it contains all your requests, scripts, and variables for that specific scope.
