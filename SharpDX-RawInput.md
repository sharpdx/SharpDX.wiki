- [**HOME**](Home) > [**Class Library API**](Class-Library-API) > [**SharpDX.RawInput**](SharpDX-RawInput)

RawInput API

Content of the `SharpDX.RawInput` assembly equivalent to the native <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ms645536.aspx"><code>RawInput</code></a> API:

- <a href='#pi-Enumerations'>Enumerations</a>
- <a href='#pi-Structures'>Structures</a>
- <a href='#pi-Interfaces'>Interfaces</a>

# <a id="api-Enumerations">Enumerations</a>

Managed | Native | Description
----- | ----- | -------
`DeviceFlags` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ms645543.aspx"><code>RAW_DEVICE_FLAGS</code></a> | <p>There are many user-input devices beside the traditional keyboard and mouse. For example, user input can come from a joystick, a touch screen, a microphone, or other devices that allow great flexibility in user input. These devices are collectively known as Human Interface Devices (HIDs). The raw input API provides a stable and robust way for applications to accept raw input from any HID, including the keyboard and mouse.</p><p>This section covers the following topics:</p><p></p><ul><li>Raw</li><li>Registration</li><li>Reading</li></ul>
`DeviceType` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ms645543.aspx"><code>RAW_DEVICE_TYPE</code></a> | <p>There are many user-input devices beside the traditional keyboard and mouse. For example, user input can come from a joystick, a touch screen, a microphone, or other devices that allow great flexibility in user input. These devices are collectively known as Human Interface Devices (HIDs). The raw input API provides a stable and robust way for applications to accept raw input from any HID, including the keyboard and mouse.</p><p>This section covers the following topics:</p><p></p><ul><li>Raw</li><li>Registration</li><li>Reading</li></ul>
`KeyState` | `RAW_KEY_STATE` | No documentation.
`MouseButtonFlags` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ms645543.aspx"><code>RAW_MOUSE_BUTTON_FLAGS</code></a> | <p>There are many user-input devices beside the traditional keyboard and mouse. For example, user input can come from a joystick, a touch screen, a microphone, or other devices that allow great flexibility in user input. These devices are collectively known as Human Interface Devices (HIDs). The raw input API provides a stable and robust way for applications to accept raw input from any HID, including the keyboard and mouse.</p><p>This section covers the following topics:</p><p></p><ul><li>Raw</li><li>Registration</li><li>Reading</li></ul>
`MouseMode` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ms645543.aspx"><code>RAW_MOUSE_MODE</code></a> | <p>There are many user-input devices beside the traditional keyboard and mouse. For example, user input can come from a joystick, a touch screen, a microphone, or other devices that allow great flexibility in user input. These devices are collectively known as Human Interface Devices (HIDs). The raw input API provides a stable and robust way for applications to accept raw input from any HID, including the keyboard and mouse.</p><p>This section covers the following topics:</p><p></p><ul><li>Raw</li><li>Registration</li><li>Reading</li></ul>
`RawInputDataType` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ff561902.aspx"><code>RAW_INPUT_DATA_TYPE</code></a> | No documentation.
`RawInputDeviceInfoType` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ms645543.aspx"><code>RAW_INPUT_DEVICE_INFO_TYPE</code></a> | <p>There are many user-input devices beside the traditional keyboard and mouse. For example, user input can come from a joystick, a touch screen, a microphone, or other devices that allow great flexibility in user input. These devices are collectively known as Human Interface Devices (HIDs). The raw input API provides a stable and robust way for applications to accept raw input from any HID, including the keyboard and mouse.</p><p>This section covers the following topics:</p><p></p><ul><li>Raw</li><li>Registration</li><li>Reading</li></ul>
`ScanCodeFlags` | `RAW_SCAN_CODE_FLAGS` | No documentation.

# <a id="api-Structures">Structures</a>

Managed | Native | Description
----- | ----- | -------
`AssemblyDoc` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ms645536.aspx"><code>RawInput</code></a> | The <see cref="A:SharpDX.RawInput" /> assembly provides managed RawInput API.
`DeviceInfo` | `???` | Defines the raw input data coming from any device.
`KeyboardInfo` | `???` | Defines the raw input data coming from the specified keyboard.
`MouseInfo` | `???` | Defines the raw input data coming from the specified mouse.
`NamespaceDoc` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ms645536.aspx"><code>RawInput</code></a> | The <see cref="N:SharpDX.RawInput" /> namespace provides a managed RawInput API.
`RawDeviceInformation` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ms645581.aspx"><code>RID_DEVICE_INFO</code></a> | <p>Defines the raw input data coming from any device. </p>
`RawDeviceInformationHid` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ms645584.aspx"><code>RID_DEVICE_INFO_HID</code></a> | <p>Defines the raw input data coming from the specified Human Interface Device (HID). </p>
`RawDeviceInformationKeyboard` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ms645587.aspx"><code>RID_DEVICE_INFO_KEYBOARD</code></a> | <p>Defines the raw input data coming from the specified keyboard. </p>
`RawDeviceInformationMouse` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ms645589.aspx"><code>RID_DEVICE_INFO_MOUSE</code></a> | <p>Defines the raw input data coming from the specified mouse.</p>
`RawHid` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ms645549.aspx"><code>RAWHID</code></a> | <p>Describes the format of the raw input from a Human Interface Device (HID). </p>
`RawInput` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ms645536.aspx"><code>RAWINPUT</code></a> | <p>This section describes how the system provides raw input to your application and how an application receives and processes that input. Raw input is sometimes referred to as generic input. </p>
`RawInputDevice` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ms645565.aspx"><code>RAWINPUTDEVICE</code></a> | <p>Defines information for the raw input devices. </p>
`RawInputDevicelist` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ms645568.aspx"><code>RAWINPUTDEVICELIST</code></a> | <p>Contains information about a raw input device.</p>
`RawInputHeader` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ms645571.aspx"><code>RAWINPUTHEADER</code></a> | <p>Contains the header information that is part of the raw input data. </p>
`RawInputInner0` | `RAWINPUT_INNER_0` | No documentation.
`RawKeyboard` | <a href="https://msdn.microsoft.com/en-us/library/windows/desktop/ms645575.aspx"><code>RAWKEYBOARD</code></a> | <p>Contains information about the state of the keyboard. </p>

# <a id="api-Interfaces">Interfaces</a>

Managed | Native | Description
----- | ----- | -------

