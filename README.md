# BankCleaner

**A free Windows tool that lists the unnecessary programs left on your PC — security software installed by Korean banking sites, document-printing add-ons and preinstalled Windows bloatware — and lets you uninstall them from one place.**

<!-- languages -->
<p>
<picture><img src="assets/languages/en-active.svg" width="66" height="20" alt="English"></picture>
<a href="README.ko.md"><img src="assets/languages/ko.svg" width="66" height="20" alt="한국어"></a>
<a href="README.zh-CN.md"><img src="assets/languages/zh-CN.svg" width="66" height="20" alt="简体中文"></a>
<a href="README.zh-TW.md"><img src="assets/languages/zh-TW.svg" width="66" height="20" alt="繁體中文"></a>
<a href="README.ja.md"><img src="assets/languages/ja.svg" width="66" height="20" alt="日本語"></a>
<a href="README.de.md"><img src="assets/languages/de.svg" width="66" height="20" alt="Deutsch"></a>
<a href="README.fr.md"><img src="assets/languages/fr.svg" width="66" height="20" alt="Français"></a>
<a href="README.es.md"><img src="assets/languages/es.svg" width="66" height="20" alt="Español"></a>
<a href="README.pt-BR.md"><img src="assets/languages/pt-BR.svg" width="66" height="20" alt="Português (Brasil)"></a>
<a href="README.it.md"><img src="assets/languages/it.svg" width="66" height="20" alt="Italiano"></a>
<a href="README.nl.md"><img src="assets/languages/nl.svg" width="66" height="20" alt="Nederlands"></a>
<a href="README.sv.md"><img src="assets/languages/sv.svg" width="66" height="20" alt="Svenska"></a>
<a href="README.nb.md"><img src="assets/languages/nb.svg" width="66" height="20" alt="Norsk"></a>
<a href="README.da.md"><img src="assets/languages/da.svg" width="66" height="20" alt="Dansk"></a>
</p>
<!-- /languages -->

> This document is a translation. If anything differs, the [Korean version](README.ko.md) is authoritative.

