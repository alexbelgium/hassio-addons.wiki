<html>
<body>
<!--StartFragment--><html><body>
<p>This add-on lets you mount shared folders from <strong>NAS devices, servers, or other computers</strong> using:</p>
<ul>
<li>
<p><strong>SMB/CIFS</strong> (Windows/Samba)</p>
</li>
<li>
<p><strong>NFS</strong> (Unix/Linux shares)</p>
</li>
</ul>
<p>It works automatically — you just list the shares, and the add-on detects and configures everything for you.</p>
<hr>
<h2>🔧 Configuration Options</h2>

Option | Description | Required?
-- | -- | --
networkdisks | Comma-separated list of shared folders to mount | ✅ Yes (at least one)
cifsusername | Username for SMB/CIFS shares | Only for SMB
cifspassword | Password for SMB/CIFS shares | Only for SMB
cifsdomain | (Optional) Windows domain / workgroup | If required by your NAS
PUID / PGID | (Optional) User/group ID to fix write permissions | Only if write issues


<blockquote>
<p>💡 Tip: If you don’t know <code inline="">PUID</code>/<code inline="">PGID</code>, leave them empty. Try <code inline="">0</code> or <code inline="">1000</code> <strong>only if</strong> you get permission errors.</p>
</blockquote>
<hr>
<h2>🖊️ How to write your shares</h2>
<p>You can mix SMB and NFS in the same line. Just separate each share with a comma:</p>
<h3>✅ Examples</h3>
<p><strong>SMB (Windows/Samba):</strong></p>
<pre><code>networkdisks: //192.168.1.10/Media
</code></pre>
<p><strong>NFS (Linux-style):</strong></p>
<pre><code>networkdisks: 192.168.1.20:/export/photos
</code></pre>
<p><strong>Mixed (both):</strong></p>
<pre><code>networkdisks: //192.168.1.10/Media,192.168.1.20:/export/photos
</code></pre>
<blockquote>
<p>✅ Spaces in SMB share names are supported (e.g. <code inline="">//192.168.1.10/My Share</code>)<br>
❌ Do <strong>not</strong> add spaces after commas</p>
</blockquote>
<hr>
<h2>📁 Where are shares mounted?</h2>
<p>Each share is mounted inside the add-on at:</p>
<pre><code>/mnt/&lt;name&gt;
</code></pre>
<ul>
<li>
<p><code inline="">&lt;name&gt;</code> = last part of your share path</p>
<ul>
<li>
<p><code inline="">//192.168.1.10/Media</code> → <code inline="">/mnt/Media</code></p>
</li>
<li>
<p><code inline="">192.168.1.20:/export/photos</code> → <code inline="">/mnt/photos</code></p>
</li>
</ul>
</li>
</ul>
<p>✅ Use unique names for each share to avoid conflicts.</p>
<hr>
<h2>🧠 What the add-on does for you</h2>
<ul>
<li>
<p><strong>Automatically detects</strong> SMB or NFS</p>
</li>
<li>
<p>For <strong>SMB</strong>, it:</p>
<ul>
<li>
<p>Tries best SMB versions and security settings</p>
</li>
<li>
<p>Uses your username/password</p>
</li>
<li>
<p>Fixes write issues using <code inline="">noserverino</code> if needed</p>
</li>
</ul>
</li>
<li>
<p>For <strong>NFS</strong>, it:</p>
<ul>
<li>
<p>Tries NFSv4.2 → v4.1 → v4 → v3 until one works</p>
</li>
</ul>
</li>
<li>
<p>Tests write access to confirm the mount works</p>
</li>
</ul>
<hr>
<h2>🛠️ Quick configuration templates</h2>
<h3>🔹 SMB only</h3>
<pre><code class="language-yaml">networkdisks: //192.168.1.10/Media
cifsusername: myuser
cifspassword: mypass
cifsdomain: ""   # Optional
PUID: ""         # Optional
PGID: ""         # Optional
</code></pre>
<h3>🔹 NFS only</h3>
<pre><code class="language-yaml">networkdisks: 192.168.1.20:/export/photos
cifsusername: ""
cifspassword: ""
PUID: ""
PGID: ""
</code></pre>
<h3>🔹 Both SMB and NFS</h3>
<pre><code class="language-yaml">networkdisks: //192.168.1.10/Media,192.168.1.20:/export/photos
cifsusername: myuser
cifspassword: mypass
PUID: ""
PGID: ""
</code></pre>
<hr>
<h2>❓ Troubleshooting (simple checks)</h2>
<h3>🚫 “Can’t mount” error?</h3>
<ul>
<li>
<p>Double-check the path format</p>
</li>
<li>
<p>For <strong>SMB</strong>, make sure username &amp; password are correct</p>
</li>
<li>
<p>For <strong>NFS</strong>, confirm your NAS/export allows Home Assistant’s IP</p>
</li>
</ul>
<h3>🔒 Mounted but can’t write?</h3>
<ul>
<li>
<p>Try setting:</p>
</li>
</ul>
<pre><code class="language-yaml">PUID: 0
PGID: 0
</code></pre>
<h3>🔍 Still stuck?</h3>
<ul>
<li>
<p>Go to <strong>Settings → Add-ons → This Add-on → Logs</strong></p>
</li>
<li>
<p>The error messages will tell you what’s wrong (e.g. wrong credentials, wrong path, unsupported protocol)</p>
</li>
</ul>
<hr>
<h2>✅ Best practices</h2>
<ul>
<li>
<p>Use <strong>IP addresses</strong>, not hostnames (e.g., <code inline="">192.168.1.10</code>)</p>
</li>
<li>
<p>Keep share names unique</p>
</li>
<li>
<p>Start simple — add PUID/PGID only if needed</p>
</li>
<li>
<p>Avoid trailing slashes or subpaths like <code inline="">//IP/Share/folder</code></p>
</li>
</ul>
<hr>
<p>That’s it! The add-on will take care of the rest. If something fails, check the logs — they’re designed to be clear and actionable.</p></body></html><!--EndFragment-->
</body>
</html>