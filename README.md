# LessMSI 2.12.10 Download for Windows (x64)

![version](https://img.shields.io/badge/version-2.12.10-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20%7C%20Server-0078D4) ![installer](https://img.shields.io/badge/installer-725_KB-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Introduction

LessMSI opens an MSI package, shows its tables and extracts the files inside without running the installer or touching the registry.

<p align="center">
  <a href="https://www.bing.com/search?q=lessmsi&setlang=en-us&cc=us" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-LessMSI_2.12.10_%C2%B7_725_KB-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download LessMSI">
  </a>
</p>

| | |
|---|---|
| **Version** | 2.12.10 |
| **OS** | Windows 11, Windows 10, Windows Server 2016 and newer (x64) |
| **License** | Free (MIT) |
| **Size** | 725 KB |
| **SHA-256** | Published with the release assets |

## Key Features

An MSI is a database, not an archive. Files, registry keys, shortcuts and custom actions are rows in tables, and the installer decides at run time which rows apply. LessMSI reads those tables directly, so it can show what a package would do before anything is written to disk.

The extraction view lists every file in the package with its target path, size and component. Selecting a subset and pressing **Extract** writes the files to a folder in the layout the installer would have used, including the directory structure from the Directory table.

The table view is for inspection: Property, Feature, Component, File, Registry and CustomAction are all readable, and any table can be exported to CSV. That is how you find the product code, the upgrade code or the condition that makes a feature install only on a server OS.

The command line does the same work without the window: `lessmsi x package.msi output` extracts, `lessmsi l package.msi` lists. It is the part that fits into scripts, and the part most guides skip.

A practical limit worth knowing: LessMSI reads the MSI database, but it does not evaluate conditions. If a component is marked to install only on a server OS, extraction still writes it, because there is no installer to evaluate the condition. That is useful for inspection and misleading for reproducing an installation.

The tool reads, it does not repair. If an MSI fails because a custom action is broken, LessMSI tells you which action and what it calls, but the fix belongs in the package or in the original installer.

## Works with

| | |
|---|---|
| **Operating system** | Windows 11, Windows 10, Windows Server 2016, 2019, 2022 |
| **Runtime** | .NET Framework 4.8 (installed by default on Windows 11) |
| **Input formats** | MSI, MSP; nested cabinets are unpacked automatically |
| **Architecture** | x64 and x86 packages, any platform the MSI targets |
| **Command line** | `lessmsi x <msi> <folder>` and `lessmsi l <msi>` |
| **Rights** | Standard user for extraction; administrator only to read packages in protected folders |
| **Disk** | About 20 MB for the application; extracted files take their own space |
| **Network** | Not required |

## Install

1. Download `lessmsi-v2.12.10.zip` and unpack it into a folder such as `C:\Tools\lessmsi`.
2. Run `lessmsi.exe`. If Windows shows a SmartScreen prompt, choose **More info → Run anyway**; the binary is unsigned because the project ships builds from a public pipeline.
3. Pick an MSI with **File → Open** and wait for the tables to load. Large packages take a few seconds.
4. Switch to the **Extract** tab, clear the selection, tick only the files you need, and choose an output folder.
5. For repeatable work, skip the window and call the command line from the same folder.
6. To check a package before deploying it, open the Property table and read ProductCode, ProductVersion and UpgradeCode. Those three values identify the package better than its file name.

## Silent install

```cmd
lessmsi x "C:\Packages\app.msi" "C:\Extracted\app"
```

There is no installer and nothing to register: the zip is the application. Copy the folder to a build agent or a share and call `lessmsi.exe` from a script. The exit code is 0 on success, which makes it safe to chain with other packaging steps.

## Verify the download

The project publishes no checksum of its own on the releases page, so the SHA-256 in the release assets here is the reference. Compute it after download and compare; a 725 KB file that arrives at a different size is a truncated download, not a new build.

```powershell
Get-FileHash .\lessmsi-v2.12.10.zip -Algorithm SHA256
```

## Troubleshooting

**The window opens but tables stay empty.** The package is an MSIX or a bootstrapper, not an MSI. Extract the bundle first, then open the inner MSI.

**Extraction writes nothing.** No files were selected in the Extract tab. Switch to **Select all** or tick the components you need.

**Files land in a flat folder.** Use the command line with an output folder; the GUI keeps the last used option and may have **flat** enabled.

**SmartScreen blocks the exe.** The build is unsigned. Verify the hash first, then allow the file; do not disable SmartScreen globally.

## FAQ

**Does extraction run custom actions?**

No. LessMSI only reads the tables and copies files; nothing in the package executes.

**Can it extract an MSI that requires a licence key?**

Yes. The key is applied by the installer, not by the database, so extraction is unaffected.

**Does it work on MSIX?**

No. MSIX is a different container; unpack it with `MakeAppx.exe` and then inspect the inner MSI if there is one.

**Is the command line the same on all versions?**

Since 2.x, yes: `lessmsi x` for extraction and `lessmsi l` for listing. Older 1.x builds used different switches.

Unpack the zip, open the MSI, tick the files you need and press Extract — the folder fills in a second, and the installer never runs.
