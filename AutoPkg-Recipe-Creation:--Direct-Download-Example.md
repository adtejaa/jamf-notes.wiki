# AutoPkg + Jamf Upload Flow: Direct Download Example (Google Chrome)

## Overview

Uploading a package to Jamf via AutoPkg involves three sequential recipes:

1. **Download Recipe** – Downloads the application installer (e.g., .dmg)
2. **PKG Recipe** – Creates a .pkg from the downloaded file
3. **Jamf Recipe** – Uploads the .pkg to Jamf and creates Smart Groups / Policies

Each recipe is linked as a **parent-child**:

- `download.recipe` is the parent of `pkg.recipe`
- `pkg.recipe` is the parent of `jamf.recipe`

---

## 1. Downloading the Installer

### Direct Download Link

```
https://dl.google.com/chrome/mac/universal/stable/GGRO/googlechrome.dmg
```

- This is a **static URL** (no version number embedded)
- It **does not change frequently**
- No login or scraping required

### Using URLDownloader

This processor downloads the file.

```yaml
- Processor: URLDownloader
  Arguments:
    filename: 'googlechrome.dmg'
    url: "%DOWNLOAD_URL%"
```

**Output Variables:**

- `pathname`: path to the downloaded file
- `last_modified`: last modified header
- `download_changed`: indicates if the file is new

These variables are stored in the recipe environment and passed to child recipes.

---

## 2. Extracting the Version

### Using Versioner

Once the `.dmg` is downloaded, we must determine the version using `Versioner`:

```yaml
- Processor: Versioner
  Arguments:
    input_plist_path: '%pathname%/Google Chrome.app/Contents/Info.plist'
```

- The .dmg is mounted automatically.
- The version is extracted from the app's `Info.plist`
- Sets the `version` environment variable for downstream use.

---

## 3. Code Signature Verification

### Using CodeSignatureVerifier

```bash
codesign -dr- "/Volumes/Google Chrome/Google Chrome.app"
```

You’ll get output like:

```
identifier "com.google.Chrome" and anchor apple generic and certificate ...
```

Use that in the processor:

```yaml
- Processor: CodeSignatureVerifier
  Arguments:
    input_path: '%pathname%/Google Chrome.app'
    requirement: 'identifier "com.google.Chrome" and anchor apple ...'
```

- Validates that the app is signed by the expected developer
- If it fails, AutoPkg stops execution

---

## 4. EndOfCheckPhase

Used to prevent further processing during early stages like version-checking:

```yaml
- Processor: EndOfCheckPhase
```

This allows AutoPkg to check version info without proceeding to package creation.

---

## Example Download Recipe (Google Chrome)

```yaml
Description: Downloads the latest version of Google Chrome
Identifier: com.github.adtejaa-actions.download.GoogleChrome
MinimumVersion: '2.3'

Input:
  NAME: Google Chrome
  SOFTWARE_TITLE: '%NAME%'
  DOWNLOAD_URL: https://dl.google.com/chrome/mac/universal/stable/GGRO/googlechrome.dmg

Process:
  - Processor: URLDownloader
    Arguments:
      filename: 'googlechrome.dmg'
      url : "%DOWNLOAD_URL%"

  - Processor: Versioner
    Arguments:
      input_plist_path: '%pathname%/Google Chrome.app/Contents/Info.plist'

  - Processor: EndOfCheckPhase

  - Processor: CodeSignatureVerifier
    Arguments:
      input_path: '%pathname%/Google Chrome.app/'
      requirement: 'identifier "com.google.Chrome" and anchor apple generic and certificate ...'
```

---

## Next Steps

Once this recipe is verified:

1. Use its output (`pathname`, `version`) in the `.pkg` recipe
2. Then use the `.pkg` output in the `.jamf` recipe

This ensures a clean flow from download to Jamf policy creation.
