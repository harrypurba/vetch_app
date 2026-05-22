# Environments and Variables

When testing APIs, you often need to switch between different setups—for example, testing against your `Local` server versus your `Production` server. Vetch makes this easy with Environments.

## What is an Environment?

An Environment is a collection of key-value pairs (variables). 

You can view and manage your environments by clicking the **Environments** tab in the left sidebar.

## Using Variables

Once you have an active environment, you can use its variables anywhere in your requests (URL, Headers, Body) by wrapping the key in double curly braces: `{{variable_name}}`.

**Example:**
If your environment has a variable `base_url` set to `https://api.example.com`:
- Setting your request URL to `{{base_url}}/users` 
- Vetch will automatically convert this to `https://api.example.com/users` when you hit Send.

## Selecting an Execution Environment

To actually use an environment's variables during a request, you must select it as your **Execution Environment**.
Use the dropdown in the top right corner of the app to select which environment is currently active.

## Forking & Syncing Environments

Vetch has a unique feature designed for teams and safe experimentation: **Environment Forking**.

If you want to make changes to a shared "Staging" environment without messing it up for others, you can **Fork** it.
1. Right-click an environment and select **Fork**.
2. A new environment will be created with all the same variables.
3. You can safely change values in your fork.

**Pulling Changes**
If someone adds a new variable to the original "Staging" environment, your fork doesn't become obsolete.
1. Right-click your forked environment and select **Pull Changes**.
2. Vetch will fetch any new or updated variables from the original parent and merge them into your fork, while preserving any local overrides you've made!


