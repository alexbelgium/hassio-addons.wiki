## Add environment variables to your add-on

The `env_vars` option in each add-on lets you provide extra environment variables to the container without modifying the underlying image.

1. Open **Settings → Add-ons → Your add-on → Configuration**.
2. Locate the **env_vars** option and click **Add item**.
3. Enter a `name` for the variable (uppercase or lowercase letters, digits, and underscores are accepted).
4. Enter the `value` exactly as it should be exposed inside the container.
5. Repeat for each variable you need, then click **Save** and restart the add-on.

### Tips
- Quote values that contain special characters or spaces (e.g., `"my value"`).
- Avoid adding secrets in plain text when possible; prefer Home Assistant secrets (`!secret MY_VAR`) to keep sensitive data in `secrets.yaml`.
- Variables you define here override any defaults baked into the container image.
- If a change doesn’t seem to take effect, double-check for leading/trailing spaces and restart the add-on once more.

With `env_vars`, you can quickly tune application behavior—for example, pointing the add-on at an alternate database host or enabling optional features—without rebuilding the image.