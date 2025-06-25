# 📦 Understanding .NET SDK, Runtime, and FXR on macOS

When managing .NET versions on macOS (especially via Jamf), it's important to understand what each component does — SDK, Runtime, and FXR — so you can safely remove or update them.

---

## 🔍 What is FXR (Framework Resolver)?

- **Path**: `/usr/local/share/dotnet/host/fxr/`
- **FXR** = **Framework Resolver**
- Responsible for:
  - Selecting the correct runtime version
  - Launching .NET apps based on `.runtimeconfig.json`
  - Ensuring compatibility between app and installed runtime

> ⚠️ Without the correct FXR version, apps targeting specific runtimes may fail to launch.

---

## 🧩 What is the .NET Runtime?

- **Paths**:
  - `/usr/local/share/dotnet/shared/Microsoft.NETCore.App/`
  - `/usr/local/share/dotnet/shared/Microsoft.AspNetCore.App/`
  - `/usr/local/share/dotnet/shared/Microsoft.AspNetCore.All/` (legacy)

### Purpose:
| Runtime Folder | Description |
|----------------|-------------|
| `Microsoft.NETCore.App` | Core runtime libraries (for console apps, etc.) |
| `Microsoft.AspNetCore.App` | ASP.NET Core-specific libraries |
| `Microsoft.AspNetCore.All` | Legacy bundle from early .NET Core versions |

---

## 🛠 What is the SDK?

- **Path**: `/usr/local/share/dotnet/sdk/`
- Used for:
  - Compiling and building .NET apps
  - Contains tools like `dotnet build`, `dotnet publish`, etc.

---

## 🧱 Summary Table

| Component | Location | Purpose |
|----------|----------|---------|
| **SDK** | `/sdk/6.x.x` | Build and compile .NET apps |
| **Runtime** | `/shared/Microsoft.NETCore.App/6.x.x` | Run .NET apps |
| **FXR** | `/host/fxr/6.x.x` | Select runtime and bootstrap execution |

---

## 🧹 Why Remove Them?

When deprecating .NET versions like **6.x or 7.x**, you should remove:
- SDKs: to prevent app development against vulnerable versions
- Runtimes: to prevent runtime use
- FXR: to prevent fallback execution and version resolution

---

## ✅ Best Practices

- Install the **latest secure patch** (e.g., 8.0.411)
- Remove older vulnerable versions (e.g., 6.x, 7.x, 8.0.1)
- Use Jamf Smart Groups + EA to scope uninstall scripts safely

> 🔐 Always validate that no applications are hard-pinned to the version you're removing.

---
