[toc.py](https://github.com/Tkachov/ALERT/blob/main/dat1lib/types/toc.py) | [sections/toc/](https://github.com/Tkachov/ALERT/tree/main/dat1lib/types/sections/toc) | Overstrike: [TOC.cs](https://github.com/Tkachov/Overstrike/blob/main/DAT1/TOC.cs) | [Sections/TOC/](https://github.com/Tkachov/Overstrike/tree/main/DAT1/Sections/TOC) | rivet's [format doc](https://github.com/yretenai/rivet/blob/develop/docs/format/toc.txt)

## Summary

Lists all archives and assets, storing where to find those assets in those archives. [[DAT1]] format, sometimes zlib-compressed. In modding, is tweaked to include mods archives.

Has `ArchiveTOC` string in it, and TOC obviously stands for "table of contents", as it lists all of the content.

Magic is `0x77AF12AF` (compressed, SO/MSMR/MM) or `0x34E89035` (not compressed, RCRA/i30/i33).

File defines spans, in which assets are spread. Every asset is defined by its id (unique number that is usually a hash of asset's original name), index of an archive where this asset's at, offset in that archive and size of the asset. Archives are defined by their filename.

Additionally, there could be "key assets" list, and a few less known properties like archive's bucket and chunkmap numbers.

Since RCRA, it also contains some of the assets' headers, textures list and their metadata.

## i16

In Sunset Overdrive, the format is pretty similar to what we have in MSMR and MM ([i20](#i20)), with a couple of small differences. First, assets' ids are 32-bit. Second, archives' names in the structure are only 16 characters long.

Game comes with 'archive_input.json', 'chunkmap.txt', 'layout.csv' and 'scan.csv' files, which seem to be leftovers that are not used by the game itself. Those were useful to find assets' names and the terms used in those were probably used by developers in their SO scripts. Some of the other works, following their steps, picked up the same terms.

As for the contents of `toc`, SO has only 114 spans (while later games use 256) and contains duplicates of assets. Asset's id is only mentioned once, but sizes section marks how many copies of it exist, and there are this many records in the offsets section. This was supposedly used for faster access on HDDs, because the system could know which archives are currently loaded or even which area of the disk is closer right now, and choose to read the asset from one place or the other. Data in all of such copies is exactly the same.

## i20

**Sections**

| Tag        | Name                              | Short description |
| ---------- | --------------------------------- | ----------------- |
| $\color{#33C0D3}{◆}$ [`EDE8ADA9`](#user-content-EDE8ADA9) | "Archive TOC Header"              | Array of structs describing spans       |
| $\color{#06D7B8}{◆}$ [`506D7B8A`](#user-content-506D7B8A) | "Archive TOC Asset IDs"           | Array of 64-bit asset ids               |
| $\color{#D921D7}{◆}$ [`6D921D7B`](#user-content-6D921D7B) | "Archive TOC Key Asset IDs"       | Array of "key" asset ids                |
| $\color{#5BCF46}{◆}$ [`65BCF461`](#user-content-65BCF461) | "Archive TOC Asset Metadata"      | Array of assets' size/count records     |
| $\color{#CD720B}{◆}$ [`DCD720B5`](#user-content-DCD720B5) | "Archive TOC Asset Dupe Metadata" | Array of assets' archive/offset records |
| $\color{#98ABFF}{◆}$ [`398ABFF0`](#user-content-398ABFF0) | "Archive TOC File Metadata"       | Array of structs describing archives    |

File defines 256 spans. Every 8 of them form a locale, and within those 8 spans with even index (0, 2, 4 and 6) are for DAT1 assets, and odd ones are for raw assets. Languages that correspond to locales depend on the game.

Assets ids are listed by span, and are sorted within the span in ascending order.

List of key assets is of unclear use, and typically is not modified. In MSMR, it contains only .zone files, 12162 of them (which is ~99% of all .zones that are in game).

Archives that are listed last are filenames (up to 64 characters long) with "install bucket" and "chunkmap" numbers. Those are not exactly known, and using 0 as their values seems to work just fine.

Assets' offsets in the archive are given for the uncompressed stream, even if archive itself is [[DSAR]]-compressed.

## i29

**Sections**

| Tag        | Name                            | Short description |
| ---------- | ------------------------------- | ----------------- |
| $\color{#33C0D3}{◆}$ [`EDE8ADA9`](#user-content-EDE8ADA9) | "Archive TOC Header"            | Array of structs describing spans             |
| $\color{#06D7B8}{◆}$ [`506D7B8A`](#user-content-506D7B8A) | "Archive TOC Asset IDs"         | Array of 64-bit asset ids                     |
| $\color{#5BCF46}{◆}$ [`65BCF461`](#user-content-65BCF461) | "Archive TOC Asset Metadata"    | Array of assets' size/archive/offset records  |
| $\color{#98ABFF}{◆}$ [`398ABFF0`](#user-content-398ABFF0) | "Archive TOC File Metadata"     | Array of structs describing archives          |
| $\color{#6A6C8C}{◆}$ [`36A6C8CC`](#user-content-36A6C8CC) | "Archive TOC Texture Asset Ids" | Array of .texture asset ids                   |
| $\color{#9FB9DD}{◆}$ [`C9FB9DDA`](#user-content-C9FB9DDA) | "Archive TOC Texture Meta"      | Array of .texture metadata                    |
| $\color{#229709}{◆}$ [`62297090`](#user-content-62297090) | "Archive TOC Texture Header"    | One int32 telling how many textures there are |
| $\color{#54BDED}{◆}$ [`654BDED9`](#user-content-654BDED9) | "Archive TOC Asset Header Data" | Array of assets' headers                      | 

Format is similar to previous games. However, assets no longer duplicate, and there is no "key" assets list anymore. But, there is now a list of textures, with their metadata put directly in this file. Similarly, assets' headers are also here. Archives' struct has also changed slightly, seemingly no longer includes "install bucket" and "chunkmap", and instead has timestamp and version numbers.

Typically, only assets from 0th span (in every 8, aka locale) have headers. Overstrike .stage format allows to specify whether asset's first 36 bytes need to go into toc or not. Adding new textures through .stage is not supported as 72 bytes of texture meta cannot (yet?) be determined by file contents, and there is no way to specify if asset is texture. Some research for it was done in [Ripped Apart](https://github.com/chaoticgd/ripped_apart/blob/main/testtexturemeta.c#L36).

## Sections

$\color{#DE8ADA}{◆}$ [Archive TOC Header](#user-content-EDE8ADA9)  
$\color{#06D7B8}{◆}$ [Archive TOC Asset IDs](#user-content-506D7B8A)  
$\color{#D921D7}{◆}$ [Archive TOC Key Asset IDs](#user-content-6D921D7B)  
$\color{#5BCF46}{◆}$ [Archive TOC Asset Metadata](#user-content-65BCF461)  
$\color{#CD720B}{◆}$ [Archive TOC Asset Dupe Metadata](#user-content-DCD720B5)  
$\color{#98ABFF}{◆}$ [Archive TOC File Metadata](#user-content-398ABFF0)  
$\color{#6A6C8C}{◆}$ [Archive TOC Texture Asset Ids](#user-content-36A6C8CC)  
$\color{#9FB9DD}{◆}$ [Archive TOC Texture Meta](#user-content-C9FB9DDA)  
$\color{#229709}{◆}$ [Archive TOC Texture Header](#user-content-62297090)  
$\color{#54BDED}{◆}$ [Archive TOC Asset Header Data](#user-content-654BDED9)  

<hr/>

### <a id="EDE8ADA9" /> $\color{#DE8ADA}{◆}$ EDE8ADA9: Archive TOC Header

`i16` `i20` `i29` | [`SpansSection`](https://github.com/Tkachov/ALERT/blob/main/dat1lib/types/sections/toc/spans.py)

Array of span structs. Struct contains two 32-bit integers: index of first asset in the span and count of assets in it.

<hr/>

### <a id="506D7B8A" /> $\color{#06D7B8}{◆}$ 506D7B8A: Archive TOC Asset IDs

`i16` `i20` `i29` | [`AssetIdsSection`](https://github.com/Tkachov/ALERT/blob/main/dat1lib/types/sections/toc/asset_ids.py)

Array of assets' ids (32-bit in i16, 64-bit later).

<hr/>

### <a id="6D921D7B" /> $\color{#D921D7}{◆}$ 6D921D7B: Archive TOC Key Asset IDs

`i16` `i20` | [`KeyAssetsSection`](https://github.com/Tkachov/ALERT/blob/main/dat1lib/types/sections/toc/key_assets.py)

Array of "key" assets' ids (32-bit in i16, 64-bit later).

<hr/>

### <a id="65BCF461" /> $\color{#5BCF46}{◆}$ 65BCF461: Archive TOC Asset Metadata

`i16` `i20` `i29` | [`SizesSection`](https://github.com/Tkachov/ALERT/blob/main/dat1lib/types/sections/toc/sizes.py)

Array of structs, one struct per asset.

Before i29, struct consists of three 32-bit integers: number of duplicates, asset size and index of first duplicate in $\color{#CD720B}{◆}$ [DCD720B5](#user-content-DCD720B5).

Since i29, struct contains four 32-bit integers: asset size, index of archive asset is in, offset in that archive, and, optionally, offset to asset header in $\color{#54BDED}{◆}$ [654BDED9](#user-content-654BDED9). If asset has no header, offset is equal to FFFFFFFF.

<hr/> 

### <a id="DCD720B5" /> $\color{#CD720B}{◆}$ DCD720B5: Archive TOC Asset Dupe Metadata

`i16` `i20` | [`OffsetsSection`](https://github.com/Tkachov/ALERT/blob/main/dat1lib/types/sections/toc/offsets.py)

Array of structs, one struct per asset duplicate. Struct contains two 32-bit integers: index of archive asset duplicate is in and its offset in that archive.

<hr/> 

### <a id="398ABFF0" /> $\color{#98ABFF}{◆}$ 398ABFF0: Archive TOC File Metadata

`i16` `i20` `i29` | [`ArchivesSection`](https://github.com/Tkachov/ALERT/blob/main/dat1lib/types/sections/toc/archives.py)

Array of structs describing archives.

Struct is 24 bytes long in i16, 72 bytes in i20 and 66 in i29.

Before i29, it starts with two 32-bit integers, that seem to be "install bucket" and "chunkmap" numbers (according to Sunset Overdrive leftover files). The rest is 0-terminated string, filename of archive, relative to toc file.

In i29, first 40 bytes are 0-terminated filename string. The rest are unknown numbers, some of which are possibly timestamp and version of archive.

<hr/>

### <a id="36A6C8CC" /> $\color{#6A6C8C}{◆}$ 36A6C8CC: Archive TOC Texture Asset Ids

`i29` | [`TexturesSection`](https://github.com/Tkachov/ALERT/blob/main/dat1lib/types/sections/toc/rcra.py#L35)

Array of texture assets' ids.

<hr/>

### <a id="C9FB9DDA" /> $\color{#9FB9DD}{◆}$ C9FB9DDA: Archive TOC Texture Meta

`i29`

Array of structs per texture. Each struct is 72 bytes long.

<hr/>

### <a id="62297090" /> $\color{#229709}{◆}$ 62297090: Archive TOC Texture Header

`i29`

One 32-bit integer, number of textures in $\color{#6A6C8C}{◆}$ [36A6C8CC](#user-content-36A6C8CC) and $\color{#9FB9DD}{◆}$ [C9FB9DDA](#user-content-C9FB9DDA).

<hr/>

### <a id="654BDED9" /> $\color{#54BDED}{◆}$ 654BDED9: Archive TOC Asset Header Data

`i29` | [`AssetHeadersSection`](https://github.com/Tkachov/ALERT/blob/main/dat1lib/types/sections/toc/rcra.py#L10)

Array of assets' headers. Each header is 36 bytes long. Offset to the header, if asset has one, is specified in $\color{#5BCF46}{◆}$ [65BCF461](#user-content-65BCF461).

<hr/>