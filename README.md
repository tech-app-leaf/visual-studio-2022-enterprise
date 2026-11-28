<h1 align="center">Visual Studio 2022 Enterprise - .NET and C++ Development Suite on Windows 10/11</h1>

<p align="center"><i>Visual Studio 2022 Enterprise is a full-featured IDE for Windows 10/11 that builds, debugs, tests, and profiles .NET, C++, and web applications for enterprise teams. This page documents its requirements, configuration paths, keyboard shortcuts, command-line flags, and troubleshooting steps for administrators and power users.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-2563eb?style=flat" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Visual Studio 2022 Enterprise on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://tech-app-leaf.github.io/visual-studio-2022-enterprise/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#edition-comparison">Edition Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Visual Studio 2022 Enterprise is a 64-bit integrated development environment (IDE) from Microsoft, distributed as a signed installer with workload-based component selection. This section summarizes its capabilities and target audience.

### What It Does

Compiles, debugs, tests, and profiles .NET (C#, F#, VB), C++ (MSVC, CMake), and web (ASP.NET, Blazor, JavaScript/TypeScript) projects. It includes IntelliSense, Live Unit Testing, CodeLens, memory and CPU profilers, and Azure DevOps integration out of the box.

### Who It Is For

Enterprise development teams, DevOps engineers, and administrators who need centralized code policy, advanced diagnostics, and team-level tooling beyond what Community and Professional editions provide.

### What Ships in the Build

The Enterprise edition adds Live Unit Testing, IntelliTest, code clone detection, memory and CPU profiling with diagnostic tooling, static analysis rulesets, and Azure Test Plans / Azure DevOps integration. Workloads are installed on demand via the Visual Studio Installer.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1909 or later, 64-bit | Windows 11 (22H2 or later), 64-bit |
| CPU | 1.8 GHz quad-core | 3.0 GHz octa-core or better |
| RAM | 4 GB | 16 GB or more for large solutions |
| Display | 1280 x 720 (minimum resolution) | 1920 x 1080 dual monitor |
| Storage | 20 GB to 60 GB free depending on workloads | SSD with 100 GB free |
| .NET runtime | .NET Framework 4.7.2 or later for the IDE | .NET 8 SDK installed separately |

## Key Features

* **Live Unit Testing** , continuously rebuilds and runs affected tests on save and surfaces coverage in the editor gutter.
* **Diagnostic tools** , records CPU and memory timelines during a debug session and correlates snapshots to source lines.
* **CodeLens** , annotates methods and classes with references, authors, tests, and change history inline.
* **Code clone detection** , finds duplicated and near-duplicated code blocks across the solution and suggests refactors.
* **IntelliTest** , generates candidate unit tests against .NET methods and reports coverage and assertion candidates.
* **Azure DevOps integration** , connects to repos, boards, pipelines, and Test Plans from within the IDE.
* **CMake and MSVC toolchains** , configures, builds, and debugs native C++ projects with MSBuild or Ninja.
* **Snapshot Debugger** , captures managed stack snapshots from live Azure App Service instances for offline debugging.

## Configuration

### Configuration files and folders

| Path | Purpose |
|---|---|
| `%LOCALAPPDATA%\Microsoft\VisualStudio\17.0_<instanceId>` | Per-instance settings, component cache, and activity logs |
| `%APPDATA%\Microsoft\VisualStudio\17.0_<instanceId>` | Roaming user settings, window layout, and keybindings |
| `%PROGRAMDATA%\Microsoft\VisualStudio\Packages` | Offline installer payload and package cache |
| `%USERPROFILE%\.vs\<SolutionName>` | Per-solution `.suo`, `.user`, and `.vsidx` state |
| `%TEMP%\VSLogs` | Verbose diagnostic logs when `/Log` is enabled |
| `%ProgramFiles%\Microsoft Visual Studio\2022\Enterprise` | IDE binaries and shared MSBuild targets |

### Key settings

| Setting | Default | Notes |
|---|---|---|
| Update channel | Stable (LTSC) | Change to Preview for newer builds; reconfigurable in Visual Studio Installer |
| Telemetry level | Full | Set to Off via Tools > Options > Privacy or group policy |
| Auto-update | Enabled | Disable via Visual Studio Installer for controlled rollout |
| Log verbosity | Standard | Raise using the `/Log` switch or devenv activity log |
| Keyboard scheme | Visual C# 2005 | Switch to Visual Studio Code or ReSharper schemes in Options > Keyboard |
| Code style enforcement | Warning | Enforce via `.editorconfig` and `Directory.Build.props` |
| Live Unit Testing | Disabled per solution | Enable per project or solution in Test menu |

## Edition Comparison

| Edition | Component licensing | Advanced diagnostics | Max team size | Best for |
|---|---|---|---|---|
| Community | Individual, small teams | Debugger only | 5 developers | Open source and student projects |
| Professional | Per seat | Diagnostics window | No enforced cap | Small professional teams |
| Enterprise | Per seat with MSDN | Live Unit Testing, IntelliTest, snapshot debugger, profilers | No enforced cap | Enterprise teams with Azure DevOps |
| Build Tools | Build agents only | None | N/A | CI agents without an IDE license |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Go to all (solution-wide search) | Ctrl+T |
| Quick launch / search settings | Ctrl+Q |
| Build solution | Ctrl+Shift+B |
| Start debugging | F5 |
| Start without debugging | Ctrl+F5 |
| Toggle breakpoint | F9 |
| Step over / step into | F10 / F11 |
| Run tests in current context | Ctrl+R, T |
| Live Unit Testing toggle | Ctrl+E, L |
| Solution Explorer focus | Ctrl+Alt+L |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `/Log` | Path to log file | Write an activity log for diagnosing startup and load failures |
| `/ResetSettings` | None | Restore the IDE to factory default settings |
| `/SafeMode` | None | Start with third-party add-ins disabled |
| `/RootSuffix` | Suffix string | Launch an isolated instance with its own settings hive |
| `/Build` | Solution path or project | Build the specified solution from the command line |
| `/Run` | Solution path | Launch the debugger on the given solution |
| `/Command` | Command name | Execute a named IDE command after startup |
| `/UpdateConfiguration` | Configuration path | Apply a `.vsconfig` workload definition during setup |

```bash
devenv "C:\src\Contoso.sln" /Build "Release|x64" /Log "%TEMP%\vs_build.log"
```

| Exit Code | Meaning |
|---|---|
| 0 | Operation completed successfully |
| 1 | Build failed or a command returned an error |
| 2 | Invalid argument or missing solution file |
| 3 | IDE refused to start (license or add-in failure) |

## Troubleshooting

### IDE fails to start after an update

Symptom: launch aborts with a "The operation could not be completed" dialog before the splash closes.

1. Run `devenv /SafeMode` to bypass add-ins and confirm the failure origin.
2. Rename `%LOCALAPPDATA%\Microsoft\VisualStudio\17.0_<instanceId>` to force a fresh settings hive.
3. Run `devenv /ResetSettings` from an elevated prompt.
4. Repair the installation from Visual Studio Installer.

### Live Unit Testing stalls on large solutions

Symptom: the LUT gutter markers never resolve and CPU remains pinned above 90 percent.

1. Exclude the largest test projects from LUT via `lutconfig` exclusions.
2. Raise the machine RAM or reduce parallel test assembly count in Options > Live Unit Testing.
3. Clear the TestResults cache under `%TEMP%\VSLogs`.
4. Rebuild the solution before re-enabling LUT.

### Builds fail with MSB3021 or file lock errors

Symptom: MSBuild cannot copy output files because `VBCSCompiler.exe` or the test host still holds handles.

1. Close all debugger sessions and stop the Test Explorer run.
2. End `VBCSCompiler.exe` and `testhost.exe` from Task Manager.
3. Add `<UseSharedCompilation>false</UseSharedCompilation>` to the affected project temporarily.
4. Rebuild from a clean state.

### Azure DevOps sign-in loops

Symptom: the Account settings dialog prompts for credentials repeatedly and never completes.

1. Sign out of all accounts under File > Account Settings.
2. Clear the token cache under `%LOCALAPPDATA%\Microsoft\IdentityCache`.
3. Reauthenticate using a fresh browser session.
4. Verify the system clock is accurate and the tenant allows the account.

## FAQ

### Can I run Enterprise side by side with an earlier Visual Studio install?

Yes. Each major version uses a distinct instance identifier (`17.0_<instanceId>`), and the installer supports parallel side-by-side installations without sharing the component cache.

### How does the `/UpdateConfiguration` flag work during silent install?

Point it at a `.vsconfig` file that lists required workload and component IDs; the bootstrapper applies that definition on top of the default Enterprise layout for unattended deployments.

### Does Live Unit Testing count against my Azure Test Plans quota?

No. LUT executes locally and reports coverage in the IDE; it does not publish results to Azure Test Plans unless you explicitly configure a test task in a pipeline.

## Notes

Visual Studio, .NET, Azure, and Windows are trademarks of Microsoft Corporation. Visual Studio 2022 Enterprise is distributed under a commercial license; this page documents configuration and usage only and is not affiliated with Microsoft.