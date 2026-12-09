# GIF sources

The scripts are in the add-on repository (antbaga/BagaSew, `tools/`). Clone both repositories side by side; the scripts write into `../BagaSew_Documentation/docs/assets/gifs`.

`assets/gifs/<tool>.gif` are the tool films of the add-on (`bagasew/demos/<tool>.png` + `.json`, recorded by
`tools/record_demos.py`), converted frame by frame at 1.5x with `tools/demos_to_gifs.py`:

    python tools/demos_to_gifs.py bagasew/demos ../BagaSew_Documentation/docs/assets/gifs 1.5

Re-run it after recording a film again. Stills in `assets/img/` are screenshots of the add-on.

The other GIFs (`avatar`, `garment-*`, `assembly`, `fitmap`, `inflate`) show results rather than a tool in hand. They are
rendered headless with Workbench by `tools/render_doc_films.py`, which builds the scene with the add-on's own code
and runs the real simulation:

    python tools/render_doc_films.py avatar     # bpy from PyPI + warp-lang + newton + Pillow; or blender -b --python ... -- avatar

Films: avatar, tshirt, skirt, trousers, dress, hoodie, assembly, fitmap, inflate.