![Platform](https://img.shields.io/badge/platform-Windows%207%20%2F%208%20%2F%2010%20%2F%2011%20(64--bit)-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/bankcleaner?lang=en)

![BankCleaner listing Korean bank security programs, printing and file transfer add-ons and Windows apps together, in light and dark mode](images/main-en.webp)

## Overview

If you have ever used a Korean banking site, you know the routine: one transfer, and first come a keyboard security program, a firewall and a certificate program, one installer after another. The transfer takes three minutes. The programs stay on your PC, and many of them keep running on days when you do no banking at all.

BankCleaner looks through your installed programs and **picks out the security software that Korean banks and government sites had you install**. There is no need to go down the long list in Control Panel and look up one unfamiliar name after another. Select a program, press **Uninstall**, and its own uninstaller opens right away.

Despite the name, it does not stop at banks. The **printing and anti-forgery add-ons** installed when you printed a certificate, and the **file transfer programs** installed when you uploaded a large file, show up as well. So do the apps that came with Windows, often called bloatware: Copilot, Weather, News, card games and others. BankCleaner recognizes **more than 40** of them and shows the ones that are on your PC in the same list.

It is a single file with nothing to install, so you can take it out when you need it and close it when you are done.

## Features

- **Bank security programs in one place** — finds the keyboard security, firewall, certificate and security manager programs that Korean banks, card companies and government sites had you install.
- **Beyond the bank** — also finds programs left behind by other sites, such as certificate printing, document anti-forgery and large file transfer.
- **Remove built-in Windows apps** — uninstalls preinstalled apps such as Copilot, Cortana, Weather, News, Maps, Feedback Hub, Xbox Game Bar and card games.
- **One Uninstall button** — opens the uninstaller of the selected program directly, the same way "Uninstall a program" in Control Panel does.
- **Double-click to uninstall** — double-clicking a program in the list is the same as pressing **Uninstall**.
- **Asks before removing** — Windows apps are removed only after you confirm, and apps with something worth knowing show a short note.
- **Newest first** — the program a banking site installed a moment ago is at the top.
- **The list keeps itself current** — when a program is removed or newly installed, the list follows.
- **Shows who made it** — when a name tells you nothing, the company next to it helps you decide.
- **No installation** — unzip it and run one file.
- **Dark mode** — the colors follow the app mode (light or dark) set in Windows.
- **9 languages** — Korean, English, Japanese, Chinese, Russian, Italian, French, Spanish and Arabic.

## Download / Installation

| Type | Link |
|---|---|
| Portable (ZIP) | [Download](https://down.kilho.net/bankcleaner?lang=en) |

Unzip the file and run `BankCleaner.exe`. When you are finished, just delete the file. You do not have to install yet another program to get rid of programs.

## Usage

### Getting started

**1. Run BankCleaner**

Double-click `BankCleaner.exe` and choose **Yes** when Windows asks for administrator rights. The bank security programs, printing and transfer add-ons and Windows apps on this PC appear in the list. If a banking site is open, it is best to close it first.

**2. Choose a program to remove**

![Selecting a keyboard security program in the BankCleaner list and pressing the Uninstall button at the bottom right](images/pick-en.webp)

Click the program you want to remove (1 in the picture), then press **Uninstall** at the bottom right (2). Double-clicking the name works too.

**3. Follow the uninstaller**

![Choosing Yes in the uninstall window of the security program that BankCleaner opened](images/remove-en.webp)

The uninstall window of that program opens (1). Press **Yes** or **Uninstall** to remove it (2). The look and wording of the window differ from program to program.

**4. Check that it is gone from the list**

![BankCleaner after uninstalling, with the keyboard security program gone from the list](images/done-en.webp)

When the uninstaller finishes, the program disappears from the list by itself (1). Then pick the next one.

### The window

![BankCleaner window with numbers: Home, logo, Program, Source, list, selected row, Windows apps, Uninstall](images/screen-en.webp)

| No. | Name | Description |
|---|---|---|
| 1 | **Home** | The name of the current screen. This one screen is all there is to BankCleaner |
| 2 | KILHO.net logo | Click it to open the BankCleaner page |
| 3 | **Program** | The icon and name of the program. Drag the right edge to change the width |
| 4 | **Source** | The company that made the program. **Unknown** if none is given |
| 5 | List | Programs installed by websites, and Windows apps. The most recently installed are at the top |
| 6 | Selected row | The blue row is the selected program. Double-click it to start uninstalling |
| 7 | **Windows apps** | When checked, apps that came with Windows are listed too. Checked at first |
| 8 | **Uninstall** | Removes the selected program. It becomes available once you select a row |

| Key | Action |
|---|---|
| `↑` · `↓` | Select the program above or below |
| `F5` | Reload the list |

### What you can remove

BankCleaner finds five kinds of programs. Only the ones that are on your PC right now appear in the list.

| Kind | Examples | When they get installed |
|---|---|---|
| Banking and certificate security | `TouchEn nxKey` · `AnySign4PC` · `Veraport` · `MagicLine4NX` · `INISAFE` · `Delfino` · `nProtect Online Security` · `AhnLab Safe Transaction` | When you use Korean online banking, card company or government sites such as the Hometax tax site |
| Document printing and anti-forgery | `MarkAny` · `Rexpert30 Print Service` · `ezPDFPrint` · `Printmade3` | When you print a resident registration, transcript, proof of employment or receipt from a Korean site |
| File transfer | `INNORIX Agent` | When you upload or download large files on a site |
| Built-in Windows apps | Copilot · Cortana · Weather · News · Maps · Feedback Hub · Phone Link · Paint 3D · 3D Viewer · Sticky Notes · OneNote | When Windows is installed or you buy a new PC |
| Game, music and video apps | Solitaire · Candy Crush Saga · Xbox Game Bar · Spotify · Netflix · Clipchamp | Preinstalled on a new PC, or downloaded from the Microsoft Store |

For the first three, the program's own uninstall window opens. The last two are removed as soon as you press **Yes** in the confirmation window. Being on the list does not mean it has to go. Keep what you use, such as an app that holds your notes.

### What to do when

**One transfer left you with five programs**
Finish your banking, then open BankCleaner. The programs you just installed are together at the top, so work your way down. Three minutes for the transfer, three minutes for the cleanup.

**You opened Control Panel and cannot tell which ones came from the bank**
`TouchEn`, `IPinside`, `Veraport`, `MagicLine`. From the names alone they could be games or drivers. BankCleaner recognizes names like these and gathers them for you, so there is much less to figure out.

**The site asks you to install something you already installed**
If the install page keeps coming back, remove that program in BankCleaner and download it again from the banking site. If an old and a new version were tangled up, this sorts it out.

**You see "Already installed. Please uninstall it and install again"**
Find the name from the message in the BankCleaner list and double-click it. When it is removed, run the installer again.

**You want to remove a keyboard security program**
When letters appear twice or the keyboard acts strangely, keyboard security programs are the first thing to look at. Find a name with "key" in it, such as `nxKey`, `Keytec` or `Secure KeyStroke`, remove it and see.

**Tax season is over**
There is no reason for a site you use once a year to keep its programs running all year. Once your papers are filed, clear them out with BankCleaner. If you need them next year, you can install them then.

**You printed an official document at home to skip the trip to the office**
A single page from a Korean government site brings along security programs and an anti-forgery program. Check the printout, then remove them in BankCleaner.

**You printed a transcript or certificate and the add-on stayed**
`MarkAny`, `Rexpert30 Print Service` and `Printmade3` are names that get installed when you print certificates. Once the job application is in, the printing add-on can retire too.

**You uploaded one large file and the transfer program stayed**
Submitting an assignment or a contest entry often means installing a file transfer program such as `INNORIX Agent`. Once you have confirmed the submission, select it in the list and remove it.

**You are looking after your parents' PC**
"The computer got slow." You turn it on and find the security programs of three banks running side by side. Bring `BankCleaner.exe` on a USB drive and clean up without installing anything. You may even be offered dinner.

**Unknown icons show up every time you start the PC**
If unfamiliar shields and padlocks have been piling up in the notification area, they are often bank security programs. See whether they are in the BankCleaner list, and remove the ones you do not use.

**You did some urgent banking on a shared PC**
Sign out, remove the security programs that were just installed, and then leave. The next person will be glad too.

**You switched banks**
Programs that only your old bank used have no job anymore. Remove them from the list and keep only what the new bank needs.

**Banking programs have piled up on an office PC**
When clients use different banks and you sign in to several of them, similar programs stack up. Make the day after the monthly closing your cleanup day.

**Before you hand down or sell a PC**
Even if you do not reset it completely, remove the bank security programs first. The next owner may well use a different bank.

**You want to uninstall built-in Windows apps**

![Selecting Xbox Game Bar in BankCleaner and pressing Yes in the confirmation window](images/winapp-en.webp)

Select an app in the list (1) and press **Uninstall** to open the confirmation window. Check the name (2) and press **Yes** (3), and it is removed right away. Apps with something worth knowing show a note in English after an exclamation mark.

**Your new laptop is already full of apps**
The laptop is one day old and already has card games and news on it. Open BankCleaner and remove the apps you will not use, one by one. You have not even visited a banking site yet.

**There is a Candy Crush you never installed**
If a game you did not install sits in the Start menu, it came with the PC. Select Candy Crush or Solitaire in the list and remove it. If you are already on level 100, you may leave it alone.

**You want to remove Copilot**
The Copilot app in Windows 10 and Windows 11 is in the list too. Select it, press **Uninstall**, then press **Yes** in the confirmation window.

**You have never once opened Paint 3D or 3D Viewer**
If you do not draw in 3D, Paint 3D, 3D Viewer and Mixed Reality Portal only take up space. Remove them one at a time and the Start menu gets shorter as well.

**You only use Spotify and Netflix in the browser**
If you do not use the apps, remove Spotify and Netflix and keep watching and listening in the browser as before.

**You only want to remove Cortana or Xbox Game Bar**
No need to look up a command and paste it. Double-click the name in the list and press **Yes**.

**You want a removed Windows app back**
Search for its name in the Microsoft Store and install it again. People do delete the weather app and come back in the rainy season.

**You share a PC with your family and want to remove only your own apps**
Windows apps are removed only for the user who is signed in. The apps of family members who use other accounts stay as they are.

**You want to see the list without Windows apps**

![The list with Windows apps checked, and the list with it unchecked so that only programs installed by websites remain](images/toggle-en.webp)

When **Windows apps** at the bottom left is checked, both kinds are listed together (1). Uncheck it (2) and only the bank security programs and the printing and transfer add-ons remain.

**Program names are cut off**

![Dragging the border between Program and Source in BankCleaner so that the full names are visible](images/widen-en.webp)

Drag the border between **Program** and **Source** (1) to the right (2) to see long names in full. You can also drag a corner of the window to make it larger.

**There are two programs with similar names**
Sometimes an old and a new version are both there, like `Delfino` and `Delfino G3`. Remove both, then install it just once from the banking site for a clean start.

**You wonder what was just installed**
Leave BankCleaner open while you go through the installation on a banking site. The security programs appear in the list as they are installed, so you can see which site put what on your PC.

**You want to look through many programs without the mouse**
Move from row to row with `↑` and `↓` and check the names and companies.

**There is nothing to remove**

![BankCleaner showing Nothing to uninstall](images/empty-en.webp)

If you see **Nothing to uninstall**, this PC is already clean. Until the next time you go to the bank, that is.

**You used a Korean site for a while from abroad, or after a stay in Korea**
Programs left over from a single visit to a Korean bank or government site are cleaned up the same way. BankCleaner's screen follows the language of Windows.

### Frequently asked questions

#### Can I uninstall Korean bank security programs?

Yes. If a banking site tells you that you need one next time, install it again then. It is best to close the banking site before removing them.

#### How do I uninstall online banking security programs?

Run BankCleaner, select the program in the list and press **Uninstall**. The uninstall window of that program opens; follow its instructions.

#### Can I remove Veraport or TouchEn nxKey?

Yes. Veraport is a manager that helps Korean banking sites install security programs, and TouchEn nxKey is a keyboard security program. Remove them when you have finished your banking, and install them again when a site asks for them.

#### What are nProtect Online Security and AhnLab Safe Transaction?

They are security programs installed to protect your PC while you use a Korean banking site. Both can be removed from the BankCleaner list.

#### Can I uninstall MarkAny?

Yes. MarkAny is installed when you print certificates, to prevent the documents from being forged. When you have finished printing, remove it in BankCleaner, and install it again the next time a site asks for it.

#### What is INNORIX Agent?

It is a file transfer program used to upload and download large files on websites. When the transfer is done, you can select it in the BankCleaner list and remove it.

#### Will my digital certificate be deleted too?

BankCleaner only runs the uninstaller of the program you selected. It does not look for or delete certificate files. It is a good habit to keep a copy of important certificates somewhere such as a USB drive.

#### Can I use it to remove built-in apps from Windows 11?

Yes. Keep **Windows apps** at the bottom left checked, and the apps that came with Windows appear in the list. It works the same on Windows 10.

#### Can I uninstall Copilot from Windows?

Yes. If you do not use it, select Copilot in the list and remove it. If you need it again, install it from the Microsoft Store.

#### Can it remove Windows bloatware?

Yes. Bloatware means programs that came preinstalled although you do not use them. BankCleaner recognizes more than 40 such apps and shows only the ones on your PC. You decide which ones to remove.

#### Can I uninstall Xbox Game Bar?

Yes, if you do not record games or use `Win+G`. If you need it again, install it from the Microsoft Store.

#### Is it free?

Yes. It is free to use at home, at work, at school and in government offices.

## Configuration

There is nothing to set up. The display language and the light or dark colors follow your Windows settings.

## Requirements

- Windows 7 · 8 · 8.1 · 10 · 11 (64-bit)
- Administrator rights — Windows asks for confirmation at startup.
- No additional components to install.

## Updates

BankCleaner does **not** update itself. At startup it shows a notice if there is a new version; clicking **[Yes]** opens the download page and closes the program. New versions are released manually after internal testing and announced on the [Kilhonet blog](https://kilho.net/archives/update/3912). See the [update policy notice](https://en.kilho.net/archives/notice/2940).

## License

BankCleaner is **freeware**. Use it free of charge anywhere — at the office, at home, in government offices or at school — and redistribute it freely.

The list of Windows apps is based on [FluentCleaner](https://github.com/builtbybel/FluentCleaner) (MIT).

Program and company names are trademarks of their respective owners.

## Links

- Website: <https://kilho.net/archives/update/3912>
- Forum: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
