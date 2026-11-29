# Telugu Quran app data

Content updates for the Telugu Quran app (`net.teluguislam.quran`), served by GitHub Pages at https://teluguislamnet.github.io/telugu-quran-data.

| File | Contents |
|---|---|
| `ahsanul-bayan/translation-version.json` | `version`, `size`, `sha256` and `format` of the current text. The app reads this at launch. |
| `ahsanul-bayan/translation.json` | `{format, version, translation}`, where `translation` maps every `surah:ayah` to its Ahsanul Bayan Telugu text. Downloaded only when `version` is newer than the app's copy. |

Don't edit these files by hand. They're generated from the app repo's `assets/` with `python3 tool/data_release.py ../telugu-quran-data --version N`.

Ahsanul Bayan Telugu translation by Muhammad Azizur Rahman, published by Shanthi Margam Publication Trust, Hyderabad. Reading pages: https://teluguislam.net/ahsanul-bayan/
