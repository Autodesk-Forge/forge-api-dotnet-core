### 5.0.0

* Target .NET 10 only. For .NET 8, use version 4.1.2.
* Update the `Microsoft.Extensions.*` dependencies to 10.0.16 (CVE-2026-128145).
* Sign the `Autodesk.Forge.Core` assembly.

### 4.1.2

* Sign the `Autodesk.Forge.Core` assembly. No code changes. This is the last release that targets .NET 8.

### 4.1.1

* Update the `Microsoft.Extensions.*` dependencies to 9.0.0 and `Polly` to 8.5.0.

### 4.1.0

* Add support for APS alternative environment variables `APS_CLIENT_ID` and `APS_CLIENT_SECRET`
* `FORGE_CLIENT_ID` and `FORGE_CLIENT_SECRET` will be deprecated in future!

### 4.0.1

* Add Documentation in the `Autodesk.Forge.Core` project.

### 4.0.0.0

* Migrate to .Net 8

### 3.0.0.0

* Migrate to .Net 6

### 2.1.0.0

* Support multiple agents (clientId/clientSecret) in configuration.

### 2.0.0.0

* Migrate to .Net 5
* Support to return HttpStatusCode in HttpRequestException

### 1.0.0.0

* 1.0.0-beta4
  
  * Support concurrency with `SemaphoreSlim`

* 1.0.0-beta3
  
  * Configurable timeout

* 1.0.0-beta2
  
  * Fix NuGet package settings

* 1.0.0-beta1
  
  * Support for `FORGE_CLIENT_ID` and `FORGE_CLIENT_SECRET` environment variables via `ForgeAlternativeConfigurationExtensions`    