[dag.py](https://github.com/Tkachov/ALERT/blob/main/dat1lib/types/dag.py) | [sections/dag/unknowns.py](https://github.com/Tkachov/ALERT/blob/main/dat1lib/types/sections/dag/unknowns.py) | rivet's [format doc](https://github.com/yretenai/rivet/blob/develop/docs/format/dag.txt)

## Summary

Defines dependency graph for assets. DAT1 format, sometimes zlib-compressed. Includes assets' names, thus is useful when making 'hashes.txt'. Assets are not required to be listed here, so it usually stays unchanged in modding.

`TODO: dat1 page link`

Has `DependencyDag` string in it, and Dag obviously stands for "directed acyclic graph".

Magic is `0x891F77AF` (compressed, SO/MSMR/MM) or `0xB8EF3955` (not compressed, RCRA/i30/i33).

As this file doesn't have to be edited for mods to work, it typically isn't. Because of that, ALERT implementation is very incomplete. Other implementations: [Ripped Apart](https://github.com/chaoticgd/ripped_apart/blob/main/dag.c), [rivet](https://github.com/yretenai/rivet/blob/develop/src/data/dag.cpp).

## Sections

`TODO`

```
933C0D32 | "Asset Ids"
D101A6CC | "Asset Names"
7A0266BC | "Asset Types"
F958372E | "Dependency Links Heads"
BC91D1CC | "Dependency Links"
BFEC699F | "LC Link Heads"
```