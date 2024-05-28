* **[[DAT1]]** — universal container format almost all of game's assets are wrapped into. Contains arbitrary amount of sections, each section having its own binary format. Sections with the same tag share format, and typically present only in assets of the same type. Some sections are always present in assets of a type, others can be missing if asset is not supposed to have corresponding data.

* **[[DSAR]]** — compression format used in game's archives.

* **DDL** — Insomniac's ["Data Description Language"](https://github.com/macton/DDLParser). Somewhat like binary JSON, used in a lot of DAT1 sections to store data. Technically, we're dealing with serialized data, without using the original descriptions. Some research was done in [rivet](https://github.com/yretenai/rivet/tree/develop/docs/ddl).

* **DDS** — [DirectDraw Surface](https://en.wikipedia.org/wiki/DirectDraw_Surface). Textures' pixels data is .dds without header. Header might be recollected from game's own .texture header. In RCRA, textures are compressed with [GDeflate](https://github.com/NVIDIA/libdeflate/).

* **SWF/GFX** — [Scaleform](https://en.wikipedia.org/wiki/Scaleform_GFx) (basically Macromedia Flash) files. Were used for UI before RCRA. Not wrapped in DAT1. One can use JPEXS Free Flash Decompiler to work with such files.

* **BIK** — [Bink Video](https://en.wikipedia.org/wiki/Bink_Video), in .movie files. Not wrapped in DAT1.

* **BNK** — [Wwise](https://en.wikipedia.org/wiki/Audiokinetic_Wwise) soundbank. Stored as one of .soundbank sections. One can use [wwiser](https://github.com/bnnm/wwiser), [wwiseutil](https://github.com/hpxro7/wwiseutil), [soundbank-editor](https://github.com/t1f7/soundbank-editor) and possibly lots of other tools to work with it.

* **WEM** — Wwise audio format. Not wrapped in DAT1, and wem assets have asset ids, different from normal assets (don't have names and instead simply encode wem id). One can use [vgmstream](https://vgmstream.org/) to play and [Wwise app](https://www.audiokinetic.com/en/download/) to make .wems.

Just like in [files](Files), pages for the formats start by linking the code that works with them. It works, so it's the most precise documentation there is.