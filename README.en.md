# dataset-ascendance-of-a-bookworm

[日本語](README.md) | English

A relationship dataset for [relationship-visualizer](https://github.com/izanmaacv/relationship-visualizer), covering Parts 1–5 of the original *Ascendance of a Bookworm* light novels (本好きの下剋上 〜司書になるためには手段を選んでいられません〜). It contains 119 people, 47 groups, 176 person-to-person relations, and 15 group-to-group relations. The timeline has six discrete points, each showing a snapshot after finishing the indicated reading range.

## View and use

1. Save [`dist/dataset.json`](dist/dataset.json) from this repository to your device.
2. Open [relationship-visualizer](https://relationship-visualizer.izanma-acv.workers.dev/).
3. Click the work title in the top left, select “Open local dataset.json,” and choose the saved file.

This dataset opens with “Main characters only” by default; use the People selector to show minor characters (app 1.7.0+).
Some people become minor from a specified point (for example, after death or departure) and disappear from the main-only view.

## Version

| Item | Value |
|---|---|
| Data format (`schema_version`) | `1.4` |
| Compatible app | `1.8.0` and later |
| Bundled tool (`tools/dataset.mjs`) | `1.8.0` |
| Check the version | `node tools/dataset.mjs version` |

## Rights and license

- This is an unofficial, fan-made dataset. The titles, characters, and fictional world belong to their respective rights holders, including Miya Kazuki and TO Books. This project is not affiliated with the rights holders.
- [CC0 1.0](LICENSE) applies to our compiled data and original written summaries, not to the underlying work.
- `tools/` is excluded from CC0. The bundled tool and Zod are under the [MIT License](tools/THIRD_PARTY_LICENSES.txt).

## Files

| Path | Contents |
|---|---|
| `meta.json` | Work title, timeline, and layout settings |
| `characters/` | One file per person |
| `groups/` | One file per family, organization, duchy, or other group |
| `dist/dataset.json` | Generated file read by the app; do not edit by hand |
| `tools/dataset.mjs` | Generated validation and build tool; do not edit by hand |

See the app’s [DATA_SCHEMA.en.md](https://github.com/izanmaacv/relationship-visualizer/blob/main/DATA_SCHEMA.en.md) for the format.

## Edit and validate

Use Node.js 24. No additional installation is needed.

```sh
node tools/dataset.mjs validate .
node tools/dataset.mjs build .
```

After editing the data, run `build` and commit the generated `dist/dataset.json` with the source changes.

## Dataset conventions

- **Timeline:** Parts 1–4 each have one point. Part 5 splits at Volume 11 into “Part 5: Avatar of a Goddess, Vol. 1–10” (`p5`) and “Part 5: Avatar of a Goddess, Vol. 11–12” (`p5_2`). To avoid spoilers, the labels distinguish the two points by volume range, not by event.
- **Name changes:** Myne and Rozemyne share one person ID. Part 3 changes the displayed name through `states` and adds the earlier name to `aliases`.
- **Parentage and adoption:** The `kind` of a `child_of` relation distinguishes biological (`biological`) and adoptive (`adoptive`) ties, among others.
- **Non-biological parentage:** Step, adoptive, and foster parent-child ties use `child_of` with the corresponding `kind`. Examples include Ferdinand’s stepmother, the adoptive fathers of Eglantine and Letizia, and Rozemyne’s cover-story mother.
- **Spoiler protection:** `appear_at` controls when a person or group appears, and `reveal_at` controls when a fact is shown. Character states, relationships, and group memberships are recorded by part.

## Sources

- [TO Books](https://www.tobooks.jp/booklove/) and [J-Novel Club](https://j-novel.club/series/ascendance-of-a-bookworm): series and publication information
- [Original web novel by Miya Kazuki](https://ncode.syosetu.com/n4830bu/): a reference for character and affiliation details. The dataset uses the published light novels’ volume boundaries, not web chapter numbers, for spoilers.
- [Ascendance of a Bookworm Wiki (Fandom)](https://ascendance-of-a-bookworm.fandom.com/wiki/Ascendance_of_a_Bookworm): supplementary reference. Character entries link to individual references in `external_links`.
- [Wikipedia: Ascendance of a Bookworm](https://en.wikipedia.org/wiki/Ascendance_of_a_Bookworm): series overview

External links may contain spoilers for all five parts.

| Detail | How it is represented |
|---|---|
| Karstedt, Elvira, and Rozemyne | Karstedt and Elvira are recorded as baptismal parents (`foster`), distinct from formal adoption (`adoptive`). |
| Ferdinand’s parentage | His relationships with Adelbert, Seradina, and Irmhilde are recorded from their respective reveal points. |
