![Mirai Nostalgia English Patch with all five heroines](banner.png)

# Mirai Nostalgia English Patch

An unofficial English translation of *Mirai Nostalgia* (未来ノスタルジア), a visual novel by **Purple Software** for Windows.

**v1.2 · All five routes, bonus scenes, menus and story artwork · Japanese 1.01 update included**

[![Download full patch v1.2](download.svg?v=1.2)](https://github.com/Dern00/mirai-nostalgia-english-patch/releases/download/v1.2/Mirai-Nostalgia-English-Patch-v1.2.zip)

**Already have v1.1?** [Download the 1.15 MiB hotfix](https://github.com/Dern00/mirai-nostalgia-english-patch/releases/download/v1.2/Mirai-Nostalgia-Hotfix-v1.1-to-v1.2.zip) · [Upgrade instructions](#upgrading-from-v11)

**New in v1.2**  
Minor Honorific Text Adjustments (12 lines changed in total)

The full patch includes the v1.1 quotation mark fixes for both textbox modes and the backlog.

[Installation](#installation) · [Existing saves](#existing-saves) · [Removing the patch](#removing-the-patch) · [Workflow](#workflow) · [Report an issue](https://github.com/Dern00/mirai-nostalgia-english-patch/issues)

## Features

- English dialogue, narration, choices and replay scenes for Anna, Uta, Iori, Nono and Hinano. The original Japanese voices, honorifics and family-name-first order are preserved.
- English menus, settings, save screens, galleries, signs and story-related artwork.
- Separate word wrapping for Floating and Fixed dialogue, speaker colors and small readings above words when the spoken and written meanings differ.
- Timed Japanese and English karaoke for the opening and all five endings. The original staff credits are preserved.
- English Windows support and automatic display scaling in both game clients.

I used AI to translate the game from the Japanese script. The [seven-phase workflow](#workflow) below explains the translation, review and playtesting process.

## Requirements

You’ll need the complete Japanese Windows edition of *Mirai Nostalgia*, version **1.00 or 1.01**. You can check `UPDATE_VER` in `update.log` for `100` or `101`. The v1.0 clients were tested on Windows 11 with the English (US) system locale and MS Gothic installed. Both clients are unchanged in v1.2.

The full ZIP includes Purple Software’s official 1.01 update with the localized 64-bit client.

**[DMM download edition](VALIDATION.md#dmm-download-edition)** — The game launched with English patch v1.1 under both Japanese and English Windows system locales. Soft Denchi DRM did not interfere with the patched game in these tests.

## Installation

**Upgrading from English v1.0 or v1.1? You don’t need to start a new game.** After installing v1.2, choose **Continue** and load your [existing English save](#existing-saves).

### Upgrading from v1.1

Close the game and back up your saves. Extract the **v1.1 to v1.2 hotfix** into the folder containing `cmvs64.exe` and `cmvs32.exe`. Merge the `data` folders and replace the nine scripts in `data/code`. The hotfix leaves your settings, saves and v1.1 documentation in place.

**Still on English v1.0?** Use the full v1.2 ZIP and follow steps 1–3 below. Back up your game folder and saves first. Allow all replacements, including the earlier scripts and default settings.

### First installation on the Japanese game

1. Close the game. Back up the entire game folder and your saves. Make a separate copy to play in, using a simple path such as `C:\Games\Mirai Nostalgia`.
2. Download the **full v1.2 patch ZIP** above. On the release page, choose `Mirai-Nostalgia-English-Patch-v1.2.zip` (927 MiB). GitHub’s automatic source archives contain the project documentation.
3. Extract the ZIP directly into the copy containing `cmvs64.exe` and `cmvs32.exe`. Merge the `data` folders and allow the 14 file replacements.
4. Start `cmvs64.exe` or `cmvs32.exe` and choose **New Game**. The title bar should show **Mirai Nostalgia [ver.1.01]**.

The patch uses loose files. You don’t need an installer, delta patcher, separate launcher or locale emulator on the tested setup.

### Launching the game

| What you want to do | Executables |
| --- | --- |
| **Play the game** | **`cmvs64.exe`** or **`cmvs32.exe`** |
| Change settings | `cmvsConfig64.exe` or `cmvsConfig32.exe` |
| Check game files | `cmvsCheck64.exe` or `cmvsCheck32.exe` |

**If `cmvs64.exe` appears in Task Manager but no game window opens, try `cmvs32.exe`.** I saw this on a fresh, unpatched DMM install with the Windows system locale set to Japanese. The 32-bit client launched normally. After I applied English patch v1.1, both clients launched normally under the same locale.

If neither game executable starts, [report the issue](https://github.com/Dern00/mirai-nostalgia-english-patch/issues) with your game edition, Windows system locale, any error message and whether the unpatched game launches.

## Display and controls

Use **FULL** and **WINDOW** on the toolbar to switch display modes. The game keeps its original 4:3 picture, so side bars are normal on widescreen displays. **F11** defaults to Reset Size.

Use **FLOAT** or **FIXED** to change the dialogue layout on the next line. For the small readings above dialogue, use 1024 × 768 or larger and keep the default bold MS Gothic font with a thin outline.

Press **Enter** to advance, **F2** to save and **F7** to open the backlog. Click a portrait in the backlog to replay the voice. Right-click to return to the story.

## Existing saves

**English v1.0 and v1.1 saves** — Choose **Continue** and load your save as usual. If you saved midchapter, you may still see the old wording or punctuation for the rest of that script. **Keep playing.** The updated text takes effect when the game loads the next script, often when the in-game date changes. Older backlog entries may keep their original text.

On Nono’s route, loading an April 23 save kept the old wording for that day. Playing from an April 22 save into April 23 showed the revised line. Keep a backup of your saves, since only selected saves were tested.

**First time playing in English?** Choose **New Game** if you’re switching from the original Japanese game. The English patch uses a separate settings profile.

## Removing the patch

Close the game and switch back to your untouched backup. Keep a separate copy of any new saves you want to preserve. The README in the ZIP also covers manual removal.

## Workflow

For *Mirai Nostalgia*, I used Codex to translate the game from scratch, working through all five routes in playable order. I kept the Japanese and English scripts side by side so I could check every revision against the original.

My workflow includes an **automated genre module system**. During the initial readthrough, Codex identifies the genres and narrative elements in the script and activates the appropriate translation guidelines. These can apply to the entire game, an individual route, or even a single scene.

For *Mirai Nostalgia*, the active modules were **Romance, Fantasy/Sci-Fi, Slice of Life, Comedy, and Psychological Drama**.

The **Fantasy/Sci-Fi** module helped track what each character knew about psychic abilities at each point in the story. If someone was still guessing how a power worked, the English needed to sound just as uncertain.

**Romance** and **Psychological Drama** helped preserve subtle changes in how characters addressed each other and what they left unsaid. **Slice of Life** and **Comedy** helped keep everyday banter natural, especially when a familiar joke took on a different meaning later.

### The Seven Phases

- **Phase 1 – Project setup and readthrough (GPT-6.2 Astra, High)** — Extracted the scripts, tested English text in-game, and read the full Japanese script to establish character voices, terminology, route context, and genre guidelines.
- **Phase 2 – Translation (GPT-6.2 Sol, High)** — Translated dialogue, narration, choices, and scene titles in playable order, including alternate branches and bonus scenes.
- **Phase 3 – Independent source review (GPT-6.2 Astra, High)** — Compared the entire draft against the Japanese to catch mistranslations, omissions, lost nuances, and places where the English revealed information too early.
- **Phase 4 – Literary editing (GPT-6.2 Astra, High)** — Refined the prose, dialogue, humor, and emotional pacing while keeping each character’s voice distinct.
- **Phase 5 – Proofreading and continuity (GPT-6.2 Astra, High)** — Checked grammar, spelling, punctuation, honorifics, and consistency across routes. I also listened to selected Japanese voice clips to resolve disputed readings.
- **Phase 6 – UI and graphical localization (GPT-6.3 Astra, High)** — Localized menus, settings, signs, and story-related artwork while preserving the original visual style. Added timed bilingual karaoke to the opening and all five endings.
- **Phase 7 – Patch validation and playtesting (GPT-6.3 Astra, High)** — Rebuilt the game, ran automated integrity checks, and playtested all five routes and every choice outcome. Tested both textbox modes, the backlog, saving and loading, fullscreen scaling, and compatibility with Windows set to an English system locale.

Before playtesting, I also ran an **additional bilingual review with GPT-6.3 Astra on High**. This pass compared all 56,058 script entries against the Japanese once more and resulted in 364 further revisions to the English.

### Preserving Written and Spoken Nuances

One detail I especially wanted to preserve was the use of **ruby text** when the written and spoken words intentionally differ. In one exchange, Hina says “taste-test” where the text says “help.” The English patch displays **“taste-test” above “help”** so readers can catch both meanings and understand Yoichi’s reaction.

## Verification and feedback

The [v1.2 release](https://github.com/Dern00/mirai-nostalgia-english-patch/releases/tag/v1.2) includes both downloads. Compare the SHA-256 of your ZIP with the checksum for the [full patch](Mirai-Nostalgia-English-Patch-v1.2.zip.sha256) or the [hotfix](Mirai-Nostalgia-Hotfix-v1.1-to-v1.2.zip.sha256). See the [validation notes](VALIDATION.md) for test coverage and [release metadata](RELEASES.json) for both file lists.

When [reporting an issue](https://github.com/Dern00/mirai-nostalgia-english-patch/issues), include your game version, which executable you launched, the route or menu, and the steps to reproduce it. For text issues, a screenshot, the in-game date and your textbox mode help locate the line. Please mark story spoilers.

## Credits

Original game, story, artwork, music, voices and logo by **[Purple Software](https://www.purplesoftware.jp/products/miranosu/index.html)** and the credited creators. The header pairs the original character artwork from the game’s title screen with custom English lettering and a clock motif.
