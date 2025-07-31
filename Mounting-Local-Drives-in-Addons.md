<html>
<body>
<!--StartFragment--><html>
<p>This add-on allows you to mount local <strong>USB drives</strong>, <strong>SATA disks</strong>, <strong>SD cards</strong>, or <strong>VM-attached storage</strong> directly inside the container.</p>
<hr>
<h2>⚙️ How to enable local drive mounting</h2>
<p>The option used is:</p>
<pre><code>localdisks: sda1,sdb1,MyLabel
</code></pre>
<p>You can add <strong>one or more partitions</strong> using:</p>
<ul>
<li>
<p><strong>Device names</strong> (e.g. <code inline="">sda1</code>, <code inline="">mmcblk0p1</code>, <code inline="">nvme0n1p1</code>)</p>
</li>
<li>
<p><strong>Labels</strong> (e.g. <code inline="">MyLabel</code>)</p>
</li>
<li>
<p><strong>UUIDs</strong> (e.g. <code inline="">1234-ABCD</code>)</p>
</li>
</ul>
<p>✅ You can <strong>mix formats</strong><br>
❌ Do <strong>not</strong> include <code inline="">/dev/</code> — just the final part (<code inline="">sda1</code>, not <code inline="">/dev/sda1</code>)<br>
📌 <strong>Separate each entry with a comma</strong>, no spaces required.</p>
<hr>
<h2>🗂️ Where your drives are mounted</h2>
<p>Each mounted partition will appear at:</p>
<pre><code>/mnt/&lt;diskname&gt;
</code></pre>
<ul>
<li>
<p><code inline="">&lt;diskname&gt;</code> is based on what you wrote (e.g. <code inline="">sda1</code>, <code inline="">MyLabel</code>, <code inline="">1234-ABCD</code>)</p>
</li>
<li>
<p>If a <code inline="">/share/&lt;diskname&gt;</code> folder already exists, it will mount there instead.</p>
</li>
</ul>
<p>✅ You can see the exact mount location in the <strong>add-on logs</strong> after starting.</p>
<hr>
<h2>🛠️ Filesystem support</h2>

Filesystem | Status | Notes
-- | -- | --
ext3, ext4, fat32 | ✅ Full support | Recommended
vfat, exfat, ntfs | ⚠️ Experimental | Ownership/permissions may not work
squashfs | ⚠️ Read-only | Mounted with loop
Others | ❌ Unsupported | You'll see a warning in the logs


<p>To check supported filesystems on your device, start the add-on — it shows them automatically.</p>
<hr>
<h2>🧪 How to know what to write</h2>
<p>When you start the add-on, it prints this:</p>
<pre><code>Available Disks for mounting:
sda1  USB_STICK   32G  ext4
sdb1  MyLabel     64G  ntfs
...
</code></pre>
<p>You can pick:</p>
<ul>
<li>
<p><code inline="">sda1</code> → to mount by device</p>
</li>
<li>
<p><code inline="">MyLabel</code> → to mount by label</p>
</li>
<li>
<p><code inline="">1234-ABCD</code> → to mount by UUID (shown in <code inline="">blkid</code>)</p>
</li>
</ul>
<p>Prefer <strong>UUID</strong> when possible for stability.</p>
<hr>
<h2>👤 Optional: Set ownership</h2>
<p>If you want another app or script to access the mounted files, set these:</p>
<pre><code class="language-yaml">PUID: 1000
PGID: 1000
</code></pre>
<p>Leave them empty unless you know what they need to be.</p>
<hr>
<h2>🔒 Limitations</h2>
<ul>
<li>
<p>Drives are mounted <strong>inside this add-on only</strong><br>
→ Other add-ons won’t see them unless they mount them separately.</p>
</li>
<li>
<p><strong>Executable files can’t run</strong> (<code inline="">noexec</code> is enforced for safety).</p>
</li>
<li>
<p><strong>Permissions</strong> may not work on <code inline="">ntfs</code>/<code inline="">vfat</code>/<code inline="">exfat</code> — these filesystems don’t support UNIX ownership.</p>
</li>
</ul>
<hr>
<h2>🧰 Supported hardware</h2>
<p>These types of devices are supported:</p>
<pre><code>/dev/sda1, /dev/sdb2, /dev/mmcblk0p1, /dev/nvme0n1p2, /dev/disk/by-uuid/..., /dev/disk/by-label/...
</code></pre>
<p>Just use the <strong>final part</strong>:</p>
<ul>
<li>
<p>✅ OK: <code inline="">sda1</code>, <code inline="">MyLabel</code>, <code inline="">1234-ABCD</code></p>
</li>
<li>
<p>❌ Not needed: <code inline="">/dev/sda1</code> or full paths — they’ll be cleaned automatically.</p>
</li>
</ul>
<hr>
<h2>✅ Example configurations</h2>
<h3>A) Mount a USB stick using its device name</h3>
<pre><code class="language-yaml">localdisks: sda1
</code></pre>
<h3>B) Mount by label</h3>
<pre><code class="language-yaml">localdisks: MyBackup
</code></pre>
<h3>C) Mount by UUID (preferred for reliability)</h3>
<pre><code class="language-yaml">localdisks: 1234-ABCD
</code></pre>
<h3>D) Multiple drives mixed</h3>
<pre><code class="language-yaml">localdisks: sda1,1234-ABCD,MyPhotos
</code></pre>
<hr>
<h2>🔍 Troubleshooting</h2>
<ul>
<li>
<p><strong>Drive not detected?</strong> → Check the log’s “Available Disks” list</p>
</li>
<li>
<p><strong>Permission issues?</strong> → Try setting <code inline="">PUID</code> and <code inline="">PGID</code></p>
</li>
<li>
<p><strong>Filesystem unsupported?</strong> → Reformat as <code inline="">ext4</code> or <code inline="">fat32</code></p>
</li>
<li>
<p><strong>“Unable to mount” error?</strong> → Make sure the identifier is correct and not in use elsewhere</p>
</li>
</ul>
<hr>
<p>If you're still stuck, check the add-on log for clear messages — it tells you what failed and why.</p>
<hr>
<blockquote>
<p>ℹ️ Tip: This feature was inspired by <a href="https://github.com/dianlight/hassio-addons">@dianlight’s work</a>.<br>
It’s designed for simplicity, reliability, and safe behavior inside Home Assistant containers.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>Great, your current text gives a strong foundation. Here's a **refined and clearer version** of the *Local Drives Mounting* guide for your GitHub wiki.
It's based on your original structure but made more beginner-friendly, consistent with the SMB/NFS guide, and aligned with the current script.

