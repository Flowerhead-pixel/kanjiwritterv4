# Kanji Writer

Writing practice for 668 JLPT kanji (N5–N3), from your encyclopedia PDF. You see the meaning, write the kanji, check it, and grade yourself (Missed / Hard / Got it). Reviews are scheduled at 1, 3, 7, 14, 30 and 60 days, and the **Today** button gives you what is due plus new kanji (5 to 20 a day, your choice). A kanji counts as mastered once you still remember it after a 14+ day gap. Kanji missed 4+ times are flagged as leeches and prompt you to write your own memory story. Hana, a flower buddy, grows as you master kanji and wilts if you skip days. Light, dark or automatic theme.

## Practice modes
All modes feed one shared record, one progress bar and one stats page. A kanji you already practised today is skipped in other modes (setting: show them anyway) but never removed.
- **Today**: due reviews, then new kanji.
- **Topics**: the original practice by theme and level (mix, due, weak, unseen).
- **Chains**: 66 component chains from *Kanji Connections* with memory stories, shown on every answer screen.
- **Sound echo**: guess the on-reading from the sound part (102 kanji).
- **Pairs**: 15 reversed pairs such as 会社 / 社会, written from the meaning.
- **Look-alikes**: pick the right kanji from a similar-looking twin (from the encyclopedia notes).
- **Weak kanji**: anything weak in writing, reading or look-alikes.

Writing modes move the review schedule (only when a kanji is due). Quiz modes (echo, look-alikes) are tracked separately and show up in stats and weak kanji, but do not change mastery.

Story text and notes come from your own copy of the book and encyclopedia, so keep this app private. A timer logs your study time, and a Stats screen shows progress, the last 7 days, weak themes and weak kanji.

## Get the APK (no Android Studio needed)
1. Create a new GitHub repository and push this folder to the `main` branch.
2. Open the repo's **Actions** tab → **Build Android APK** (it also runs on every push; or use *Run workflow*).
3. When it finishes, open the run and download **kanji-writer-apk** → unzip → `app-debug.apk`.
4. Copy it to your phone and install (allow "install unknown apps" when asked).

## Run locally instead
Needs Node 20, Java 17 and Android Studio/SDK: `npm install && npx cap add android && npx cap sync android && npx cap open android`

## Edit the app
All UI and data live in `www/index.html`. Progress is stored on the device (localStorage).

## Backup
Stats → Backup: **Export file** opens the share sheet (save to Drive/Files), **Import file** restores a `.json` backup (replaces current progress). **Copy / Paste** is a fallback that uses plain text.

## App icon
`assets/icon-only.png`, `icon-foreground.png` and `icon-background.png` are turned into all Android icon sizes during the build (`capacitor-assets`). Replace those three 1024×1024 PNGs to change the icon.

## Signing (installing updates over an old APK)
`debug.keystore` is a fixed debug key committed to the repo. The workflow copies it to `~/.android/` before building, so every build has the same signature and a new APK installs over the old one. (If you previously installed an APK from a build with a *different* key, uninstall it once first; progress is stored on the device, so use Stats → Backup → Export before uninstalling.) Don't reuse this key for a Play Store release.

## Upgrading from the old version
Existing progress is kept and converted automatically. Kanji you had 'mastered' by 3 right in a row are rescheduled for review in 3 days, so the mastered count starts lower and rebuilds from real retention.
