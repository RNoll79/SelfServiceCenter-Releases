# SelfService Center

Maintenance tool for Windows 10 and 11: clean up junk files, manage startup programs and services, check security and update software. This repository contains the releases.

**[Download SelfServiceCenter-Install.zip](https://github.com/RNoll79/SelfServiceCenter-Releases/releases/latest/download/SelfServiceCenter-Install.zip)** (latest release)

## Install

1. Download the zip file with the link above.
2. Right-click the zip file and choose **Extract All**. The installer does not work from inside the zip.
3. Open the extracted folder and double-click **Install.cmd**.
4. Windows may warn about an unknown publisher, because the tool is not digitally signed. If you trust this source, choose **More info** and **Run anyway**, or **Run**. If Windows blocks the tool completely (Smart App Control), do not install it and leave your security settings on.
5. Wait until the black window says *Klaar* (done). The tool starts by itself and asks for administrator rights. If you choose *No*, it starts with limited features.

You will find shortcuts on the desktop and in the Start menu. The interface is in Dutch by default; you can switch to English in **Instellingen** (Settings, the gear in the title bar).

## Before you clean up

Back up important files first. Scanning changes nothing, but cleaning starts right away, without confirmation, and can also empty the Recycle Bin. Not everything can be undone.

## Update

In the tool, choose **Gereedschap → Tool bijwerken** (Toolbox → Update tool), or run `Install.cmd` again. Your settings, log and backups are kept.

## Remove

1. If you turned on the check at sign-in for browser and default apps, turn it off first in the tool.
2. Close the tool and delete the folder `%LOCALAPPDATA%\Programs\SelfServiceCenter` and the two shortcuts.
3. Settings, log and backups are in `%LOCALAPPDATA%\SelfServiceCenter`. Delete that folder too if you no longer need the backups.

## Internet use

The tool only connects to the internet when you start something that needs it, such as software updates, the spyware scan, the vulnerability check or updating the tool itself. The installer downloads from GitHub. You do not need a GitHub account.
