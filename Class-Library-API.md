- [**HOME**](Home) > [**Class Library API**](Class-Library-API)

The class library reference contains links between the native API and the managed equivalent in `SharpDX` assemblies.

# Graphics 2D and 3D APIs

Managed | Native | Description
----- | ----- | -------
[`SharpDX.Direct3D9`](SharpDX-Direct3D9) | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/bb219837.aspx"><code>Direct3D9</code></a> | Microsoft Direct3D 9 graphics API (deprecated)
[`SharpDX.Direct2D1`](SharpDX-Direct2D1) | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/dd370990.aspx"><code>Direct2D1</code></a>, <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/dd368038.aspx"><code>DirectWrite</code></a>, <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ee719902.aspx"><code>WIC</code></a> | Direct2D is a hardware-accelerated, immediate-mode, 2-D graphics API that provides high performance and high-quality rendering for 2-D geometry, bitmaps, and text. The Direct2D API is designed to interoperate well with GDI, GDI+, and Direct3D.
[`SharpDX.Direct3D11`](SharpDX-Direct3D11) | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ff476080.aspx"><code>Direct3D11</code></a> | Microsoft Direct3D 11 graphics to create 3-D graphics for games and scientific and desktop applications.
[`SharpDX.Direct3D12`](SharpDX-Direct3D12) | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/dn903821.aspx"><code>Direct3D12</code></a> | The Direct3D 12 programming guide contains information about how to use the Direct3D 12 programmable pipeline to create a customized graphics engine.
[`SharpDX.D3DCompiler`](SharpDX-D3DCompiler) | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/dd607340.aspx"><code>D3DCompiler</code></a> | The Direct3D shader compiler API.
[`SharpDX.DXGI`](SharpDX-DXGI) | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/hh404534.aspx"><code>DXGI</code></a> | Microsoft DirectX Graphics Infrastructure (DXGI) handles enumerating graphics adapters, enumerating display modes, selecting buffer formats, sharing resources between processes (such as, between applications and the Desktop Window Manager (DWM)), and presenting rendered frames to a window or monitor for display.
[`SharpDX.DirectComposition`](SharpDX-DirectComposition) | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/hh437371.aspx"><code>DirectComposition</code></a> | Microsoft DirectComposition is a Windows component that enables high-performance bitmap composition with transforms, effects, and animation

# Input APIs

Managed | Native | Description
----- | ----- | -------
[`SharpDX.DirectInput`](SharpDX-DirectInput) | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ee416842.aspx"><code>DirectInput</code></a> | The DirectInput API is used to process data from a joystick, or other game controller. The use of DirectInput for keyboard and mouse input is not recommended. You should use Windows messages instead (deprecated)
[`SharpDX.XInput`](SharpDX-XInput) | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/hh405053.aspx"><code>XInput</code></a> | XInput Game Controller API enables applications to receive input from the Xbox 360 Controller for Windows.
[`SharpDX.RawInput`](SharpDX-RawInput) | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ms645536.aspx"><code>RawInput</code></a> | RawInput API

# Audio and Media APIs

Managed | Native | Description
----- | ----- | -------
[`SharpDX.XAudio2`](SharpDX-XAudio2) | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/hh405049.aspx"><code>XAudio2</code></a> | XAudio2 is a low-level audio API that provides signal processing and mixing foundation for developing high performance audio engines for games.
[`SharpDX.DirectSound`](SharpDX-DirectSound) | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ee416960.aspx"><code>DirectSound</code></a> | DirectSound API (deprecated)
[`SharpDX.MediaFoundation`](SharpDX-MediaFoundation) | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ms694197.aspx"><code>MediaFoundation</code></a> | Microsoft Media Foundation enables the development of applications and components for using digital media on Windows Vista and later.
