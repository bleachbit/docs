---
title: "How to install BleachBit on Windows"
subtitle: "Step-by-step guide"
description: "Step-by-step guide to installing BleachBit on Windows, covering system requirements, the standard installer, portable mode, and silent installation."
nav_title: "Windows Install"
category: doc
date: 2015-09-30 20:37:24
order: 1
---

For Windows 10 or 11 (32-bit or 64-bit), [download BleachBit 6.0.6 for Windows](https://www.bleachbit.org/download/windows).

For Windows XP, Vista, 7, or 8, [download BleachBit 4.7.0](https://www.bleachbit.org/bleachbit-windows-7).

## Hardware requirements

- **CPU**: Any x86 (32-bit) or x86-64 (64-bit) processor.
- **RAM**: 128 MB free for the GUI. The CLI and TUI use less RAM.
- **Disk**: 50 MB installed.
- **Display**: 800×600 for the GUI, while the CLI works headless.

## Standard installation

Most Windows users want the standard installation.

First, run the installer, which has a name like `BleachBit-6.0.6-setup.exe`. Then, follow the prompts.

Verify the installer comes from the verified publisher shown in the screenshot.

![Windows 10 User Account Control showing Open Source Developer, Andrew Ziem as the verified publisher of BleachBit Setup](/images/windows-10-verified-publisher-certum.png)

## Portable use

While installation is the typical way of using BleachBit, some users prefer an alternative. They may
want to put the application on a removable drive or use it on a system without system permission to
run installers. A downside is that the context menu integration is not supported.

To run in portable mode, download the package, which has a name like `BleachBit-6.0.6-portable.zip`.
Then use a standard unzip utility to unpack the file. Such a utility is included with Windows: just
right-click on the `.zip` file and choose **Extract all files** which creates a new folder.

Do not double-click on the `.zip` file.

## Silent installation

Silent installation is for advanced users or system administrators. This feature installs the
application without any prompts from the user, and system administrators use it to automate the
process of installing an application across many systems.

Using BleachBit 6.0.6 as an example, run the following command to install the application for all
users. It requires the calling process to have administrator privileges:

```bat
BleachBit-6.0.6-setup.exe /S /allusers
```

To install for only the current user, run this command:

```bat
BleachBit-6.0.6-setup.exe /S /currentuser
```

To omit the desktop shortcut, add `/NoDesktopShortcut` directly after `/S`:

```bat
BleachBit-6.0.6-setup.exe /S /NoDesktopShortcut /currentuser
```

Because the installer is silent, it will not throw an error such as if you forget
to choose between `/allusers` and `/currentuser` or if the calling process has
insufficient privileges.

The `/S` and `/NoDesktopShortcut` switches _are_ case-sensitive.

## After installation

After installation, review the [preference options]({% link _docs/preferences.md %}) or skip
to [general usage]({% link _docs/general-usage.md %}).
To run BleachBit from Command Prompt, see the
[Windows command line quick start]({% link _docs/command-line-interface.md %}#windows).
