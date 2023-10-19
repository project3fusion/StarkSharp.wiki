### What is a Platform in StarkSharp?

StarkSharp offers support for a range of platforms, each of which provides methods to manage Starknet interactions. Since there are so many platforms supported, StarkSharp requires you to specify your platform. To do so, you'll need to define the platform within the code.

### Specifying the Platform

To create a platform in StarkSharp, follow the steps below:

**Import Necessary Libraries** 

Ensure you've imported the required StarkSharp libraries.

`
using StarkSharp.Platforms;
`

**Platform Definition** 

A platform can be defined using the **[Platform].New** method. This method expects an argument **PlatformConnectorType.[Type]**.

**Supported Platforms**

[<img src="https://img.shields.io/badge/.NET-DotNetPlatform-blue">](./StarkSharp/StarkSharp.Docs/Platforms/DotNet/Setup.md)
[<img src="https://img.shields.io/badge/ASP.NET-AspNetPlatform-blue">](./StarkSharp/StarkSharp.Docs/Platforms/ASP.Net/Setup.md)
[<img src="https://img.shields.io/badge/CryEngine-CryEnginePlatform-blue">](./StarkSharp/StarkSharp.Docs/Platforms/CryEngine/Setup.md)
[<img src="https://img.shields.io/badge/Godot-GodotPlatform-blue">](./StarkSharp/StarkSharp.Docs/Platforms/Godot/Setup.md)
[<img src="https://img.shields.io/badge/Unity-UnityPlatform-blue">](./StarkSharp/StarkSharp.Docs/Platforms/Unity/Setup.md)
[<img src="https://img.shields.io/badge/WinForms-WinFormsPlatform-blue">](./StarkSharp/StarkSharp.Docs/Platforms/WinForms/Setup.md)

**Supported Platform Connector Types:**

[<img src="https://img.shields.io/badge/.NET-RPC, Sharpion-blue">](./StarkSharp/StarkSharp.Docs/Platforms/DotNet/Setup.md)
[<img src="https://img.shields.io/badge/ASP.NET-RPC-blue">](./StarkSharp/StarkSharp.Docs/Platforms/ASP.Net/Setup.md)
[<img src="https://img.shields.io/badge/CryEngine-RPC-blue">](./StarkSharp/StarkSharp.Docs/Platforms/CryEngine/Setup.md)
[<img src="https://img.shields.io/badge/Godot-RPC, WebGL-blue">](./StarkSharp/StarkSharp.Docs/Platforms/Godot/Setup.md)
[<img src="https://img.shields.io/badge/Unity-RPC, WebGL, Sharpion-blue">](./StarkSharp/StarkSharp.Docs/Platforms/Unity/Setup.md)
[<img src="https://img.shields.io/badge/WinForms-RPC-blue">](./StarkSharp/StarkSharp.Docs/Platforms/WinForms/Setup.md)

**Example**

`
Platform myNewPlatform = DotNetPlatform.New(PlatformConnectorType.Sharpion);
`

**Supported Interactions**

- **RPC:** CallContract
- **Sharpion:** ConnectWallet, SendTransaction
- **WebGL:** ConnectWallet, SendTransaction