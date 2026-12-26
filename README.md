<h1 align="center">WinUI 3 Designer for Visual Studio</h1>
<p align="center">Design and preview WinUI 3 layouts in Visual Studio.</p>

![preview](src/WinUIDesigner.Vsix/Resources/preview.png)

## Usage

[![Visual Studio Marketplace Version](https://vsmarketplacebadges.dev/version/0x5BFA.WinUIDesigner.svg)](https://marketplace.visualstudio.com/items?itemName=0x5BFA.WinUIDesigner)

Download and open a vsix file from Visual Studio Marketplace. WinUI 3 designer will be automatically available for WinUI 3 projects.

## Limitations

- Only C# WinUI projects are supported.
- x86 is not supported.
- `Window` and its subclasses cannot be previewed; only `FrameworkElement` subclasses are supported.
- Windows App SDK 2.5.1 is required.
- In a multi-targeted project (for example an Uno Platform project), the Windows target (`net*-windows10.0.*`) must be the active target framework of the project that contains the XAML file. For any other target Visual Studio does not ask this extension, and the design view shows neither a preview nor an explanation. Uno.Sdk projects select the Windows App SDK version with the `WinAppSdkVersion` property.
- The same goes for a multi-targeted library that the project references. Visual Studio gives the designer the build of the library for the target that is selected for it, and the controls of a build for another platform are not WinUI controls: the designer then reports `XDG0048` and `XDG0012` errors for every element of such a control and shows "Invalid Markup". With Uno.Sdk the selection is the `_UnoSelectedTargetFramework` property of the `.csproj.user` file of the library; set it to the Windows target, and reload the solution.

## Architecture

See [Architecture](docs/architecture.md) for the Visual Studio designer's processing flow and implementation details.

```mermaid
flowchart TB
    VS["Visual Studio designer"] -->|Load extension| VSIX["WinUIDesigner.Vsix"]
    VSIX -->|Stage and launch through the VS host| SURFACE["WinUISurface.exe"]
    VS <-->|Designer protocol over pipes| SURFACE
    SURFACE -->|Native diagnostics| TAP["WinUIDesigner.DiagnosticsTap.dll"]
    TAP <-->|XAML diagnostics| XAML["WinUI 3 XAML runtime"]
    SURFACE -->|Create and update objects| XAML
```

## Diagnostics

Log files are written to `%LOCALAPPDATA%\WinUIDesigner\Logs`. Check `Options` > `WinUI Designer` in Visual Studio.
