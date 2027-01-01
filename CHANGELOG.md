# FieldLab Pro

## 3.5.0 Preview 16

### Resolved

- Fixed 23 stale release labels in the desktop UI, translated guides and result headings. Preview 15 showed Preview 13 in some windows.
- F6 reports absolute field error when the reference RMS is at or below 1e−12. Relative error is blank in CSV and null in JSON. A zero total weight still fails validation.

### Known limitations

The near-zero convention is expressed in the selected field units. The correction does not establish a continuum error bound.

## 3.5.0 Preview 15

### Added

- F6 reference studies can export JSON, with one record per resolution, and a log–log PNG. F10 saves both alongside the original outputs.
- The [validation notes](docs/P15.md) summarize prior comparisons in a machine-readable release bundle. Windows-SHA256.txt covers the executable, native DLL and material database.

### Resolved cases from the archived study

- Correcting the edge representation reduced the circular aperture RMS at 100 PPW from 0.008498 to 0.002610. The observed order between 50 and 100 PPW rose from 1.147 to 1.900.
- Removing internal seams and aligning sampling grids improved reflection symmetry. A retrospective combined screen accepted 5/44 original and 44/44 corrected comparisons. The reported improvement includes changes to the reference setup. The physical models and solver discretizations remain distinct.

### Known limitations

- The archive comparison and numerical convergence estimates do not certify a continuum error bound. The 44 archived cases do not cover other geometries.
- Device buffer estimates exclude runtime overhead. F6 reports process working set after each solve. Timing data are individual observations.
- Verification of the installer used an isolated test registration. Window layout checks used offscreen rendering.

[Preview 14](docs/P14.md) · [Preview 13](docs/P13.md) · [Release archive](https://github.com/gamja-a11y/FieldLab/releases)
