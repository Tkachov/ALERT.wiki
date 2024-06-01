[dag.py](https://github.com/Tkachov/ALERT/blob/main/dat1lib/types/dag.py) | [sections/dag/unknowns.py](https://github.com/Tkachov/ALERT/blob/main/dat1lib/types/sections/dag/unknowns.py) | rivet's [format doc](https://github.com/yretenai/rivet/blob/develop/docs/format/dag.txt)

## Summary

Defines dependency graph for assets. [[DAT1]] format, sometimes zlib-compressed. Includes assets' names, thus is useful when making 'hashes.txt'. Assets are not required to be listed here, so it usually stays unchanged in modding.

Has `DependencyDag` string in it, and Dag obviously stands for "directed acyclic graph".

Magic is `0x891F77AF` (compressed, SO/MSMR/MM) or `0xB8EF3955` (not compressed, RCRA/i30/i33).

As this file doesn't have to be edited for mods to work, it typically isn't. Because of that, ALERT implementation is very incomplete. Other implementations: [Ripped Apart](https://github.com/chaoticgd/ripped_apart/blob/main/dag.c), [rivet](https://github.com/yretenai/rivet/blob/develop/src/data/dag.cpp).

## Sections

$\color{#33C0D3}{◆}$ [Asset Ids](#user-content-933C0D32)  
$\color{#101A6C}{◆}$ [Asset Names](#user-content-D101A6CC)  
$\color{#A0266B}{◆}$ [Asset Types](#user-content-7A0266BC)  
$\color{#958372}{◆}$ [Dependency Links Heads](#user-content-F958372E)  
$\color{#C91D1C}{◆}$ [Dependency Links](#user-content-BC91D1CC)  
$\color{#FEC699}{◆}$ [LC Link Heads](#user-content-BFEC699F)  

<hr/>

### <a id="933C0D32" /> $\color{#33C0D3}{◆}$ 933C0D32: Asset Ids

[`x933C0D32_Section`](https://github.com/Tkachov/ALERT/blob/main/dat1lib/types/sections/dag/unknowns.py#L64)

Array of 64-bit assets' ids.

<hr/>

### <a id="D101A6CC" /> $\color{#101A6C}{◆}$ D101A6CC: Asset Names

[`AssetNamesSection`](https://github.com/Tkachov/ALERT/blob/main/dat1lib/types/sections/dag/unknowns.py#L94)

Array of 32-bit offsets to assets' name strings.

<hr/>

### <a id="7A0266BC" /> $\color{#A0266B}{◆}$ 7A0266BC: Asset Types

[`AssetTypeSection`](https://github.com/Tkachov/ALERT/blob/main/dat1lib/types/sections/dag/unknowns.py#L28)

Array of 1-byte values indicating assets' types. For deducted types, see the code.

<hr/>

### <a id="F958372E" /> $\color{#958372}{◆}$ F958372E: Dependency Links Heads

[`DependenciesSection`](https://github.com/Tkachov/ALERT/blob/main/dat1lib/types/sections/dag/unknowns.py#L133)

Array of 32-bit indexes of items that are heads of dependencies linked lists.

<hr/>

### <a id="BC91D1CC" /> $\color{#C91D1C}{◆}$ BC91D1CC: Dependency Links

[`xBC91D1CC_Section`](https://github.com/Tkachov/ALERT/blob/main/dat1lib/types/sections/dag/unknowns.py#L162)

Array of 32-bit indexes of assets (from $\color{#33C0D3}{◆}$ [933C0D32](#user-content-933C0D32), $\color{#101A6C}{◆}$ [D101A6CC](#user-content-D101A6CC) and $\color{#A0266B}{◆}$ [7A0266BC](#user-content-7A0266BC)).

<hr/>

### <a id="BFEC699F" /> $\color{#FEC699}{◆}$ BFEC699F: LC Link Heads

[`xBFEC699F_Section`](https://github.com/Tkachov/ALERT/blob/main/dat1lib/types/sections/dag/unknowns.py#L220)

Array of 32-bit indexes of items that are heads of dependencies linked lists, similarly to $\color{#958372}{◆}$ [F958372E](#user-content-F958372E)?

<hr/>