# Mirai Nostalgia English Patch v1.2 · Validation notes

## Minor Honorific Text Adjustments (12 lines changed in total)

The hotfix replaces nine scripts in English v1.1. I compared the two packages and verified that all 128 game files match when the hotfix is applied to a stock v1.1 patch. Both clients, the artwork, the movies and the Japanese 1.01 update are unchanged.

I checked the packaged text against the English script for both textbox modes and the backlog. The v1.1 quotation marks remain on all 39,014 dialogue records. No other dialogue or narration changed.

## Continuing from an English save

I tested the hotfix on a separate v1.1 installation with the 64-bit client on Japanese-locale Windows. I loaded two saves made before updating on Nono’s route.

- Loading April 23 directly kept the previous wording in that script.
- Loading April 22 and advancing into April 23 showed the revised wording. I checked the same line in Fixed, Floating and the backlog, then verified that a new v1.2 save reloaded with the revised text.

These were targeted checks. I didn’t replay all routes or retest every locale and client combination for v1.2. Keep a backup of your saves.

Compare your ZIP’s SHA-256 with the checksum for the [full patch](Mirai-Nostalgia-English-Patch-v1.2.zip.sha256) or the [v1.1 to v1.2 hotfix](Mirai-Nostalgia-Hotfix-v1.1-to-v1.2.zip.sha256).

# Mirai Nostalgia English Patch v1.1 · Validation notes

## Quotation marks and word wrapping

The v1.1 build adds straight quotation marks to 39,014 dialogue records in 106 scripts. I checked the packaged text for both textbox modes and the backlog, including the 12 shared dialogue boxes and the existing ruby readings. Narration, choice labels and scene titles retain their original wording.

I tested all 23 lines that newly reached the row limit in both textbox modes. The quotes fit in all 46 captures. Other tests covered two scenes with simultaneous speech, the long timed introduction, both responses to the April 12 invitation, the backlog and saving and loading.

## Upgrading from English v1.0

The hotfix contains only the 106 updated scripts. Applying it over the published v1.0 patch produced the same 128 game files as the full v1.1 patch and left the test saves unchanged. The hotfix leaves the v1.0 documentation in place. Both v1.1 downloads reproduced byte for byte in repeat builds.

Older English saves can retain unquoted dialogue for the current script. A test save on Nono’s route picked up the new punctuation when the date advanced from April 22 to April 23. A new v1.1 save kept the quotation marks on reload.

## Test scope

I tested the 32-bit and 64-bit clients on Japanese-locale Windows and used an English (US) Locale Emulator profile for a separate 32-bit check. Both clients are unchanged from v1.0. The v1.1 tests were targeted. The full route runs and native English Windows checks below were performed during v1.0 development.

## DMM download edition

I tested startup on a copy I purchased from DMM. With the Windows system locale set to **Japanese**, I tried both game executables before and after applying the English patch.

| DMM installation | `cmvs32.exe` | `cmvs64.exe` |
| --- | --- | --- |
| Fresh, unpatched | Launched normally | Process visible in Task Manager, but no game window appeared |
| English patch v1.1 | Launched normally | Launched normally |

The patched game also launched with the Windows system locale set to **English**. Soft Denchi DRM did not interfere with the patched game in these tests. The cause of the unpatched 64-bit startup issue is unknown.

## Verify your v1.1 download

Use the checksum for the [full patch](Mirai-Nostalgia-English-Patch-v1.1.zip.sha256) or the [hotfix](Mirai-Nostalgia-Hotfix-v1.0-to-v1.1.zip.sha256). To check either download, run the corresponding PowerShell command in its folder.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Mirai-Nostalgia-English-Patch-v1.1.zip'
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Mirai-Nostalgia-Hotfix-v1.0-to-v1.1.zip'
```

# English patch v1.0 · Original validation notes

Testing used the Japanese Windows edition on Windows 11 with an English (US) system locale, MS Gothic and a folder path containing only ASCII characters. The final ZIP includes the Japanese 1.01 update.

## Translation and gameplay

- I checked 56,058 script entries across 106 scenarios against the Japanese, including 28 choice options. Playtesting covered all five main routes, their endings, the alternate choices and the return to the title screen. We used normal play, Skip, saves and targeted scene tests.
- I checked line breaks, speaker colors, ruby text, backlog history, voice replay, saving and loading, and switching between Floating and Fixed dialogue. Fullscreen testing included a 2560 × 1440 primary display at 125% scaling.
- Extras testing after five clears covered the six CG tabs, music controls and entry into and return from all 15 replay scenes.

## Japanese 1.01 update

I found two conflicts when I tested the patches separately. Applying the old translation last replaced the updated 64-bit engine. Applying the Japanese update last restored Japanese dialogue. The combined ZIP keeps the English scripts and the updated engine together.

The integrated 64-bit client reported CMVS 2.04. A fresh game reached April 23 on Nono’s route through ten choices and 14 autosaves. I opened the backlog, returned to the same line and switched to fullscreen and back. The 32-bit client reported CMVS 2.02 and loaded an earlier English prologue save.

The full route tests preceded the engine update. The shorter run on 2.04 did not test the multi-hour freeze described in [Purple Software’s update notice](https://www.purplesoftware.jp/support/s_miranosu.html). Compatibility with other editions, every earlier save and every Windows configuration remains unverified.

## Final ZIP

The last graphics pass removed stray pixels around **Title Menu** and **Quit Game** in CG Gallery, Music Gallery and Scene Replay. Only those three image sheets changed inside the 444-entry graphics archive. I checked both buttons at rest and on hover on each screen with both clients. All story scripts and movie files matched the previous combined build.

- Matching installations on clean Japanese 1.00 and 1.01 copies, including the same 235 game files and three documentation files.
- 114 new scripts, 14 replacements and three documents in the patch. The ZIP includes the file list and individual SHA-256 checksums.
- Two independent package builds produced the same ZIP. Compare the download with the [published checksum](Mirai-Nostalgia-English-Patch-v1.0.zip.sha256).

To verify the ZIP in PowerShell, open the folder containing the download and run

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Mirai-Nostalgia-English-Patch-v1.0.zip'
```

The hash must match the checksum exactly, ignoring capitalization.
