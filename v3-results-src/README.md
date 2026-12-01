# PONDEROSA V3 results page (`/v3-results`)

The live page is `public/v3-results/index.html`: one self-contained HTML file (no build step; Vite copies
`public/` into `dist/` as-is). It covers PONDEROSA's features, the one-command runner, SacMEGA,
1000 Genomes, the three macaque runs, a pedigree viewer and overall accuracy.

## Editing

- **Quick text edits:** edit `public/v3-results/index.html` directly. Section text is plain HTML near the top;
  card and table text is in the `<script>` (search for the words you want to change).
  The long `const DATA = {...}` line is the embedded results; leave it alone.
- **Regenerating from new HIVE results:** edit `template.html` here, then rebuild with
  [`ponderosa-improved/presentation/build.py`](https://github.com/ManilMehta/ponderosa-improved/tree/main/presentation)
  (`build.py` is copied here for reference) against an export from `hive/export_results.sh`:

      python build.py --export ponderosa_results_export --out ../public/v3-results/index.html

  It needs the SacMEGA July calls file in `data/` (participant-level, not committed). SacMEGA IDs are
  replaced with S001… labels unless `--real-ids` is passed.

## Presenting

Arrow keys, space, `j` `k` move between slides; `f` full screen, `n` hides the menu; the graphs and pedigree viewer are interactive
(drag, double-click to rename, load a colony pedigree file in the viewer).
