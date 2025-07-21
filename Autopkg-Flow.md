
# AutoPkg + Jamf: Complete Summary

## 🧱 1. Creating an AutoPkg Recipe from Scratch
- A recipe includes metadata like `Identifier`, `Description`, `Input`, and a `Process` list.
- Processors execute in order and share variables using the `env` dictionary.

## 📦 2. Variables in Recipes (`%VAR%` Syntax)
- Variables like `%pathname%`, `%DOWNLOAD_URL%` are placeholders for values passed between processors.
- Syntax: `%VAR%` → gets resolved from the `Input` block or set during processing.

## 🧪 3. How to Print Variables
- Use `autopkg run -v <recipe>` or inspect the receipt plist.
- No built-in `PrintValues` processor exists.

## 📥 4. `pathname`, `version`, and Sharing Across Recipes
- `pathname`: Set by `URLDownloader`, stores downloaded file path.
- `version`: Often set using `AppVersioner` or similar processors.
- All outputs can be reused in child recipes.

## 🔎 5. Viewing Set Variables
- View variables with `-v` flag or check receipt plist under AutoPkg cache.

## 🔗 6. `download_changed` Flag
- Controls whether the download is new:
  - `ETag`
  - `Last-Modified`
  - `Content-Length` (if `CHECK_FILESIZE_ONLY` is true)

## 🗃️ 7. Where Headers Are Stored
- Metadata stored in:
  - `.info.json` file (`URLDownloaderPython`)
  - Extended attributes (`URLDownloader`)
  - `receipts.plist`

## 🔁 8. Header Handling
- AutoPkg sets xattrs like:
  - `com.github.autopkg.etag`
  - `com.github.autopkg.last-modified`
- Used in conditional HTTP GET headers:
  - `If-None-Match`
  - `If-Modified-Since`

## 📜 9. How the GET Request Works
1. Sends conditional headers.
2. If 304 Not Modified → skips.
3. If modified → downloads new version.

## 🧩 10. Source Code Confirmation
- URLDownloader uses `xattr.setxattr()` and `store_headers()` to persist headers.

## 🧠 11. Extended Attributes (xattr)
| Attribute | Set By | Purpose |
|----------|--------|---------|
| `com.github.autopkg.etag` | AutoPkg | Stores ETag |
| `com.github.autopkg.last-modified` | AutoPkg | Last-Modified |
| `com.apple.diskimages.recentcksum` | macOS | System-level DMG checksum |

---

## ✅ `URLDownloader` vs `URLDownloaderPython`

| Feature | URLDownloader | URLDownloaderPython |
|--------|---------------|---------------------|
| Language | Python + macOS | Pure Python |
| Metadata Storage | xattr | .info.json |
| Header Checking | ✅ | ✅ |
| File Reuse | Based on headers | Based on JSON |
| Cross-platform | No | Yes |

---

## 🔹 Key Optional Inputs

### 1. `CHECK_FILESIZE_ONLY`
- Default: `False`
- If `True`, only compares `Content-Length`
- Use for mirrors/CDNs with fluctuating ETag headers

### 2. `DOWNLOAD_MISSING_FILE`
- Default: `True`
- If file is missing but metadata exists:
  - `True` → re-download
  - `False` → skip silently

### 3. `BYPASS_STOP_PROCESSING_IF_DOWNLOAD_UNCHANGED`
- Default: `False`
- Used by `StopProcessingIfDownloadUnchanged`
- If `True`, continues processing even if file hasn’t changed

---

## ✅ Jamf Recipe Execution Sequence

1. **Parent Recipe (.download or .pkg)**
    - Downloads app
    - Verifies and builds package
    - Sets `pathname`, `version`, etc.

2. **Child Recipe (.jamf)**
    - Uses:
        - `JamfUploaderPackage`: Uploads package
        - `JamfUploaderIcon`: Uploads icon
        - `JamfUploaderGroup`: Smart group
        - `JamfUploaderPolicy`: Creates Self Service policy
    - Inputs used:
        - `SOFTWARE_TITLE`, `CATEGORY`, `POLICY_NAME`, etc.

3. **Execution Order Matters**
    - Package must upload before policy creation
    - Each processor builds on previous ones

---

Would you like a visual diagram or YAML/recipe template as well?
