<html>
<body>
<!--StartFragment--><html><head></head><body>
<h1>🧬 Add Environment Variables to Your Add-on (via <code inline="">config.yaml</code>)</h1>
<p>This add-on allows you to inject <strong>custom environment variables</strong> simply by editing a YAML file.<br>
Perfect for setting things like:</p>
<ul>
<li>
<p><code inline="">TZ</code> (timezone)</p>
</li>
<li>
<p>API keys</p>
</li>
<li>
<p>Custom settings for scripts or services inside the container</p>
</li>
</ul>
<hr>
<h2>🔧 How it works</h2>
<p>When the add-on starts:</p>
<ol>
<li>
<p>It looks for a file called <code inline="">config.yaml</code></p>
</li>
<li>
<p>If the file doesn't exist, it creates one for you (using a template)</p>
</li>
<li>
<p>If it exists and contains valid lines, the add-on:</p>
<ul>
<li>
<p>Validates it (YAML format)</p>
</li>
<li>
<p>Parses the variables</p>
</li>
<li>
<p>Automatically <strong>exports</strong> them into:</p>
<ul>
<li>
<p>The container environment</p>
</li>
<li>
<p>Python scripts</p>
</li>
<li>
<p>Bash scripts</p>
</li>
<li>
<p>S6 system (used for process management)</p>
</li>
<li>
<p><code inline="">~/.bashrc</code>, <code inline="">.env</code>, <code inline="">/etc/environment</code>...</p>
</li>
</ul>
</li>
</ul>
</li>
</ol>
<p>✅ The variables are accessible anywhere inside the container<br>
✅ <code inline="">!secret</code> values from your <code inline="">secrets.yaml</code> are also supported</p>
<hr>
<h2>📁 Where to edit <code inline="">config.yaml</code></h2>
<p>After starting the add-on, check the <strong>Logs</strong>. You’ll see a message like:</p>
<pre><code>Load environment variables from /addon_configs/addon_slug/config.yaml if existing
</code></pre>
<p>That’s the file you need to edit. You can do so using:</p>
<ul>
<li>
<p><a href="https://github.com/alexbelgium/hassio-addons/tree/master/filebrowser">Filebrowser add-on</a></p>
</li>
<li>
<p><a href="https://github.com/alexbelgium/hassio-addons/tree/master/cloudcommander">CloudCommander add-on</a></p>
</li>
</ul>
<h3>Typical paths:</h3>

Install type | Path
-- | --
Home Assistant OS | /addon_configs/addon_slug/config.yaml
Legacy Supervisor | /config/addons_config/addon_slug/config.yaml


<hr>
<h2>🔗 Resources</h2>
<ul>
<li>
<p>🧪 Validate your file: <a href="https://www.yamllint.com/">https://www.yamllint.com/</a></p>
</li>
<li>
<p>📄 Example template: <a href="https://github.com/alexbelgium/hassio-addons/blob/master/.templates/config.template">config.template</a></p>
</li>
<li>
<p>📚 More info: <a href="https://github.com/alexbelgium/hassio-addons/wiki/Addons-feature:-add-env-variables">Wiki – Addons feature: add env variables</a></p>
</li>
</ul>
<hr>
<p>That’s it! Once your <code inline="">config.yaml</code> is ready and valid, just restart the add-on — the environment will be loaded and ready to use.</p></body></html><!--EndFragment-->
</body>
</html>Here is a **cleaned-up, user-friendly version** of the guide for the `config.yaml`-based environment variable injection feature in your add-ons. It's structured consistently with your other wiki pages, beginner-friendly, and includes key behaviors of the script:

---

# 🧬 Add Environment Variables to Your Add-on (via `config.yaml`)

This add-on allows you to inject **custom environment variables** simply by editing a YAML file.
Perfect for setting things like:

* `TZ` (timezone)
* API keys
* Custom settings for scripts or services inside the container

---

## 🔧 How it works

When the add-on starts:

