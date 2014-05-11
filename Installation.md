[**HOME**](Home) > [**INSTALLATION**](Installation)

The recommended way to use SharpDX into a project is to use nuget. Simply browse the SharpDX component you want to using the menu [Manage Nuget Packages](http://docs.nuget.org/docs/start-here/managing-nuget-packages-using-the-dialog) and nuget will resolve all the assembly dependencies automatically: 

[[/Images/NugetPackages.jpg]]

## DirectX versions, .NET platform and Windows versions

SharpDX nugets will automatically select the correct platform based on the type of project.

The SharpDX nuget distribution is providing the following platforms:

| SharpDX Platform |   Description |
| -----------------|---------------|
| `DirectX11-net20` | DirectX11 with .NET 2.0/3.5 support for **Desktop** platform |
| `DirectX11-net20` | DirectX11 with .NET 2.0/3.5 support for **Desktop** platform |
| `DirectX11-net40` | DirectX11 with .NET 4.0+ support for **Desktop** platform |
| `DirectX11_2-net40` | DirectX11.2 with .NET 4.0+ support for **Desktop** platform |
| `DirectX11_2-winrt` | DirectX11.2 with .NET 4.0+ support for **AppStore** platform |
| `DirectX11_2-wp81` | DirectX11.2 with .NET 4.0+ support for **Windows Phone Store** platform |
| `DirectX11_1-wp8-ARM` | DirectX11.1 with .NET 4.0+ support for **Windows Phone Silverlight ARM ** platform |
| `DirectX11_1-wp8-x86` | DirectX11.1 with .NET 4.0+ support for **Windows Phone Silverlight x86 ** platform |

### DirectX platforms
- `DirectX11` can require the machine to have installed the [DirectX End-User Runtimes (June 2010)](http://www.microsoft.com/en-us/download/details.aspx?id=8109) (or the SDK). For example if you are going to use `SharpDX.D3DCompiler`.
-  `DirectX11_2` is installed by default on **Windows8.x+** platform. These assemblies can also be used on **Windows 7** as long as you don't use some of the features introduced specifically for DirectX11.2

By default nuget packages are using signed versions of SharpDX assemblies: `DirectX11-Signed-net20`, `DirectX11-Signed-net40`, `DirectX11_2-Signed-net40`, `DirectX11_2-Signed-winrt`, `DirectX11_2-Signed-wp81`

### Windows platforms
- The **Desktop** platform: TODO
- The **AppStore** platform: TODO
- The **Windows Phone Store** platform: TODO
- The **Windows Phone Silverlight** platform: TODO

## TODO
- Add description about customizing DirectX11 version
- Add description about redirecting assemblies to SharpDX SDK (custom build)
- Add description about runtime required (Things like `SharpDX.D3DCompiler` -> `d3dcompiler_43.dll`)
- Add note about installing SharpDX.Toolkit.Game (and reload the project)
- Add restriction note about Windows Phone Silverlight concerning DllImports
- ...


