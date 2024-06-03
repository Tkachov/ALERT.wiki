This page briefly describes the features web app has.

## Launching

Extract release .zip and run 'server.exe' from the folder. A command line window will open, telling which addresses web app runs on. Open any of these in your web browser. [localhost:55555](http://localhost:55555/) should work.

In there, it'd ask you to enter full path to your 'toc' file. Type it there and press Enter to get started.

## General

![Assets Browser screenshot](https://github.com/Tkachov/ALERT/assets/1948111/8f96a428-94d5-4337-9d07-0dc8394b80f9)

After it loads 'toc', main Assets Browser view should appear. On the left, it shows all of the named assets in a tree. In the center, there's a search and its results. Below those, explorer-like view of a currently open folder. On the right, details about currently selected item: some information, like name, asset ID and type, and available actions, such as saving it on disk or viewing its sections.

<br/>

![start button](https://github.com/Tkachov/ALERT/assets/1948111/536bc6d3-ec48-478d-9d47-220451f9660e)

On the very bottom it has a windows bar and a "start" button, which opens a menu (currently with just one option).

<br/>

![recently viewed and favorites](https://github.com/Tkachov/ALERT/assets/1948111/f2f1ad9b-d13f-4c67-a74d-abd46e2387d8)

On the bottom of the tree view, there are two collapsible sections, which could be useful to quickly navigate to recently open or favorite assets.

<br/>

![.localization asset with 23 variants selected](https://github.com/Tkachov/ALERT/assets/1948111/d8bd4caf-fe24-4fab-9707-ad1510f76b25)

When you select an asset, tree view moves to show it, and explorer view opens containing folder, also scrolling down to the selected asset. If asset has variants in different spans, number of variants is shown in a small square on its icon, and all of the variants are shown in search results area. Results can be sorted by any of the columns in either ascending or descending order by clicking on column title.

## Stages

![adding directory to stage](https://github.com/Tkachov/ALERT/assets/1948111/8485f045-bbec-4226-ab19-4c0457f5f94c)

Selected asset or directory can be added to stage. Stages are folders on your disk with assets extracted to them, following the game's directories structure. Adding a directory is not recursive (doesn't extract subdirectories), and extracts all of the variants of assets in it.

<br/>

![stage asset selected](https://github.com/Tkachov/ALERT/assets/1948111/1cf203e7-f64f-4b53-9ebd-ebf257c80d02)

Assets from stages can be accessed the same way as ones from game archives. Stages are listed in the top of the tree view, and there's a "Refresh" button you can press if you have changed something on disk outside of the app and want it to load those changes. On the picture, you can see that both stage and game variants of asset are displayed in the search results. Also, picture shows that app displays previews for .texture assets (however, it only generates a preview after you select the asset; previews are stored between sessions).

## Sections

![sections view](https://github.com/Tkachov/ALERT/assets/1948111/8ad787ec-80b3-4948-8707-094f5013a7a5)

For any [[DAT1]] assets, app allows to view their sections. Some sections have custom appearance, others simply display hex representation of their data.

<br/>

![sections editing](https://github.com/Tkachov/ALERT/assets/1948111/7c6ec18e-7127-4a99-b578-0d7ae5c063bf)

There's also ability to extract sections one by one or replace them with custom content and save the modified file.

<br/>

![reference viewer](https://github.com/Tkachov/ALERT/assets/1948111/0e524a7f-7bbf-428a-98f1-aeeb0aa8b34c)

And there's a reference viewer, that tries to find all references to other assets in the selected asset, and display them in a tree (sublevels being references from referenced assets). The list might be incomplete, as not all of the sections are researched, but still could be useful to find other "connected" assets and navigate to them.

## Viewers

![texture viewer](https://github.com/Tkachov/ALERT/assets/1948111/d9e60264-cd27-41d6-bbb7-0abd3bd75bda)

For some of the asset types, there are custom viewers. .texture's mipmaps can be viewed and saved as .png. Doesn't support texture arrays.

<br/>

![model viewer](https://github.com/Tkachov/ALERT/assets/1948111/c7c6f917-4b70-40de-9855-94a76b4efd85)

.model can be previewed in 3D, with controls allowing to view different LODs, lookgroups, hide some of the meshes and navigate to .material files used.

.material preview is very basic, so .model displayed can appear very different from in-game visuals.

<br/>

![piece of i29_default.missions.nodegraph](https://github.com/Tkachov/ALERT/assets/1948111/18fea76b-16b4-4041-924f-b61f438e3718)

Reconstruction of .nodegraph can be viewed as well, but doesn't support subgraphs.

## Compare & Diff

![compare](https://github.com/Tkachov/ALERT/assets/1948111/8011fcbd-a3b0-4b07-8751-88ced74b9ea3)

Finally, assets can be added to compare list and opened in Compare & Diff tool. Compare allows to see two assets' sections side by side.

<br/>

![diff](https://github.com/Tkachov/ALERT/assets/1948111/131aa881-3d86-43d1-8e2d-e21354316768)

And Diff shows the difference between sections' content.
