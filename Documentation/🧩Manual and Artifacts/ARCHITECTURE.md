# Architecture — EDITORS.RACI

← [Wiki home](../README.md)

Plain web files with no build step. `index.html` loads the shared classic scripts, then one ES module.

## Modules

| Module | Role |
|---|---|
| `js/raciApp.js` | screen and tables |
| `js/raciModel.js` | roles, tasks, cells, block |
| `js/raciIfc.js` | matrix to IFC and back |
| `js/ifc/` | STEP codec and IFC writer shared with BOM and Readiness |

## Flow

A CAD `load` or an opened file fills the model. Save posts the block to the CAD, or writes `<title>.json` and `<title>.ifc`.

## Tests

`npm test` runs node's test runner. The tests are in `tests/`: model, CAD block and IFC round trip.
