## 🔷 1. Core Components and Their Roles


| Component | Written In | Role |
|----------|------------|------|
| **Terraform CLI** | Go | Core engine (`terraform init`, `plan`, `apply`) |
| **Terraform Configuration (`.tf`)** | HCL | Declarative input by the user |
| **Terraform Provider (e.g., `terraform-provider-jamfpro`)** | Go (compiled binary) | Interprets `.tf` and sends API calls |
| **Go SDK for Jamf** | Go (source code) | Contains reusable API functions like `CreateCategory()` |
| **Jamf Pro Server** | REST API | Validates and executes actions |

## 🔷 2. How the Flow Works (Full Lifecycle)

```
You write: main.tf
     ↓
Terraform CLI (reads .tf files)
     ↓
Downloads and runs the compiled Go Provider binary via gRPC
     ↓
Provider uses embedded Go SDK functions
     ↓
SDK sends HTTP requests (e.g., POST /JSSResource/categories)
     ↓
Jamf Server processes and creates the resource
     ↓
Terraform updates .tfstate to record the result
```

## 🔷 3. Go SDK vs. Terraform Provider

| Aspect | Go SDK | Terraform Provider |
|--------|--------|--------------------|
| Purpose | Wrap raw HTTP logic (API calls) | Expose API as Terraform resources |
| Used by | Go apps, CLIs, providers | Terraform CLI |
| Maintains state? | ❌ No | ✅ Yes (`.tfstate`) |
| Declarative usage? | ❌ No | ✅ Yes |
| Built for reuse? | ✅ Yes | ✅ Yes |
| Example function | `CreateComputerGroup()` | `resourceComputerGroupCreate()` (calls SDK) |

For more details see : https://github.com/adtejaa/jamf-notes/wiki/How-Terraform-Provider-Schema-Connects-to-Go-SDK

✅ **SDK is the engine**, **Provider is the Terraform interface.**

## 🔷 4. What Happens During `terraform init`

```hcl
source  = "deploymentthreory/jamfpro"
version = "1.9.0"
```

- Terraform downloads the compiled binary from the Registry.
- The binary already contains:
  - Resource logic
  - Go SDK
  - HTTP layer
- Stored in:
  ```
  .terraform/providers/registry.terraform.io/deploymentthreory/jamfpro/1.9.0/...
  ```

## 🔷 5. What Terraform CLI Does During `plan` / `apply`

```
terraform apply
  ↓
Terraform CLI calls provider over gRPC
  ↓
Provider matches resource type (e.g., `jamfpro_category`)
  ↓
Calls `resourceCategoryCreate()` → which calls `sdk.CreateCategory()`
  ↓
SDK sends POST to /JSSResource/categories
  ↓
Jamf creates category → returns response
  ↓
Terraform stores output in `.tfstate`
```

## 🔷 6. Who Writes What?

| Layer | Who Writes It |
|-------|----------------|
| Terraform CLI | HashiCorp |
| Go SDK | Third-party (not by Jamf) |
| Terraform Provider | Open-source maintainers or your team |
| `.tf` Files | Terraform users / DevOps engineers |

✅ Jamf **does not provide** an official Go SDK.

## 🔷 7. SDK Is Not Downloaded During `init`

| Step | Behavior |
|------|----------|
| ❌ SDK | Not downloaded |
| ✅ SDK | Is compiled *into* provider binary |
| ✅ Binary | Downloaded to `.terraform/plugins/` |
| ✅ CLI | Talks to binary via gRPC, not raw Go code |

## 🔷 8. Can You Write Terraform Providers in Other Languages?

| Question | Answer |
|----------|--------|
| Python provider? | ❌ No (not officially supported) |
| Call Python from Go? | ✅ Yes — via subprocess or HTTP |
| Is Go required? | ✅ Yes — all providers must be Go binaries |

## 🔷 9. Why Build a Terraform Provider (if SDK already exists)?

| Benefit | Description |
|---------|-------------|
| ✅ State tracking | `.tfstate` tracks real state |
| ✅ Plan/apply | Preview changes safely |
| ✅ HCL usage | Non-developers can use `.tf` |
| ✅ CI/CD | Works in automated pipelines |
| ✅ Modularity | Combine with AWS, GCP, etc. |

## 🔷 10. TL;DR One-Liner

> ✅ **Terraform reads your `.tf`, calls a compiled Go provider over gRPC, which uses an embedded Go SDK to call the Jamf Pro API. Jamf creates the resource, and Terraform updates `.tfstate`.**

## 🔷 11. Expanded Architecture Flow

```
[User]
  Writes .tf file
       ↓
[Terraform CLI (Go)]
  - Parses HCL
  - Talks to provider via gRPC
       ↓
[Terraform Provider (Go binary)]
  - Maps HCL → CRUD functions
  - Uses Go SDK functions
       ↓
[Go SDK]
  - Builds REST calls to Jamf
  - Handles token, parsing
       ↓
[Jamf Pro API]
  - Executes HTTP request
       ↓
[Terraform]
  - Receives result
  - Updates `.tfstate`
```

## 🔷 12. File Structure (Real Provider Project)

```
terraform-provider-jamfpro/
├── go.mod
├── main.go                  # Entry point
├── provider.go              # Registers resources
├── resource_category.go     # CRUD for category
├── internal/
│   └── client/
│       └── client.go        # Go SDK code
├── examples/
│   └── category/
│       └── main.tf          # Sample config
```

## 🔷 13. .tfstate File Role

- Tracks what Terraform knows exists
- Detects drift (e.g., someone changes Jamf manually)
- Enables `destroy`, `taint`, `import`, `refresh`
- Required for `plan/apply` to be deterministic

## 🔷 14. Plugin Protocol: gRPC

- Terraform CLI and provider talk via **Terraform Plugin Protocol**
- It’s gRPC-based
- Providers are **not** linked libraries — they are child binaries

## 🔷 15. Publishing to Terraform Registry

| Requirement | Action |
|-------------|--------|
| GitHub Repo | Must be `terraform-provider-<name>` |
| Git Tag | Use `v1.0.0`, `v1.1.0`, etc. |
| GitHub Release | Required for Terraform to fetch |
| Namespace | Must be created on registry.terraform.io |
| Optional CI | GitHub Actions for auto-build + publish |

## 🔷 16. When to Build a Provider Using Go SDK?

| Situation | Use a Provider? |
|-----------|-----------------|
| Automating multiple environments | ✅ Yes |
| Need to track infra state | ✅ Yes |
| Use in CI/CD pipelines | ✅ Yes |
| One-time script | ❌ Use SDK directly |
| Custom admin tool | ❌ SDK is enough |

## 🔷 17. Best Practices for Provider Development

- ✅ Validate input using `schema.Type*`
- ✅ Implement full CRUD (especially `Read`)
- ✅ Log helpful debug output
- ✅ Handle 4xx and 5xx gracefully
- ✅ Write acceptance tests (`resource.Test`)
- ✅ Use semantic versioning
- ✅ Keep SDK and provider versioned together

## 🔷 18. Summary of All Interactions

```
User → writes HCL
Terraform CLI → calls provider binary (gRPC)
Provider → uses Go SDK
SDK → makes HTTP call to Jamf API
Jamf API → responds
Terraform CLI → updates .tfstate
```

## 🔷 19. Visual Reference: Terraform-Jamf Flow

```
main.tf (HCL)
     ↓
Terraform CLI (Go)
     ↓
gRPC → Provider Binary
     ↓
Provider → Go SDK
     ↓
SDK → Jamf REST API
     ↓
Jamf Server
     ↓
Response back → CLI
     ↓
.tfstate updated
```
