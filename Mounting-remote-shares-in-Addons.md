<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Mounting Network Shares with the Add-on (SMB/CIFS &amp; NFS)</h1>
<p>This add-on can mount <strong>Windows/Samba (SMB/CIFS)</strong> shares and <strong>NFS</strong> exports.<br>
You only need to fill a few options. The add-on will detect the type automatically and choose good defaults.</p>
<hr>
<h2>1) The options you’ll see</h2>

Option | What it is | When to fill it
-- | -- | --
networkdisks | The list of shares you want to mount. Separate items with commas. | Always (at least one entry).
cifsusername | Username for SMB/CIFS shares. | Only if you mount SMB/CIFS. Leave empty for NFS-only.
cifspassword | Password for SMB/CIFS shares. | Only if you mount SMB/CIFS. Leave empty for NFS-only.
cifsdomain | (Optional) Windows domain / workgroup. | If your NAS/AD needs it. Otherwise leave empty.
PUID | (Optional) User ID to use for file ownership on SMB. | Only if you hit permission issues. Otherwise leave empty.
PGID | (Optional) Group ID to use for file ownership on SMB. | Only if you hit permission issues. Otherwise leave empty.


<blockquote>
<p><strong>Tip:</strong> If you don’t know PUID/PGID, leave them blank. Try them <strong>later</strong> only if you can read but not write. Common values to try are <code inline="">0</code> (root) or <code inline="">1000</code> (first user on many systems).</p>
</blockquote>
<hr>
<h2>2) How to write your share paths</h2>
<p>You can mix SMB and NFS in the same list. Separate entries with <strong>commas</strong>.</p>
<ul>
<li>
<p><strong>SMB/CIFS (Windows/Samba)</strong></p>
<ul>
<li>
<p>Format: <code inline="">//SERVER_IP/ShareName</code></p>
</li>
<li>
<p>Example: <code inline="">//192.168.1.10/Media</code></p>
</li>
<li>
<p>Shares with spaces are fine: <code inline="">//192.168.1.10/My Share</code></p>
</li>
</ul>
</li>
<li>
<p><strong>NFS</strong></p>
<ul>
<li>
<p>Format: <code inline="">SERVER_IP:/export/path</code><br>
(You may also use <code inline="">nfs://SERVER_IP:/export/path</code>)</p>
</li>
<li>
<p>Example: <code inline="">192.168.1.20:/export/photos</code></p>
</li>
</ul>
</li>
</ul>
<p><strong>Good combined example (no spaces around commas):</strong></p>
<pre><code>networkdisks: //192.168.1.10/Media,//192.168.1.11/Backups,192.168.1.20:/export/photos
</code></pre>
<hr>
<h2>3) Quick recipes (copy–paste)</h2>
<h3>A) Only SMB/CIFS</h3>
<pre><code class="language-yaml">networkdisks: //192.168.1.10/Media,//192.168.1.11/My Share
cifsusername: your_user
cifspassword: your_password
cifsdomain: ""      # optional
PUID: ""            # optional
PGID: ""            # optional
</code></pre>
<h3>B) Only NFS</h3>
<pre><code class="language-yaml">networkdisks: 192.168.1.20:/export/photos
cifsusername: ""
cifspassword: ""
cifsdomain: ""
PUID: ""
PGID: ""
</code></pre>
<h3>C) Mixed (SMB + NFS)</h3>
<pre><code class="language-yaml">networkdisks: //192.168.1.10/Media,192.168.1.20:/export/photos
cifsusername: your_user
cifspassword: your_password
cifsdomain: ""   # optional
PUID: ""         # optional
PGID: ""         # optional
</code></pre>
<hr>
<h2>4) Where will my shares appear?</h2>
<p>Each share is mounted under:</p>
<pre><code>/mnt/&lt;name&gt;
</code></pre>
<ul>
<li>
<p><code inline="">&lt;name&gt;</code> is the <strong>last part</strong> of your path.</p>
<ul>
<li>
<p>Example: <code inline="">//192.168.1.10/Media</code> → <code inline="">/mnt/Media</code></p>
</li>
<li>
<p>Example: <code inline="">192.168.1.20:/export/photos</code> → <code inline="">/mnt/photos</code></p>
</li>
</ul>
</li>
<li>
<p>Make sure each share ends with a <strong>different name</strong>, otherwise they’ll collide.</p>
</li>
</ul>
<hr>
<h2>5) What the add-on does for you (automatic behavior)</h2>
<ul>
<li>
<p><strong>Detects SMB vs NFS</strong> from what you write in <code inline="">networkdisks</code>.</p>
</li>
<li>
<p><strong>SMB/CIFS</strong></p>
<ul>
<li>
<p>Tries modern SMB versions first; falls back if needed.</p>
</li>
<li>
<p>Tries several security modes automatically.</p>
</li>
<li>
<p>Uses your <code inline="">cifsusername</code> / <code inline="">cifspassword</code> (and <code inline="">cifsdomain</code> if set).</p>
</li>
<li>
<p>If it can mount but not write, it retries with a known fix (<code inline="">noserverino</code>).</p>
</li>
<li>
<p>Warns if the server only supports the old <strong>SMBv1</strong>.</p>
</li>
</ul>
</li>
<li>
<p><strong>NFS</strong></p>
<ul>
<li>
<p>Tries NFS <strong>4.2 → 4.1 → 4 → 3</strong> automatically until one works.</p>
</li>
</ul>
</li>
<li>
<p><strong>Write check</strong></p>
<ul>
<li>
<p>After mounting, it tests that it can create and delete a test file, so you know it’s usable.</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>6) Troubleshooting (plain language)</h2>
<ol>
<li>
<p><strong>Path format</strong></p>
<ul>
<li>
<p>SMB must look like <code inline="">//IP/Share</code> (not a subfolder path).</p>
</li>
<li>
<p>NFS must look like <code inline="">IP:/export/path</code> (exact export from your NAS).</p>
</li>
</ul>
</li>
<li>
<p><strong>User &amp; password (SMB)</strong></p>
<ul>
<li>
<p>Make sure the account can <strong>read and write</strong> that share.</p>
</li>
<li>
<p>If you see “incorrect username/password/domain” in logs, fix <code inline="">cifsusername</code>, <code inline="">cifspassword</code>, <code inline="">cifsdomain</code>.</p>
</li>
</ul>
</li>
<li>
<p><strong>Permissions (SMB)</strong></p>
<ul>
<li>
<p>If it mounts but can’t write, try setting <code inline="">PUID</code>/<code inline="">PGID</code> to match what your NAS expects (often <code inline="">0</code> or <code inline="">1000</code>).</p>
</li>
</ul>
</li>
<li>
<p><strong>Server allows access (NFS)</strong></p>
<ul>
<li>
<p>On your NAS, export must <strong>allow the Home Assistant host IP</strong>.</p>
</li>
<li>
<p>Prefer <strong>NFSv4</strong> if possible; the add-on will try lower versions if needed.</p>
</li>
</ul>
</li>
<li>
<p><strong>Network/ports</strong></p>
<ul>
<li>
<p>SMB uses port <strong>445</strong>.</p>
</li>
<li>
<p>NFS uses <strong>2049</strong> (and often <strong>111</strong> for portmapper).</p>
</li>
<li>
<p>Firewalls or NAS settings can block these.</p>
</li>
</ul>
</li>
<li>
<p><strong>Logs</strong></p>
<ul>
<li>
<p>Go to <strong>Settings → Add-ons → (This add-on) → Logs</strong>.<br>
Error messages there usually tell you exactly what to fix.</p>
</li>
</ul>
</li>
</ol>
<hr>
<h2>7) Best practices</h2>
<ul>
<li>
<p>Keep entries in <code inline="">networkdisks</code> <strong>comma-separated</strong> with <strong>no spaces</strong> for simplicity.</p>
</li>
<li>
<p>Use <strong>IP addresses</strong> rather than hostnames to avoid DNS issues.</p>
</li>
<li>
<p>Start simple: leave <code inline="">PUID/PGID</code> empty, add them only if writes fail.</p>
</li>
<li>
<p>Ensure each mount ends with a <strong>unique name</strong> to avoid overlaps.</p>
</li>
</ul>
<hr>
<p>That’s it! With the examples above, most users can get shares mounted on the first try. If something fails, check the logs and adjust the one or two fields the message points to (credentials for SMB, path/export &amp; permissions for NFS).</p></body></html><!--EndFragment-->
</body>
</html>