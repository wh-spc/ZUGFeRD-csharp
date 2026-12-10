# GitHub Packages

## Build and test

From the repository root, using the .NET 10 SDK (the Render demo targets .NET 10) and the .NET 8 runtime for tests:

```powershell
dotnet test ZUGFeRD.Test/ZUGFeRD.Test.csproj -c Release
dotnet pack ZUGFeRD/ZUGFeRD.csproj -c Release -o artifacts -p:GeneratePackageOnBuild=false
```

This produces `WHCOM.ZUGFeRD.18.0.1.nupkg` and its symbol package.
The core project retains all existing target frameworks. Windows builds need the
.NET Framework reference assemblies, which NuGet can restore when not installed.

## Publish

1. Commit and push the changes to master (preferably through a pull request).
2. In GitHub Actions, choose **Publish NuGet packages**, then **Run workflow** on master.
3. The workflow tests core/PDF, builds the Excel/Render samples, packs all four libraries, uploads build artifacts, and pushes the packages
   to `https://nuget.pkg.github.com/wh-spc/index.json` using `GITHUB_TOKEN`.
   No personal publishing token is needed. The organization must allow package creation.
4. Check the package settings: keep visibility private and grant your team access.
   Review inherited repository permissions, especially if the source repository is public.
   Grant consuming repositories access under **Manage Actions access**.

Original project versions are preserved. For subsequent releases, increment the version of each changed package.
Already published versions are skipped so a partially completed upload can be retried. Never reuse a published version for different code. It does not publish on pushes.
Symbols are retained as workflow artifacts; they are not sent to a separate symbol server.

## Consume

In the consuming application, add a `nuget.config` with the following sources and mapping:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <clear />
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
    <add key="github" value="https://nuget.pkg.github.com/wh-spc/index.json" />
  </packageSources>
  <packageSourceMapping>
    <packageSource key="github"><package pattern="WHCOM.*" /></packageSource>
    <packageSource key="nuget.org"><package pattern="*" /></packageSource>
  </packageSourceMapping>
</configuration>
```

Authenticate locally with a GitHub personal access token (classic), `read:packages`,
and permission to access the package. Store credentials in your user NuGet
configuration or set `NuGetPackageSourceCredentials_github` in the process environment
using the format `Username=YOUR_LOGIN;Password=YOUR_TOKEN;ValidAuthenticationTypes=Basic`.
Never commit tokens. In GitHub Actions, use a secret or `GITHUB_TOKEN` after granting
the consuming repository package access.

Replace the original dependency in the application:

```powershell
dotnet remove package ZUGFeRD-csharp
dotnet add package WHCOM.ZUGFeRD --version 18.0.1
```

The package keeps the original assembly name and namespaces. Check transitive
references too: the old and new packages must not both supply the same assembly.

## Packages

The original project versions are preserved:

| Project | Package ID | Version |
| --- | --- | --- |
| ZUGFeRD | WHCOM.ZUGFeRD | 18.0.1 |
| ZUGFeRD.PDF | WHCOM.ZUGFeRD.PDF | 18.0.1 |
| ZUGFeRD.Render | WHCOM.ZUGFeRD.Render | 18.0.0 |
| ZUGFeRD.Excel | WHCOM.ZUGFeRD.Excel | 1.0.0 (SDK default) |

Excel originally had no explicit Version property; that remains unchanged.
The publishing workflow reads the evaluated PackageVersion from MSBuild.

PDF, Render and Excel reference the local core project. NuGet pack turns these
project references into dependencies on `WHCOM.ZUGFeRD`.
Test and demo applications are not packable.

To build all packages locally:

```powershell
foreach ($project in @('ZUGFeRD', 'ZUGFeRD.PDF', 'ZUGFeRD.Render', 'ZUGFeRD.Excel')) {
    dotnet pack "$project/$project.csproj" -c Release -o artifacts -p:GeneratePackageOnBuild=false
    if ($LASTEXITCODE -ne 0) { throw "Packing $project failed" }
}
```

Run the PDF tests with `dotnet test ZUGFeRD.PDF.Test/ZUGFeRD.PDF.Test.csproj -c Release`.
`ZUGFeRD.Excel.Test` is a console sample, not an automated unit test suite.
The workflow builds it and `ZUGFeRD.Render.Demo` to check project compatibility.
Third-party dependencies retain their own licenses (including EPPlus in Excel).

Reference: https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-nuget-registry