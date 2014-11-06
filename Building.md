*This is a preliminary page that explains how to build SharpDX, some scenarios are being covered, others might follow in the future.*

## Scenario 1: Windows 8.1 x64, Visual Studio 2013 Update 2

You need the following dependencies:

**Microsoft Windows SDK for Windows 7 and .NET Framework 4 (ISO)**

http://www.microsoft.com/en-us/download/details.aspx?id=8442

GRMSDKX_EN_DVD.iso

**DirectX Software Development Kit**

www.microsoft.com/en-us/download/details.aspx?id=6812

DXSDK_Jun10.exe

### Instructions

Step 1 : Windows SDK

If you try to install the Windows SDK, it should fail with the error code 5100. This is because a newer version of Microsoft Visual C++ 2010 Redistributable is already installed (http://support.microsoft.com/kb/2717426). Solution is to uninstall both versions (x86, x64) then the Windows SDK installation process should succeed.

Step 2 : DirectX SDK

The installation process succeeds with no warnings on such environment. If you ever happen to experience some errors or issues it is advised that you take a look at the log file generated and search the Internet for possible fixes to given error codes.

Step 3 : Build SharpDX

Fork SharpDX (https://github.com/sharpdx/SharpDX), open the SharpDX.sln solution file and choose the configuration you wish to build (Net40, Win8, etc ...). Build the solution. The process will take a few minutes since it will generate code from the C++ headers. When building is successful, refer to the .\Bin folder for the produced DLLs.
.