<p align="center"><img src="images/logo.png" width="120" alt="Haven logo: a coloured dial around a white light"></p>

<h1 align="center">Haven</h1>

<p align="center">Your mail, calendar, to-dos and widgets in one calm window on your desktop.</p>

<p align="center"><b><a href="https://github.com/Haven-Dock/Downloads/releases/latest">Download Haven for Windows</a></b><br>Free, for Windows 10 and 11, in English and Dutch</p>

![Haven's Home screen with today's calendar, mail, to-dos and widgets](images/home.png)

## Install

It takes about two minutes, and you don't need administrator rights.

1. Open the [download page](https://github.com/Haven-Dock/Downloads/releases/latest) and click **Haven-…-win-x64.zip** under "Assets". You don't need the other files; Haven uses them to update itself.
2. Right-click the zip and choose **Extract all**. Don't start anything from inside the zip.
3. In the new folder, right-click **Install-Haven.ps1** and choose **Run with PowerShell**. On Windows 11 you may have to click "Show more options" first.
4. Type **1** and press Enter. Haven is now in your Start menu and on your desktop.
5. Start it. A few questions help you set it up, and you can skip all of them.

If step 3 doesn't work, open the folder **Haven** and start **Haven.exe**. It works the same, only without the shortcuts.

### Windows will probably warn you

Haven has no paid signature, so Windows doesn't know it yet.

| What you see | What to do |
| --- | --- |
| "Windows protected your PC" | Click **More info**, then **Run anyway** |
| A question about an unpublished publisher or the execution policy | Type **R** or **Y** and press Enter |
| "Running scripts is disabled on this system" | Start **Haven.exe** yourself, as above |

Is it a computer from your work or school? Ask the IT desk first.

## Connect your mail and calendar

Haven walks you through each of these.

- **Gmail:** turn on 2-Step Verification at Google, then make an *app password* for Haven. Haven never needs your real Google password.
- **Hotmail and Outlook.com:** open it as Outlook inside Haven, which works right away. If you want it in Haven's own list with search and clean up, there is a guide for a one-time registration at Microsoft of about ten minutes.
- **Work or school mail:** open it as Outlook inside Haven. Haven's own list only works if your IT department allows it.
- **Calendars:** paste the calendar link (ICS) from Google, Outlook or your timetable. Haven shows these calendars, but doesn't change them. Appointments you make in Haven stay in Haven.

## What it does

**Mail.** All your mail in one inbox, with newsletters in their own place. Clean slate brings your unread mail to zero. You can also search, snooze and unsubscribe.

![The mail screen with an open message](images/mail.png)

**Calendar.** Your calendars and your own appointments side by side, by day, week or month. Drag a to-do in to plan it.

![The calendar in week view](images/calendar.png)

**To-dos.** Boards with your own columns and cards you can drag, with dates, checklists and linked files.

![A to-do board with three columns](images/todos.png)

**Home.** Several Home screens with widgets such as weather, music, a focus timer, photos and quick launch. Pick a theme, light or dark, or make one from your own photo.

![The Home screen in dark mode](images/home-dark.png)

## Your privacy

- Everything stays on your PC. There is no Haven account and no Haven server.
- Haven never sends mail and never deletes mail for good.
- It only moves mail or marks it as read after you press a button for it, or turn on automatic clean up.
- Passwords and calendar links are stored encrypted on your PC.
- It connects to your own mailboxes and calendars, to a weather service if you choose a town, to this page for new versions, and to a sender's unsubscribe address when you press Unsubscribe.

## New versions

Haven updates itself. It looks for a new version, checks that it really comes from the maker, and uses it the next time it starts. In **Settings > About** you can choose "Ask me first" or "Off".

Sometimes a new version is too big for that, and Haven tells you. Then quit Haven with its icon near the clock, download the new zip and install it over the old one. Your to-dos, settings and mailboxes stay. Do the same if you have version 0.11 or older.

## Questions or problems

Tell us under [Issues](https://github.com/Haven-Dock/Downloads/issues). In Haven, **Settings > Report a problem** fills in a report for you. You see all of it before you send it, and you need a free GitHub account. Everyone can read Issues, so leave out names, mail addresses and passwords.

<details>
<summary>Check that your download is the right file</summary>

1. Open the folder with the zip, click in the address bar, type `powershell` and press Enter.
2. Type this, with the name of your file: `Get-FileHash .\Haven-0.12.1-win-x64.zip`
3. Compare the number with the one in [SHA256SUMS.txt](https://github.com/Haven-Dock/Downloads/releases/latest/download/SHA256SUMS.txt). If it's different, delete the file and download it again.

</details>

<details>
<summary>Remove Haven</summary>

Run **Install-Haven.ps1** again and type **2**. Your data stays in `%APPDATA%\Haven`; delete that folder too if you want everything gone. If you used the program when it was still called Dashboard, the folder is `%APPDATA%\Dashboard`.

</details>
