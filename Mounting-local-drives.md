<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Mounting <strong>Local Drives</strong> with the Add-on (USB/SATA disks, partitions)</h1>
<p>This add-on can mount <strong>local storage</strong> (USB keys, USB/SATA disks, SD cards, VM-attached disks).<br>
You only set one field: <strong><code inline="">localdisks</code></strong>. The add-on discovers your drives and picks safe defaults.</p>
<hr>
<h2>1) Where to configure</h2>
<p><strong>Home Assistant → Settings → Add-ons → (This add-on) → Configuration.</strong></p>
<p>You’ll see (among others):</p>

Option | What it is | When to fill it
-- | -- | --
localdisks | The list of local partitions to mount (comma-separated). | Always (at least one).
PUID / PGID | (Optional) Owner of the mount folder. | Only if another app needs a specific user/group. Otherwise leave empty.


<hr>
<h2>2) Find the correct disk/partition name</h2>
<ol>
<li>
<p>Plug the drive.</p>
</li>
<li>
<p>Open the add-on <strong>Logs</strong>. At start it prints:</p>
<ul>
<li>
<p><strong>Available Disks for mounting</strong> (name, label, size, filesystem, read-only flag).</p>
</li>
<li>
<p><strong>Supported filesystems</strong> on your system.</p>
</li>
</ul>
</li>
</ol>
<p>Pick <strong>one identifier</strong> for each partition you want to mount:</p>
<ul>
<li>
<p><strong>Device name</strong> (most common): <code inline="">sda1</code>, <code inline="">sdb2</code>, <code inline="">mmcblk0p1</code>, etc.<br>
You may also write <code inline="">/dev/sda1</code> — both work.</p>
</li>
<li>
<p><strong>UUID</strong> (most reliable, never changes): e.g. <code inline="">1234-ABCD</code> or <code inline="">a1b2c3d4-…</code><br>
You may also write <code inline="">/dev/disk/by-uuid/1234-ABCD</code>.</p>
</li>
<li>
<p><strong>LABEL</strong> (if set): e.g. <code inline="">MyPhotos</code><br>
You may also write <code inline="">/dev/disk/by-label/MyPhotos</code>.</p>
</li>
</ul>
<blockquote>
<p><strong>Tip:</strong> Prefer <strong>UUID</strong> if available. Device names like <code inline="">sda1</code> can change across reboots.</p>
</blockquote>
<hr>
<h2>3) Fill the configuration</h2>
<p>Write <strong>one or more identifiers</strong> separated by commas (no spaces required).</p>
<h3>A) One drive by device name</h3>
<pre><code class="language-yaml">localdisks: sda1
PUID: ""
PGID: ""
</code></pre>
<h3>B) One drive by UUID (recommended)</h3>
<pre><code class="language-yaml">localdisks: 1234-ABCD
</code></pre>
<h3>C) Multiple drives (mixing forms is fine)</h3>
<pre><code class="language-yaml">localdisks: sda1,1234-ABCD,MyPhotos
</code></pre>
<blockquote>
<p>The add-on strips any <code inline="">/dev/...</code> prefix automatically, so <code inline="">sda1</code> and <code inline="">/dev/sda1</code> are equivalent.</p>
</blockquote>
<hr>
<h2>4) Where your drive will appear</h2>
<p>Mount point (folder) is:</p>
<pre><code>/mnt/&lt;name&gt;
</code></pre>
<ul>
<li>
<p><code inline="">&lt;name&gt;</code> is the identifier’s last part.<br>
Examples: <code inline="">sda1</code> → <code inline="">/mnt/sda1</code>, <code inline="">1234-ABCD</code> → <code inline="">/mnt/1234-ABCD</code>, <code inline="">MyPhotos</code> → <code inline="">/mnt/MyPhotos</code>.</p>
</li>
<li>
<p><strong>Legacy</strong>: if a folder <code inline="">/share/&lt;name&gt;</code> already exists, the add-on uses <code inline="">/share/&lt;name&gt;</code> instead.</p>
</li>
</ul>
<p>Make sure each mounted item ends with a <strong>different name</strong> to avoid collisions.</p>
<hr>
<h2>5) Filesystems &amp; permissions (plain language)</h2>
<ul>
<li>
<p>The add-on shows <strong>Supported fs</strong> in logs (from your kernel). Common ones: <code inline="">ext4</code>, <code inline="">xfs</code>, <code inline="">btrfs</code>, <code inline="">vfat/exfat</code>, <code inline="">ntfs</code>, <code inline="">squashfs</code>.</p>
</li>
<li>
<p><strong>Best reliability</strong>: <code inline="">ext4</code> (Linux native).</p>
</li>
<li>
<p><strong>FAT/exFAT/NTFS</strong>: permissions are limited; the add-on relaxes them (<code inline="">umask=000</code>) so apps can read/write, but ownership/ACLs may not behave like Linux disks. Marked as <strong>experimental</strong> in logs.</p>
</li>
<li>
<p><strong>squashfs</strong>: mounted read-only (loop).</p>
</li>
<li>
<p>Mounts use safe defaults (<code inline="">nosuid</code>, <code inline="">noexec</code>, <code inline="">relatime</code>). You can read/write files, but you <strong>cannot run programs</strong> from the drive (safer for HA).</p>
</li>
</ul>
<blockquote>
<p>If you see “<code inline="">&lt;fstype&gt; is not supported</code>” in logs, format the partition to a supported filesystem (doing so <strong>erases</strong> its data).</p>
</blockquote>
<hr>
<h2>6) Troubleshooting (check the add-on logs)</h2>
<ul>
<li>
<p><strong>“does not match any known physical device, UUID, or label”</strong><br>
The identifier is wrong or the drive isn’t visible. Use the <strong>Available Disks</strong> list printed at startup.</p>
</li>
<li>
<p><strong>Shows <code inline="">ro</code> (read-only) in the list</strong><br>
The partition is read-only (dirty filesystem, hardware switch, or exported as read-only). Fix on your NAS/PC, then try again.</p>
</li>
<li>
<p><strong>Permission issues in apps</strong><br>
Try setting <code inline="">PUID/PGID</code> to the user/group your app runs as (often <code inline="">0</code> or <code inline="">1000</code>). Note: for Linux filesystems (e.g., ext4), permissions are stored <strong>on the disk</strong>; changing <code inline="">PUID/PGID</code> only affects the mount <strong>folder</strong>, not files already on disk.</p>
</li>
<li>
<p><strong>Still failing</strong><br>
The log will print a clear error (“Unable to mount local drives”). Re-check the identifier, filesystem support, and whether the partition is in use elsewhere.</p>
</li>
</ul>
<hr>
<h2>7) Good practices</h2>
<ul>
<li>
<p>Use <strong>UUIDs</strong> to avoid breakage when device order changes.</p>
</li>
<li>
<p>Keep entries <strong>comma-separated</strong> without extra spaces: <code inline="">sda1,1234-ABCD</code>.</p>
</li>
<li>
<p>Avoid mixing many partitions with the <strong>same label</strong>.</p>
</li>
<li>
<p>For best compatibility with Home Assistant, consider <strong>ext4</strong> for data disks.</p>
</li>
</ul>
<p>That’s it — add your identifiers to <code inline="">localdisks</code>, start the add-on, and your files will be under <code inline="">/mnt/&lt;name&gt;</code> (or <code inline="">/share/&lt;name&gt;</code> if that folder exists). If anything fails, open the <strong>Logs</strong> and follow the message shown there.</p></body></html><!--EndFragment-->
</body>
</html>