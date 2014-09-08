[**HOME**](Home) > [**INSTALLATION**](Installation)

The recommended way to use SharpDX into a project is to use nuget. Simply browse the SharpDX component you want to using the menu [Manage Nuget Packages](http://docs.nuget.org/docs/start-here/managing-nuget-packages-using-the-dialog) and nuget will resolve all the assembly dependencies automatically: 

[[/Images/NugetPackages.jpg]]

## DirectX versions, .NET platform and Windows versions

SharpDX nugets will automatically select the correct platform based on the type of project.

The SharpDX nuget distribution is providing the following platforms:

| SharpDX Platform |   DirectX  |   .NET    | OS    |
| -----------------|------------|-----------|-------|
| `DirectX11-net20` | DirectX11 |  2.0-3.5  | Windows Desktop XP, Vista, 7, 8+ |
| `DirectX11-net40` | DirectX11 |  4.0+  | Windows Desktop XP, Vista, 7, 8+ |
| `DirectX11_2-net40` | DirectX11.2 | 4.0+ | Windows Desktop Vista\*, 7\*, 8+ |
| `DirectX11_2-winrt` | DirectX11.2 | 4.0+ | Windows App Store |
| `DirectX11_2-wp81` | DirectX11.2 | 4.0+ | Windows Phone Store |
| `DirectX11_1-wp8-ARM` | DirectX11.1 | 4.0+ | Windows Phone Silverlight ARM |
| `DirectX11_1-wp8-x86` | DirectX11.1 | 4.0+ | Windows Phone Silverlight x86 |

### DirectX platforms
- `DirectX11` can require the machine to have installed the [DirectX End-User Runtimes (June 2010)](http://www.microsoft.com/en-us/download/details.aspx?id=8109) (or the SDK). For example if you are going to use `SharpDX.D3DCompiler`.
-  `DirectX11_2` is installed by default on **Windows8.x+** platform. These assemblies can also be used on **Windows Vista and 7** as long as you don't use some of the features introduced specifically for DirectX11.2. Some of the features for Windows 8 are available on Windows 7 when the [Platform Update for Windows 7](http://msdn.microsoft.com/en-us/library/jj863687.aspx) is installed

By default nuget packages are using signed versions of SharpDX assemblies based on the .NET platform:

- net20: `DirectX11-Signed-net20` for Desktop
- net40: `DirectX11-Signed-net40` for Desktop
  - For DirectX11.2, `DirectX11_2-Signed-net40` for Desktop is automatically selected when defining the `SharpDXDirectXVersion` property to `DirectX11_2`, see below
- net40Core: `DirectX11_2-Signed-winrt` for AppStore
- WindwowsPhoneApp: `DirectX11_2-Signed-wp81` for Windows Phone 8.1 Store
- sl40: `DirectX11_1-wp8-ARM/x86` for Windows Phone 8.x Silverlight


The following table described which DirectX API is accessible on each platform:


| DirectX API      |    Desktop     | 8.1 App Store | 8.1 Phone Store| 8.0 Phone |
|------------------|:--------------:|:-------------:|:--------------:|:---------:|
|Direct3D9         |      Yes       |      -        |      -         |     -     |
|Direct3D10        |      Yes       |      -        |      -         |     -     |
|Direct3D11        |      Yes       |     Yes       |     Yes        |    Yes    |
|Direct3D11.1      |      Yes       |     Yes       |     Yes        |    Yes    |
|Direct3D11.2      |      Yes       |     Yes       |     Yes        |     -     |
|D3DCompiler       |      Yes       |     Yes       |     Yes        |     -     |
|Direct2D1         |      Yes       |     Yes       |     Yes        |     -     |
|Direct2D1.1       |      Yes       |     Yes       |     Yes        |     -     |
|DirectWrite       |      Yes       |     Yes       |     Yes        |     -     |
|DirectWrite1      |      Yes       |     Yes       |     Yes        |     -     |
|DirectComposition |      Yes       |      -        |      -         |     -     |
|DirectManipulation|      Yes       |      -        |      -         |     -     |
|DXGI              |      Yes       |     Yes       |     Yes        |    Yes    |
|DXGI1.2           |      Yes       |     Yes       |     Yes        |    Yes    |
|XAudio2           |      Yes       |     Yes       |     Yes        |    Yes    |
|MediaFoundation   |      Yes       |     Yes*      |     Yes*       |    Yes**  |
|DirectInput       |      Yes       |      -        |      -         |     -     |
|DirectSound       |      Yes       |      -        |      -         |     -     |
|RawInput          |      Yes       |      -        |      -         |     -     |
|XInput            |      Yes       |     Yes       |      -         |     -     |
|XAct3             |      Yes       |      -        |      -         |     -     |
|WIC               |      Yes       |     Yes       |     Yes        |     -     |

### Windows platforms
- The **Desktop** platform: TODO
- The **AppStore** platform: TODO
- The **Windows Phone Store** platform: TODO
- The **Windows Phone Silverlight** platform: TODO

### Advanced Configurations
When using nuget packages, you can override the default behaviour of selecting the packages or from which location assemblies should be loaded, by simply adding a property to your project (or a global environment variable):

- `SharpDXDirectXVersion`, by default selected for DirectX11 for desktop (cannot modified it for other platforms). Can be override by defining `<SharpDXDirectXVersion>DirectX11_2</SharpDXDirectXVersion>`  
- `SharpDXNoSigned`, to select only non-signed assemblies (default is using signed assemblies), set this property to **true** like this `<SharpDXNoSigned>true</SharpDXNoSigned>`
- `SharpDXPackageDir`, root directory where assemblies must be loaded (default to where SharpDX2.6.0 is located in the nuget `packages` directory). In case you are developing with SharpDX and rebuilding from the source, you can set this variable to directly point to the SharpDX source folder (and by also setting `SharpDXNoSigned` property to **true**) 

## TODO
- Add description about runtime required (Things like `SharpDX.D3DCompiler` -> `d3dcompiler_43.dll`)
- Add note about installing SharpDX.Toolkit.Game (and reload the project)
- Add restriction note about Windows Phone Silverlight concerning DllImports
