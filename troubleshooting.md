# Troubleshooting

## I have a warning about a package with *critical severity vulnerability*

This is the error I'm getting:

> 8>Lanceur.Tests.csproj: Warning NU1904: Package 'System.Drawing.Common' 4.7.0 has a known critical severity vulnerability, https://github.com/advisories/GHSA-rxg9-xrhp-64gj

### How to diagnose

Normally, the error message indicates the problematic project. However, you can also find it using the following command:

```powershell
dotnet list Lanceur.Tests.csproj package --include-transitive > output.txt
````

Check the file `output.txt`; you will find the project that requires this package.

The best solution is to execute this command:

```powershell
dotnet restore Lanceur.Tests.csproj /p:GenerateRestoreGraphFile=true
```

You will find the output file in `../obj/project.assets.json`.

### How to fix

In this specific case, you can force the updated package by adding the following code to the `csproj` file:

```xml
<PackageReference Include="System.Drawing.Common" Version="8.0.0" />
```

In this specific case, the problematic package is `Microsoft.Toolkit.Uwp.Notifications`:

```json
      "Microsoft.Toolkit.Uwp.Notifications/7.1.3": {
        "type": "package",
        "dependencies": {
          "System.Drawing.Common": "4.7.0"
        },
        "compile": {
          "lib/net5.0-windows10.0.17763/Microsoft.Toolkit.Uwp.Notifications.dll": {
            "related": ".pdb;.xml"
          }
        },
        "runtime": {
          "lib/net5.0-windows10.0.17763/Microsoft.Toolkit.Uwp.Notifications.dll": {
            "related": ".pdb;.xml"
          }
        }
      }
```