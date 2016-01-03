- [**HOME**](Home) > [**Class Library API**](Class-Library-API) > [**SharpDX.XInput**](SharpDX-XInput)

XInput Game Controller API enables applications to receive input from the Xbox 360 Controller for Windows.

Content of the `SharpDX.XInput` assembly equivalent to the native <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/hh405053.aspx"><code>XInput</code></a> API:

- <a href='#pi-Enumerations'>Enumerations</a>
- <a href='#pi-Structures'>Structures</a>
- <a href='#pi-Interfaces'>Interfaces</a>

# <a id="api-Enumerations">Enumerations</a>

Managed | Native | Description
----- | ----- | -------
`BatteryDeviceType` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/microsoft.directx_sdk.reference.xinputgetbatteryinformation.aspx"><code>BATTERY_DEVTYPE</code></a> | <p>Retrieves the battery type and charge status of a wireless controller.</p>
`BatteryLevel` | `BATTERY_LEVEL` | No documentation.
`BatteryType` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/microsoft.directx_sdk.reference.xinput_battery_information.aspx"><code>BATTERY_TYPE</code></a> | <p>Contains information on battery type and charge state.</p>
`CapabilityFlags` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/microsoft.directx_sdk.reference.xinput_capabilities.aspx"><code>XINPUT_CAPS_FLAGS</code></a> | <p>Describes the capabilities of a connected controller. The <strong><see cref="M:SharpDX.XInput.XInput.XInputGetCapabilities(System.Int32,SharpDX.XInput.DeviceQueryType,SharpDX.XInput.Capabilities@)" /></strong> function returns <strong><see cref="T:SharpDX.XInput.Capabilities" /></strong>. </p>
`DeviceQueryType` | `XINPUT_DEVQUERYTYPE` | No documentation.
`DeviceSubType` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/hh405050.aspx"><code>XINPUT_DEVSUBTYPE</code></a> | <p>A table of controller subtypes available in XInput.</p>
`DeviceType` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/microsoft.directx_sdk.reference.xinput_capabilities.aspx"><code>XINPUT_DEVTYPE</code></a> | <p>Describes the capabilities of a connected controller. The <strong><see cref="M:SharpDX.XInput.XInput.XInputGetCapabilities(System.Int32,SharpDX.XInput.DeviceQueryType,SharpDX.XInput.Capabilities@)" /></strong> function returns <strong><see cref="T:SharpDX.XInput.Capabilities" /></strong>. </p>
`GamepadButtonFlags` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/microsoft.directx_sdk.reference.xinput_gamepad.aspx"><code>XINPUT_GAMEPAD_BUTTON_FLAGS</code></a> | <p>Describes the current state of the Xbox 360 Controller.</p>
`GamepadKeyCode` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/microsoft.directx_sdk.reference.xinput_keystroke.aspx"><code>XINPUT_GAMEPAD_KEY_CODE</code></a> | <p>Specifies keystroke data returned by <strong><see cref="M:SharpDX.XInput.XInput.XInputGetKeystroke(System.Int32,System.Int32,SharpDX.XInput.Keystroke@)" /></strong>.</p>
`KeyStrokeFlags` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/microsoft.directx_sdk.reference.xinput_keystroke.aspx"><code>XINPUT_KEYSTROKE_FLAGS</code></a> | <p>Specifies keystroke data returned by <strong><see cref="M:SharpDX.XInput.XInput.XInputGetKeystroke(System.Int32,System.Int32,SharpDX.XInput.Keystroke@)" /></strong>.</p>
`UserIndex` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/microsoft.directx_sdk.reference.xinputgetkeystroke.aspx"><code>XUSER_INDEX</code></a> | <p>Retrieves a gamepad input event.</p>

# <a id="api-Structures">Structures</a>

Managed | Native | Description
----- | ----- | -------
`AssemblyDoc` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/hh405053.aspx"><code>XInput</code></a> | The <see cref="A:SharpDX.XInput" /> assembly provides managed XInput API.
`BatteryInformation` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/microsoft.directx_sdk.reference.xinput_battery_information.aspx"><code>XINPUT_BATTERY_INFORMATION</code></a> | <p>Contains information on battery type and charge state.</p>
`Capabilities` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/microsoft.directx_sdk.reference.xinput_capabilities.aspx"><code>XINPUT_CAPABILITIES</code></a> | <p>Describes the capabilities of a connected controller. The <strong><see cref="M:SharpDX.XInput.XInput.XInputGetCapabilities(System.Int32,SharpDX.XInput.DeviceQueryType,SharpDX.XInput.Capabilities@)" /></strong> function returns <strong><see cref="T:SharpDX.XInput.Capabilities" /></strong>. </p>
`Gamepad` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/microsoft.directx_sdk.reference.xinput_gamepad.aspx"><code>XINPUT_GAMEPAD</code></a> | <p>Describes the current state of the Xbox 360 Controller.</p>
`Keystroke` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/microsoft.directx_sdk.reference.xinput_keystroke.aspx"><code>XINPUT_KEYSTROKE</code></a> | <p>Specifies keystroke data returned by <strong><see cref="M:SharpDX.XInput.XInput.XInputGetKeystroke(System.Int32,System.Int32,SharpDX.XInput.Keystroke@)" /></strong>.</p>
`NamespaceDoc` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/hh405053.aspx"><code>XInput</code></a> | The <see cref="N:SharpDX.XInput" /> namespace provides a managed XInput API.
`State` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/microsoft.directx_sdk.reference.xinput_state.aspx"><code>XINPUT_STATE</code></a> | <p>Represents the state of a controller.</p>
`Vibration` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/microsoft.directx_sdk.reference.xinput_vibration.aspx"><code>XINPUT_VIBRATION</code></a> | <p>Specifies motor speed levels for the vibration function of a controller.</p>

# <a id="api-Interfaces">Interfaces</a>

Managed | Native | Description
----- | ----- | -------

