# DictaFlow

DictaFlow is a voice dictation app for Windows 10/11. Hold a shortcut, speak and release the keys: the app transcribes your voice through OpenRouter (with `google/gemini-3.5-transcribe` by default; you can change the model in Settings) and writes the text at the cursor, in the app where you were working. It can also translate what you say into another language. DictaFlow stays in the notification area, next to the clock, and shows a small pill of fixed size at the bottom of the screen while it records or transcribes.

You can use it in English or Romanian: **Settings… → App → App language**.

This page has only the finished app. All versions are in [Releases](https://github.com/MirelG/DictaFlow-Releases/releases).

## Download

**[⬇ Download DictaFlow for Windows 10/11 (64-bit)](https://github.com/MirelG/DictaFlow-Releases/releases/latest/download/DictaFlow-win64.zip)** — the finished exe in a zip archive (~61 MB). You do not need Python.

1. (Optional, for safety) Check the archive: in PowerShell, in the download folder, run `Get-FileHash DictaFlow-win64.zip`. The result must be equal to the SHA256 on the [Releases](https://github.com/MirelG/DictaFlow-Releases/releases/latest) page.
2. Extract the archive to a folder of your choice. Keep the whole `DictaFlow` folder: the exe needs the `_internal` folder next to it.
3. Start `DictaFlow.exe`. The exe has no digital signature, so Windows can show “Windows protected your PC”. Press **More info** → **Run anyway**.

## Requirements

- Windows 10/11, 64-bit, a working microphone and an internet connection.
- An OpenRouter key with credit. Every dictation sends the recording to OpenRouter and can cost money. Dictation does not work offline.

## Installation and first setup

1. Download and extract the archive (see [Download](#download)). Start `DictaFlow.exe`; keep the files of its folder next to it.
2. Right-click the DictaFlow icon in the notification area and choose **Settings…** (without a key, the window opens by itself). On the **Account and usage** page, paste the OpenRouter key and press **Test key**. Press **Save** after the check succeeds. The check does not transcribe audio; the first dictation also needs credit.
3. On the **Dictation** page, choose the microphone and the spoken language. The list shows every active Windows microphone once. By default the model detects the language; you can choose English (`en`), Romanian (`ro`) or type another ISO code.
4. Put the cursor in an editable field and make a short test dictation in Notepad. If the shortcut is taken or opens the Start menu, record another one: see [Your own shortcuts](#your-own-shortcuts).

The key is kept in Windows Credential Manager; a key in the `OPENROUTER_API_KEY` environment variable has priority. The other settings are in `%APPDATA%\DictaFlow\settings.json`. The history is off by default; the app keeps only the last text in memory, for **Copy last**.

## How to use it

- By default, hold **Ctrl + Win**, speak and release the keys. The pill at the bottom shows a red dot and the wave of your voice while it listens, a blue arc while it transcribes, then **Inserted** or **Sent**. The pill always has the same size; it appears on the screen of the active app, above the taskbar, and never takes the focus. You can change the mode to **Press: start / stop**.
- To translate, hold **Alt + Win** (default), speak in your language and release the keys: the translated text appears in the field. Next to the wave, the pill shows the direction (for example **RO → DE** when you speak Romanian and translate into German). If the translation fails, nothing is inserted: the original text goes straight to the clipboard (with **Automatic copy** on) and stays at the **Copy** button. On the **Translation** page you choose the language (45 languages, English by default), the shortcut and the model; you can also turn translation off.
- Press **Esc** to cancel the session, also during the transcription. A cancelled session never inserts an answer that comes later.
- The menu of the icon lets you pause dictation (**Active** / **Paused**), open **Settings…** or **History…**, copy the last text, turn **Automatic copy** on or off, and quit. A double click on the icon also opens **Settings…**.
- **Sent** (the usual case) means that Windows accepted the typing or the paste, but the target app did not confirm that the text appeared. Check the text before you try again. The copy button in the pill keeps the transcript for a manual paste; the app does not try again by itself, so you never get the text twice. **Sent** does not touch the clipboard.
- **Not inserted** means that the text could not be written in the field (for example, the app runs as administrator). With **Automatic copy** (on by default), the text goes straight to the clipboard and the button shows **Copied ✓**: click in the field and press **Ctrl+V**. Change the option in **Settings… → Text insertion** or in the menu of the icon. The same happens when **only a part of the text was inserted**: the clipboard gets the whole text. Automatic copy replaces what was in the clipboard, a copied image too. It does not write to the clipboard after **Esc**, when another program changed the clipboard during the insertion, or when the paste stopped to keep images or files (**Manual copy**); use **Copy** then.

## Your own shortcuts

Two shortcuts start DictaFlow: one for dictation (**Ctrl + Win** by default) and one for translation (**Alt + Win** by default). To choose your own keys:

1. Open **Settings… → Dictation** (or **Translation**) and press **Record**.
2. Press all the keys at once, then release them. **Esc** cancels and the old shortcut stays.
3. Press **Save**.

**Default** brings the original keys back. **Turn off** (only for translation) removes the shortcut.

- A shortcut has at most 4 keys.
- These keys work alone: F1–F24, right Ctrl, right Win, Caps Lock, Num Lock, Scroll Lock, Print Screen, Insert, Home, End, Page Up, Page Down, Menu, the numeric keypad (not its Enter and, with Num Lock off, not its arrows), the media keys and the browser keys.
- DictaFlow keeps the keys of a shortcut for itself, so they no longer do their usual job. While DictaFlow is **Paused**, they are normal keys again.
- A key alone starts a dictation only while Ctrl, Alt, Shift and Win are up: with F4 as your shortcut, Alt + F4 still closes the window.
- Letters, digits, punctuation, Space, Enter, Tab, Backspace, Delete and the arrows need Ctrl, Alt or Win.
- Esc (it cancels a dictation), right Alt (AltGr) and Pause (it cannot be held) cannot be used.
- Shortcuts that Windows or other apps need are refused: Ctrl + A, C, S, V, X, Y or Z, Ctrl + Alt, Ctrl + Shift, Alt + Shift, Win + Shift, Alt + F4, Alt + Tab, Win + L and Ctrl + Alt + Delete.
- The two shortcuts cannot overlap (for example Ctrl + Win and Ctrl + Alt + Win).

While you record a shortcut, the keys do not reach other apps. The recording ends when you release the keys, and after at most 15 seconds.

## Useful settings

The settings have pages on the left, like Windows 11 Settings: **Dictation**, **Translation**, **Text insertion**, **Account and usage** and **App**. The theme (dark or light) and the accent color follow Windows.

**Transcription model**: `google/gemini-3.5-transcribe` by default (≈ $0.003 per minute, can be more accurate). `openai/whisper-large-v3-turbo` is fast and costs about 15 times less (≈ $0.0002 per minute). You can type any OpenRouter transcription model, as `provider/model`. **Translation model**: `google/gemini-2.5-flash-lite` by default (under one second); `anthropic/claude-haiku-5.5` gives a very natural translation, but it is a bit slower.

The **Account and usage** page shows the balance of the OpenRouter account, the limit of the key and how much the key spent today, this week and this month. The chart shows the cost, the minutes or the number of dictations of the last 14 days, from the local log `%LOCALAPPDATA%\DictaFlow\usage.jsonl`. The log keeps only the time, the model, the duration, the cost and the tokens, never the dictated text.

The default insertion method is **Unicode keys**: the text is written letter by letter and the clipboard stays untouched. With **Smooth typing** (on by default) the text flows evenly, like very fast typing: about 250 letters per second, and a long text takes at most 1.5 seconds. **Esc** stops the typing. If you hold Ctrl, Alt, Shift or Win, the typing waits until you release the key (at most 2 seconds). You can choose **Paste from the clipboard** (faster for long texts) for every app, or only for some apps in the **Method per app** table. For apps that handle a paste more slowly, make **Clipboard restore** longer. If the content of the clipboard cannot be kept safely, the app types with Unicode keys by default; you can ask for manual copy instead.

You can also set the sounds, the space after the text, the new lines, the start with Windows and the history. New lines become spaces by default. Even with **New lines** on, a dictation with several lines is not inserted by itself in terminals or in edit controls that cannot be verified. DictaFlow never presses Enter by itself and never sends forms or messages.

## Updates

DictaFlow asks GitHub for a newer release 20 seconds after it starts and then every 6 hours. When there is one, Windows shows a notification and the menu of the icon gets **Install version X**. The same button is in **Settings… → App → Updates**. After your click, DictaFlow does the rest:

1. It downloads `DictaFlow-win64.zip` from the release on GitHub. The menu and Settings show the progress and have **Cancel the update**.
2. It compares the size and the SHA256 of the archive with the ones that GitHub publishes, then checks what is in it and whether the new exe starts and has the right version. Otherwise it deletes the files and tells you why.
3. It restarts with the new version at a quiet moment: never during a dictation or in the 30 seconds after one, and not while a message or the Settings window is open.

If the new version does not start, the old one comes back by itself and tells you. Your key, your settings, your history and the start with Windows stay the same: they are not in the program folder. Without your click, nothing is downloaded or installed. If you quit DictaFlow before the restart, the update is cancelled.

During an update, the folder that holds `DictaFlow` also has `DictaFlow.update-…` and `DictaFlow.old`. DictaFlow deletes them about a minute after the new version starts. The update needs about 500 MB of free space until then.

**Update to X…** in the menu, instead of **Install version X**, opens the download page. You see it when DictaFlow cannot replace its folder: Windows does not let it write there (for example in `C:\Program Files`), or the folder also holds files of yours. Version 0.4.0 always opens the page. To install by hand:

1. Download `DictaFlow-win64.zip` from that page and extract it.
2. Quit DictaFlow: right-click its icon → **Quit**.
3. Replace the old `DictaFlow` folder with the new one, in the same place.
4. Start `DictaFlow.exe`.

**Check now** in **Settings… → App → Updates** asks GitHub at once, and the **Automatic check** switch turns the check off. Versions up to 0.3.3 do not have this check: install the new version by hand once.

## What leaves your PC

DictaFlow has no account of its own and collects no statistics. It talks only to OpenRouter and to GitHub:

| Address | What it gets | When |
| --- | --- | --- |
| `https://openrouter.ai/api/v1` | Your OpenRouter key, the recording (for the transcription) and the text (for the translation) | When you dictate or translate, press **Test key** or open **Account and usage** |
| `https://api.github.com/repos/MirelG/DictaFlow/releases/latest` and, when it finds nothing there, `https://api.github.com/repos/MirelG/DictaFlow-Releases/releases/latest` | Only the question (like any website, GitHub sees your IP address) | At start and every 6 hours with **Automatic check** on, or when you press **Check now** |
| The release with the new version, `https://github.com/MirelG/DictaFlow/releases/download/…` or `https://github.com/MirelG/DictaFlow-Releases/releases/download/…`, and the file host of GitHub that it names: `release-assets.githubusercontent.com`, `objects.githubusercontent.com` or `github-releases.githubusercontent.com` | Only the request for `DictaFlow-win64.zip` | Only after you click **Install** or **Install version X** |

## Known limits

- Windows stops a normal process from sending input to an app that runs as administrator, to the secure desktop and to some protected fields. In these cases the text goes to the clipboard through **Automatic copy**: press **Ctrl+V**. If the option is off, use **Copy** and paste by hand. The insertion is not guaranteed in every game, terminal or remote app.
- If you change the window, the tab or the focused field during the transcription, DictaFlow stops the automatic insertion when it can no longer confirm the original target.
- The clipboard can hold formats that cannot be copied and restored exactly. In this case the app leaves it untouched and uses the method you chose. Even when the content can be restored, the delay does not prove that the target app used the paste.
- The transcription works in one piece: the text appears after the recording was sent and processed, not word by word. A dictation is limited to 300 seconds by default (**Time limit**, from 5 to 600 seconds): at the limit the recording stops by itself and DictaFlow transcribes what you said until then.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| The icon does not appear | Look in the hidden part of the notification area; start `DictaFlow.exe` again from the extracted folder. |
| The recording does not start | Check that the menu of the icon says **Active**, then the shortcut and the Windows permission for the microphone. Try another microphone in Settings. |
| Invalid key or no credit | Paste the key again in **Settings… → Account and usage**, press **Test key** and check the OpenRouter balance. |
| The text does not appear | Check the pill, the cursor and whether the target app runs as administrator. At **Not inserted**, the text is already in the clipboard (with **Automatic copy**): press **Ctrl+V**; otherwise use **Copy**. If it happens often in one app, change the method for that app. |
| The paste is wrong in Word | Make **Clipboard restore** longer and try again. |
| The shortcut opens Start or does something else | Record another one, for example right Ctrl, Ctrl + Alt + Space or F8. |
| “DictaFlow could not connect to the keyboard” | Quit DictaFlow (right-click its icon) and start it again. If the message comes back, restart Windows. |
| “The chosen model does not exist” | The model written in Settings is not on OpenRouter. Choose one from the list. |
| The translation does not start | Check **Translation shortcut** in Settings; it cannot overlap the dictation shortcut. |
| “No published version was found” | GitHub shows no public release. The app works as before; only the update check has nothing to show. |
| “The update to X failed” or “Version X could not be installed” | You still have the old version, and it works as before. The message has the reason, and the log has the details. Try again later, or use **Open the download page** in **Settings… → App**. |
| `DictaFlow.exe` is gone after an update (for example, the PC lost power in the middle of it) | Look in the folder that held `DictaFlow`. If `DictaFlow` is not there, rename `DictaFlow.old` to `DictaFlow`, then start `DictaFlow.exe`. |

The diagnostic logs are in `%LOCALAPPDATA%\DictaFlow\logs` (**Settings… → App → Open logs**); they must never contain the key or the dictated text.

## License

DictaFlow is published under the MIT License. See [`LICENSE`](LICENSE).

## Third-party software

The archive contains these free components, each under its own license:

| Component | License |
| --- | --- |
| Python 3.13 | PSF License 2 |
| Qt 6, PySide6 and shiboken6 (6.12.0) | [LGPL 3.0](licenses/LGPL-3.0.txt), which adds to [GPL 3.0](licenses/GPL-3.0.txt) |
| NumPy with OpenBLAS | BSD 3-Clause; the texts are in `_internal\numpy-2.5.3.dist-info\licenses` |
| PortAudio, sounddevice | MIT |
| httpx, httpcore, idna, pycparser, pywin32-ctypes | BSD 3-Clause |
| h11, anyio, keyring, jaraco packages, more-itertools, comtypes, setuptools, libffi | MIT |
| cffi | MIT-0 |
| Pygments | BSD 2-Clause |
| packaging | Apache 2.0 or BSD 2-Clause |
| certifi | MPL 2.0 |
| typing_extensions | PSF License 2 |
| OpenSSL | Apache 2.0 |
| PyInstaller (the start code of the exe) | GPL 2.0 with an exception for the built apps |
| Microsoft Visual C++ runtime | Microsoft license for redistributable files |

Version 0.4.0 also contains Qt Virtual Keyboard ([GPL 3.0](licenses/GPL-3.0.txt)), which DictaFlow does not use.

Qt and PySide6 are separate DLL files in `_internal\PySide6` and `_internal\shiboken6`, so you can replace them. Their source code is at <https://code.qt.io> and <https://download.qt.io/official_releases/QtForPython/>.
