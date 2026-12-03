<h1 align="center">Parallels Toolbox Business 6 - Managed Productivity Utilities on Windows 10/11</h1>

<p align="center"><i>Parallels Toolbox Business 6 is a bundle of small desktop utilities gathered into one window, covering screen capture, video downloading, clipboard history, archive handling and disk cleanup. It is built for IT-managed business machines, where administrators deploy one licensed suite instead of scattering a dozen freeware tools across the fleet. Employees get quick access to everyday helpers without filing a software request every time they need to grab a screenshot or open a RAR file.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-ffa500?style=flat" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Parallels Toolbox Business 6 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://ozkanarun26.github.io/parallels-toolbox-business-6/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Parallels Toolbox Business 6

Parallels Toolbox Business 6 is a productivity utility suite from Parallels, the same vendor known for its virtualization software, and it collects dozens of single-purpose tools under one launcher. What separates it from the obvious alternatives, namely a folder of freeware utilities or the built-in Windows accessories, is that every tool shares one installer, one license and one update channel that an IT department can manage centrally.

It was built for business desktops running Windows 10 or Windows 11, the kind of machines that handle a mix of office documents, screenshots, downloaded reference video, ZIP and RAR archives, and the clutter that accumulates on a working drive over months. The suite sits quietly in the notification area and opens on demand, so it coexists with whatever else is installed rather than replacing it: your PDF reader, your browser and your antivirus all keep doing their jobs, and Toolbox fills in the small gaps between them.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 version 1809 or later | Windows 11 (23H2 or later) |
| CPU | 1.5 GHz dual-core | 2.5 GHz quad-core or better |
| RAM | 4 GB | 8 GB |
| GPU or network | Any DirectX 11 capable adapter for capture tools | Stable broadband connection for video download |
| Storage | 500 MB free disk space | 2 GB free for clipboard history and capture output |
| Product-specific | Standard user account for daily use | Administrator rights for first install and license activation |

## What It Does

* Captures full screens, individual windows or dragged regions and saves them as PNG, JPEG or PDF in one click.
* Records screen activity to video, with optional microphone and system audio, for short walkthroughs and bug reports.
* Downloads video and audio files from web pages by pasting a link and choosing a quality preset.
* Keeps a searchable clipboard history so earlier copied text and images can be pasted back after the current clipboard has moved on.
* Extracts ZIP, RAR, 7z and tar archives and creates new compressed archives from selected files or folders.
* Cleans temporary files, browser caches and leftover installer data from the system drive on a schedule or on demand.
* Manages scheduled breaks, keeps the display awake when needed and hides desktop icons for presentations.

## Why It's Useful

A colleague sends you a RAR archive and Windows offers to open it with nothing at all. Instead of hunting for a trustworthy extractor and hoping the download page is not wrapped in adware, you open Toolbox, click the archive tool and the file opens in place. The same applies to a 7z package from a vendor or a tar file from a support forum; the suite covers the formats Windows leaves out and does it from an already-approved application.

Screen capture is the other daily gap. Windows has a snipping tool, but it does not record video with audio, does not save straight to PDF and does not keep a quick history of recent captures. Support staff who document bugs, trainers who record short clips and anyone who pastes screenshots into tickets end up doing all of that from one toolbar instead of three separate programs with three separate update prompts.

Clipboard history quietly removes a recurring annoyance. When you copy a serial number, then an address, then a paragraph, the first two are gone by the time you need them. With history enabled, the last several items remain available, so you can paste the serial number into a form ten minutes after you copied it. Combined with the cleanup tool, which trims the junk that accumulates on a working drive, the suite handles the small frictions that slow a desktop down without asking the user to learn a new way of working.

## Getting Started

1. Run the Parallels Toolbox Business 6 installer from your software deployment share or download page, then sign in with the business account or enter the license key your IT team provided.
2. Open Toolbox from the notification area icon and take a moment on the main window to scan the tool grid so you know what is available.
3. Open Settings > General and set the default output folder for screenshots and recordings to a path on your main drive, for example C:\Users\YourName\Pictures\Toolbox.
4. Click the Screenshot tool, choose Region, drag a box around any part of your screen and release to save the first capture.
5. Open the Clipboard tool and switch history on, then copy two pieces of text in a row and confirm both appear in the list.
6. Return to the main window and pin the two or three tools you expect to use most, such as Screenshot, Archive and Cleanup, so they appear first next time.

## Common Tasks

**Capture a region and paste it into a ticket.** Click the Screenshot tool, pick Region, drag over the area you want and choose Copy to Clipboard instead of Save. Switch to your ticketing system and press Ctrl+V; the capture arrives as a PNG.

**Download a reference video for offline review.** Copy the page URL, open the Video Download tool and paste the link into the address field. Pick the quality preset you need and click Download; the file lands in the output folder set in Settings.

**Extract a RAR archive from a vendor.** Open the Archive tool, click Extract, browse to the RAR file and choose a destination folder. The contents are unpacked in place, and password-protected archives prompt for the password before continuing.

**Free up space before a Windows update.** Open the Cleanup tool, review the categories it lists such as temporary files and browser caches, untick anything you want to keep and press Clean. The tool reports how much space was reclaimed when it finishes.

## FAQ

### Does Parallels Toolbox Business 6 require an internet connection to work?

Most tools run fully offline, including screenshot capture, archive extraction and clipboard history. The video download tool and license activation are the main features that need a network connection.

### Can an administrator deploy Parallels Toolbox Business 6 across many machines at once?

Yes. The business edition ships with an MSI installer and supports silent installation with command-line flags, so it can be pushed through standard deployment systems such as Intune, SCCM or a group policy script.

### Where does the clipboard history store the items it records?

History is kept locally in the user's profile folder and is not uploaded anywhere. Clearing the history from the Clipboard tool removes the stored entries, and disabling the tool stops new items from being recorded.

### Can I choose which tools appear in the main Toolbox window?

Yes. Each tool can be pinned or hidden from the grid, and administrators can restrict which tools are visible to standard users through the business configuration options.

## Notes

Parallels and Parallels Toolbox are trademarks of Parallels International GmbH. Windows is a trademark of Microsoft Corporation. This page describes the business edition of the product and is not affiliated with or endorsed by either company.