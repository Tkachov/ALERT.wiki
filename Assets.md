WIP

`TODO: write some general info here`
`TODO: spans, ids, archives`
`TODO: non-DAT1 assets`

Additionally, even though all assets with the same extension used to have the same asset type (in MSMR, MM, RCRA), it seems that this actually is not asset type, and instead a field that indicates version. (something about CRC32 being of commit messages) (something about assets having different values despite being same extension) `TODO: put in correct place and finish writing this paragraph`

`TODO: link to reports`

## Types

| [[dag]]&nbsp;type\* | Extension         | Description               |
| ------------------- | ----------------- | ------------------------- |
| 0                   | [[.level]]        | Not researched enough. Obviously, describes "level". There's only one level in SO, MSMR, MM and RCRA (despite latter having different planets, and warehouses/buildings separate from open world in MSMR/MM).
| 1                   | [[.zone]]         | Not researched enough. Describes hexagon (?) tiles that worlds consist of. Probably lists actors that should be present in a zone, with some triggers or whatever.
| 2                   | [[.actor]]        | Not researched enough. Describes game actors, with their components, references to models, etc.
| 3                   | [[.conduit]]      | Not researched enough.
| 4                   | .config           | Binary JSON-like structures holding data. There are different types of configs, with different structure they allow. Possibly, original structures are described using [DDL](https://github.com/macton/DDLParser).
| 5                   | [[.cinematic2]]   | Not researched enough. Possibly, describe cut-scenes' camera and actors movement, as well as actors spawns and other actions.
| 6                   | [[.model]]        | Stores different model data, such as submeshes, LODs, geometry, skeleton, shapekeys, references to materials, etc.
| 7                   | .animclip         | Not researched enough. Stores base state, frames deltas, "custom tracks", "triggers", morph data.
| 8                   | [[.animset]]      | Not researched enough. Stores references to animclips.
| 9                   | .material         | Not researched enough. Stores reference to material template, shader, texture and scalar parameters' values.
| 10                  | .materialgraph    | Not researched enough. Stores shader, texture and scalar parameters' values.
| 11                  | [[.texture]]      | Stores [DDS](https://en.wikipedia.org/wiki/DirectDraw_Surface)-like pixels data, with a custom header (that should be enough to reconstruct DDS header).
| 12                  | [[.atmosphere]]   | Not researched enough. Determines environment settings, such as lighting and cubemap.
| 13                  | [[.visualeffect]] | Not researched enough. Particles and other VFX?
| 14                  | [[.soundbank]]    | Stores Wwise .bnk and some other audio-related data.
| 15                  | .localization     | Stores text keys and corresponding localized values.
| 18                  | [[.zonelightbin]] | Not researched enough.
| 19                  | [[.levellight]]   | Not researched enough.
| 20                  | [[.nodegraph]]    | Not researched enough. Used somewhat like visual programming to define missions order?
| 22                  | [[.wwiselookup]]  | Not researched enough.

\* — byte value used in dag's $\color{#A0266B}{◆}$ [Asset Types](dag#user-content-7A0266BC) section.

Pages for types contain information about sections used in assets of that type. Just like in [files](Files), pages start by linking the code that works with them. It works, so it's the most precise documentation there is.

`TODO: links to pages here`