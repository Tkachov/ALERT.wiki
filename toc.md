[toc.py](https://github.com/Tkachov/ALERT/blob/main/dat1lib/types/toc.py) | [sections/toc/](https://github.com/Tkachov/ALERT/tree/main/dat1lib/types/sections/toc) | Overstrike: [TOC.cs](https://github.com/Tkachov/Overstrike/blob/main/DAT1/TOC.cs) | [Sections/TOC/](https://github.com/Tkachov/Overstrike/tree/main/DAT1/Sections/TOC) | rivet's [format doc](https://github.com/yretenai/rivet/blob/develop/docs/format/toc.txt)

## Summary

Lists all archives and assets, storing where to find those assets in those archives. DAT1 format, sometimes zlib-compressed. In modding, is tweaked to include mods archives.

`TODO: dat1 page link`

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

`TODO`

## i29

`TODO`

## Sections

`TODO`

```
EDE8ADA9 | Spans        | "Archive TOC Header"
506D7B8A | Asset IDs    | "Archive TOC Asset IDs"
6D921D7B | Key Assets   | "Archive TOC Key Asset IDs"
65BCF461 | Size Entries | "Archive TOC Asset Metadata"
DCD720B5 | Offsets      | -
398ABFF0 | Archives Map | "Archive TOC File Metadata"
```
```
EDE8ADA9 | Spans        | "Archive TOC Header"
506D7B8A | Asset IDs    | "Archive TOC Asset IDs"
65BCF461 | "Archive TOC Asset Metadata"
398ABFF0 | Archives Map | "Archive TOC File Metadata"
36A6C8CC | "Archive TOC Texture Asset Ids"
C9FB9DDA | "Archive TOC Texture Meta"
62297090 | "Archive TOC Texture Header"
654BDED9 | "Archive TOC Asset Header Data"
```