1. It looks for a file called `config.yaml`
2. If the file doesn't exist, it creates one for you (using a template)
3. If it exists and contains valid lines, the add-on:

   * Validates it (YAML format)
   * Parses the variables
   * Automatically **exports** them into:

     * The container environment
     * Python scripts
     * Bash scripts
     * S6 system (used for process management)
     * `~/.bashrc`, `.env`, `/etc/environment`...

✅ The variables are accessible anywhere inside the container
✅ `!secret` values from your `secrets.yaml` are also supported

---

## 📁 Where to edit `config.yaml`

After starting the add-on, check the **Logs**. You’ll see a message like:

```
Load environment variables from /addon_configs/addon_slug/config.yaml if existing
```

That’s the file you need to edit. You can do so using:

* [[Filebrowser add-on](https://github.com/alexbelgium/hassio-addons/tree/master/filebrowser)](https://github.com/alexbelgium/hassio-addons/tree/master/filebrowser)
* [[CloudCommander add-on](https://github.com/alexbelgium/hassio-addons/tree/master/cloudcommander)](https://github.com/alexbelgium/hassio-addons/tree/master/cloudcommander)

### Typical paths:

| Install type      | Path                                           |
| ----------------- | ---------------------------------------------- |
| Home Assistant OS | `/addon_configs/addon_slug/config.yaml`        |
| Legacy Supervisor | `/config/addons_config/addon_slug/config.yaml` |

You can also override the path by setting `CONFIG_LOCATION` in the add-on settings.

> 🔒 Only paths in `/share`, `/config`, or `/data` are allowed for security reasons.

---

## ✍️ How to write your variables

The format is simple YAML:

```yaml
TZ: Europe/Brussels
API_KEY: abcdef12345
DEBUG: "true"
```

* Keys must be alphanumeric (no spaces).
* Values **must be quoted** if they contain special characters.
* You can reference secrets:

```yaml
API_SECRET: !secret my_api_secret
```

This will be resolved using your main `secrets.yaml` file.

---

## 🧪 Validate your YAML

To be safe, check your file on [[yamllint.com](https://www.yamllint.com/)](https://www.yamllint.com/) before restarting the add-on.

If the format is incorrect:

* The add-on will not apply any variables.
* Errors will be shown in the logs with helpful hints.

---

## ✅ Example

Create `/addon_configs/my_addon/config.yaml` with:

```yaml
TZ: Europe/Paris
USERNAME: admin
PASSWORD: !secret my_password
ENABLE_FEATURE: "true"
```

Then define `my_password` in your `/config/secrets.yaml`:

```yaml
my_password: s3cretvalue
```

After restarting the add-on, all variables will be available globally inside it.

---

## 🪄 What happens behind the scenes

For each valid line:

* The variable is `export`ed into the current session
* Also saved to:

  * `/etc/environment` → global shell access
  * `.env` file → for scripts and tools
  * Python via `os.environ` injection
  * Bash startup: added to `~/.bashrc`
  * S6-managed services get updated

---

## 🧹 What it won’t do

* This runs **only once at startup**
* It will **not watch or reapply changes live**
* It won’t apply to **other** add-ons (each add-on must be configured individually)

---

## 📌 Summary

| Feature                              | Supported |
| ------------------------------------ | --------- |
| Use config.yaml to add variables     | ✅         |
| Use secrets via `!secret`            | ✅         |
| Automatic template creation          | ✅         |
| Full export to shell/env/bash/Python | ✅         |
| Safe paths only (`/config`, etc.)    | ✅         |
| YAML format validation               | ✅         |

---

## 🔗 Resources

* 🧪 Validate your file: [https://www.yamllint.com/](https://www.yamllint.com/)
* 📄 Example template: [[config.template](https://github.com/alexbelgium/hassio-addons/blob/master/.templates/config.template)](https://github.com/alexbelgium/hassio-addons/blob/master/.templates/config.template)
* 📚 More info: [[Wiki – Addons feature: add env variables](https://github.com/alexbelgium/hassio-addons/wiki/Addons-feature:-add-env-variables)](https://github.com/alexbelgium/hassio-addons/wiki/Addons-feature:-add-env-variables)

---

That’s it! Once your `config.yaml` is ready and valid, just restart the add-on — the environment will be loaded and ready to use.