# Mirai Nostalgia English Patch v1.0 · Validation notes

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
