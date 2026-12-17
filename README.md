# ZDI-21-1053-Bypassing-Windows-Lock-Screen
A flaw in the Windows lock screen's password reset flow allowed an attacker with physical access to spawn background windows and eventually execute arbitrary commands with elevated privileges. The attacker could bypass the lock screen and run code as an authenticated user

Researcher

Abdelhamid Naceri

Original Research: https://halove23.blogspot.com/

Context

In April 2021, the researcher found a security flaw in the Windows Recovery Environment Agent that allowed an unauthenticated attacker to gain elevated access to a Windows machine in a locked state.

The research builds on earlier findings about bypassing the lock screen through the Ease of Access feature.

Looking at CVE-2020-1398, the earlier bug existed in the Sticky Keys pop-up. Microsoft patched that issue by removing the link that appeared when the pop-up was spawned in a lock screen environment.

Setup

The vulnerability and its descendants require one condition:

- A Windows 10 machine.
- At least one user must have a Microsoft account linked to their local account.

The components involved in the research include:

- Windows Lock Screen.
- Password and PIN reset flow.
- Windows Narrator.
- Microsoft Edge.
- Windows Settings.
- USB removable storage.

Narrator is central because the spawned windows are invisible on the lock screen. The researcher navigates them by listening to what Narrator announces.

Finding the Vulnerability

Windows allows a user to reset their password or PIN if they have access to their Microsoft account.

During the password recovery process, the researcher observed unusual behaviour involving:

- A small arrow appearing next to the email address.
- An alternative email sign-in option.
- An account creation option.
- A small button opening another pop-up dialogue.
- A link inside the dialogue.

Clicking the link produced no visible result, but enabling Narrator revealed that an Open With window had been spawned in the background.

Exploitation Analysis

Step 1: Background Window

The researcher discovered that interacting with the pop-up dialogue caused an Open With window to appear in the background.

Narrator announced the window even though it was not visible on the lock screen.

Step 2: Microsoft Edge and Settings

The research demonstrated that the background application interaction could lead to Microsoft Edge and Windows Settings.

The spawned windows were invisible, and Narrator was used to identify and navigate the interface.

Step 3: Windows Settings and Autoplay

The researcher identified the Windows Settings interface and its removable-media Autoplay configuration.

The investigation demonstrated an unexpected interaction between lock-screen functionality, application handlers, and removable-media settings.

Step 4: USB Execution

The final stage involved connecting a USB device.

The researcher demonstrated that files on the USB device could be executed in the authenticated user context.

Proof of Concept

The researcher used the following batch script to verify the findings:

mkdir c:\poc
whoami /all > c:\poc\whoami.log

The first command creates a directory at "c:\poc".

The second command writes the full token and privilege listing of the current context to "c:\poc\whoami.log".

The resulting context was identified as:

"NT AUTHORITY\Authenticated Users"

Root Cause

The chain starts with a link inside a pop-up dialogue in the lock screen's Microsoft account password/PIN reset flow.

Clicking it spawns an Open With window in the background, which the lock screen does not prevent.

Narrator can then be used to interact with that background window.

The chain involves:

- Microsoft account password/PIN reset flow.
- Background Open With window.
- Windows Narrator.
- Microsoft Edge.
- Windows Settings.
- Autoplay configuration.
- Removable-media handling.

The write-up does not describe the underlying code change or the exact component that spawns the window, so the precise defect is not stated.

Impact

An unauthenticated attacker with physical access to a locked Windows 10 machine can gain elevated access, provided at least one user has a Microsoft account linked to their local account.

The proof of concept runs commands as "NT AUTHORITY\Authenticated Users".

The attack requires a USB device to be plugged into the machine at the final stage.

Fix

The write-up does not describe the patch for this issue.

It documents the earlier fix for CVE-2020-1398, where Microsoft removed the link so that it no longer appears when the pop-up is spawned in a lock screen environment.

The researcher also notes that the small arrow next to the email address, which initially looked like a bug, is apparently a feature after the patch.

Variants to Test

The original research identifies the following areas:

1. Other lock screen surfaces that spawn background windows.
2. Other file-type or protocol handlers reachable from an Open With dialogue.
3. Other Settings pages that register Autoplay or default-handler actions for removable media.
4. Other password or PIN reset flows offering alternative sign-in or account-creation paths.
5. Windows machines with a Microsoft account linked to a local account.

Proof of Concept Video

https://youtu.be/9rXXfWN0h6A

Key Facts

Property| Details
Research ID| ZDI-21-1053
Program| Microsoft
Researcher| Abdelhamid Naceri
Platform| Windows 10
Bug Class| Broken Access Control
Bug Types| Authentication Bypass, Lock Screen Bypass
Asset Type| Desktop and Browsers
Source| Write-ups

References

- Original Research: https://halove23.blogspot.com/
- Proof of Concept Video: https://youtu.be/9rXXfWN0h6A
- CVE-2020-1398: https://nvd.nist.gov/vuln/detail/CVE-2020-1398

---

Disclaimer: This repository documents the published vulnerability research and its findings.
