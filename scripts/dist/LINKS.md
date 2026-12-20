# SmartTranslate distributable links

Canonical branch: **main** (installer + bundles). Current bundles: v1 `1.2.1-standalone`, Pro `1.2.1-pro-standalone`; installer `2.0.1`.

Requirements: Scriptable, **iCloud Drive on** (allowed for Scriptable), and a **DeepL API key** (free `:fx` key is fine — not just a Translator login).

## Easiest: Installer (recommended)

Paste **one small installer** into Scriptable and run it **once**. It will:

1. Download the app from GitHub
2. Save it as a real Scriptable script (`SmartTranslate` or `SmartTranslatePro`)
3. **Delete this installer** from your script list
4. Open the installed app — first launch is setup only (DeepL + languages), then it exits; **run it again** to translate

Buttons: **Install SmartTranslate (v1)** or **Install SmartTranslate Pro**.

### SmartTranslate installer

- **Raw:** https://raw.githubusercontent.com/CMRNCHN/smart_translate/main/scripts/dist/install-smarttranslate.js
- **GitHub:** https://github.com/CMRNCHN/smart_translate/blob/main/scripts/dist/install-smarttranslate.js

## Manual install (paste full bundle)

Paste either raw file into **one** Scriptable script (any name). Prefer the installer above — full bundles are ~100KB+ and hard to Select All on iPhone Safari.

### SmartTranslate (v1)

- Raw: https://raw.githubusercontent.com/CMRNCHN/smart_translate/main/scripts/dist/SmartTranslate.js

### SmartTranslate Pro

- Raw: https://raw.githubusercontent.com/CMRNCHN/smart_translate/main/scripts/dist/SmartTranslatePro.js

## Rebuild

```bash
node tools/bundle.mjs
node tools/build-installer.mjs
```
