# Telugu Quran app data

Content updates for the Telugu Quran app (`net.teluguislam.quran`), served by GitHub Pages at https://teluguislamnet.github.io/telugu-quran-data.

| File | Contents |
|---|---|
| `manifest.json` | `{format, files}`: the `version`, `size` and `sha256` of each file below. The app reads this at launch. |
| `quran-uthmani.txt` | The Tanzil Uthmani Arabic text (version 1.1, with pause marks, sajdah and rub-el-hizb signs), verbatim, as `surah|ayah|text` lines |
| `ahsanul-bayan.json` | Every `surah:ayah` and its Ahsanul Bayan Telugu text |
| `ahsanul-surah-introductions.json` | The 114 Surah introductions |
| `ahsanul-footnotes/001.json` … `114.json` | Each Surah's footnotes and the ayahs they belong to |
| `divya-quran-sandesham.json` | Every `surah:ayah` of Divya Quran Sandesham, with its footnotes where the book prints them |
| `divya-surah-introductions.json` | Its 114 Surah introductions |
| `english-hilali-khan.json` | The Noble Qur’an English translation (Hilali – Muhsin Khan): every `surah:ayah` as `[text, footnotes]` |
| `telugu-pronunciation.json` | How every `surah:ayah` is read, in Telugu script, from *Ahsanul Bayan – Telugu Awaz* |

A file's version goes up only when its content changes, and the app downloads only the files that are newer than its own copy.

Don't edit these files by hand. They're copied from the app repo's `assets/` with `python3 tool/data_release.py ../telugu-quran-data`.

Arabic text: Tanzil Quran Text (Uthmani, version 1.1), Copyright (C) 2007-2026 Tanzil Project, Creative Commons Attribution 3.0, https://tanzil.net/docs/text_license. The file keeps Tanzil's license block.

Ahsanul Bayan Telugu translation by Muhammad Azizur Rahman, published by Shanthi Margam Publication Trust, Hyderabad. Reading pages: https://teluguislam.net/ahsanul-bayan/

Divya Quran Sandesham Telugu translation by Dr. Abdul-Raheem Mohammed Moulana, published by the King Fahd Complex for Printing of the Holy Quran, Madinah. Reading pages: https://teluguislam.net/divya-quran/

The Noble Qur’an English translation by Dr. Muhammad Taqi-ud-Din Al-Hilali and Dr. Muhammad Muhsin Khan. Reading pages: https://abdurrahman.org/noble-quran/
