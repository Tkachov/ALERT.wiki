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

`TODO`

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
```