---

# 📦 Mounting Local Drives in Add-ons (USB/SATA/SD/NVMe)

This add-on allows you to mount local **USB drives**, **SATA disks**, **SD cards**, or **VM-attached storage** directly inside the container.

---

## ⚙️ How to enable local drive mounting

The option used is:

```
localdisks: sda1,sdb1,MyLabel
```

You can add **one or more partitions** using:

* **Device names** (e.g. `sda1`, `mmcblk0p1`, `nvme0n1p1`)
* **Labels** (e.g. `MyLabel`)
* **UUIDs** (e.g. `1234-ABCD`)

✅ You can **mix formats**
❌ Do **not** include `/dev/` — just the final part (`sda1`, not `/dev/sda1`)
📌 **Separate each entry with a comma**, no spaces required.

---

## 🗂️ Where your drives are mounted

Each mounted partition will appear at:

```
/mnt/<diskname>
```

* `<diskname>` is based on what you wrote (e.g. `sda1`, `MyLabel`, `1234-ABCD`)
* If a `/share/<diskname>` folder already exists, it will mount there instead.

✅ You can see the exact mount location in the **add-on logs** after starting.

---

## 🛠️ Filesystem support

| Filesystem              | Status          | Notes                              |
| ----------------------- | --------------- | ---------------------------------- |
| `ext3`, `ext4`, `fat32` | ✅ Full support  | Recommended                        |
| `vfat`, `exfat`, `ntfs` | ⚠️ Experimental | Ownership/permissions may not work |
| `squashfs`              | ⚠️ Read-only    | Mounted with `loop`                |
| Others                  | ❌ Unsupported   | You'll see a warning in the logs   |

To check supported filesystems on your device, start the add-on — it shows them automatically.

---

## 🧪 How to know what to write

When you start the add-on, it prints this:

```
Available Disks for mounting:
sda1  USB_STICK   32G  ext4
sdb1  MyLabel     64G  ntfs
...
```

You can pick:

* `sda1` → to mount by device
* `MyLabel` → to mount by label
* `1234-ABCD` → to mount by UUID (shown in `blkid`)

Prefer **UUID** when possible for stability.

---

## 👤 Optional: Set ownership

If you want another app or script to access the mounted files, set these:

```yaml
PUID: 1000
PGID: 1000
```

Leave them empty unless you know what they need to be.

---

## 🔒 Limitations

* Drives are mounted **inside this add-on only**
  → Other add-ons won’t see them unless they mount them separately.
* **Executable files can’t run** (`noexec` is enforced for safety).
* **Permissions** may not work on `ntfs`/`vfat`/`exfat` — these filesystems don’t support UNIX ownership.

---

## 🧰 Supported hardware

These types of devices are supported:

```
/dev/sda1, /dev/sdb2, /dev/mmcblk0p1, /dev/nvme0n1p2, /dev/disk/by-uuid/..., /dev/disk/by-label/...
```

Just use the **final part**:

* ✅ OK: `sda1`, `MyLabel`, `1234-ABCD`
* ❌ Not needed: `/dev/sda1` or full paths — they’ll be cleaned automatically.

---

## ✅ Example configurations

### A) Mount a USB stick using its device name

```yaml
localdisks: sda1
```

### B) Mount by label

```yaml
localdisks: MyBackup
```

### C) Mount by UUID (preferred for reliability)

```yaml
localdisks: 1234-ABCD
```

### D) Multiple drives mixed

```yaml
localdisks: sda1,1234-ABCD,MyPhotos
```

---

## 🔍 Troubleshooting

* **Drive not detected?** → Check the log’s “Available Disks” list
* **Permission issues?** → Try setting `PUID` and `PGID`
* **Filesystem unsupported?** → Reformat as `ext4` or `fat32`
* **“Unable to mount” error?** → Make sure the identifier is correct and not in use elsewhere

---

If you're still stuck, check the add-on log for clear messages — it tells you what failed and why.

---

> ℹ️ Tip: This feature was inspired by [[@dianlight’s work](https://github.com/dianlight/hassio-addons)](https://github.com/dianlight/hassio-addons).
> It’s designed for simplicity, reliability, and safe behavior inside Home Assistant containers.