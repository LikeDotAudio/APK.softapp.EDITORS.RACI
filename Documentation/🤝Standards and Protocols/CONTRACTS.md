# Contracts — EDITORS.RACI

← [Wiki home](../README.md)

Each row names the code that keeps the contract. Line numbers are correct for the commit that wrote this page.

## Block format

`{type: "raci_matrix", schema: "apk.raci/2", id, matrixTitle, createdOn, roles, roleInfo: {name: {id, ifcRole}}, tasks: [{id, task, raci: {role: "R"|"A"|"C"|"I"|"-"}}]}` ([`js/raciModel.js:153`](../../js/raciModel.js#L153)). The cell cycle is `-`, `R`, `A`, `C`, `I` ([`js/raciModel.js:12`](../../js/raciModel.js#L12)).

## IFC twin

`IfcWorkSchedule` with Identification `apk.raci/2`, one `IfcTask` for each deliverable, one `IfcActor` for each role, and `IfcRelAssignsToActor` for each letter ([`js/raciIfc.js:50`](../../js/raciIfc.js#L50), [`js/raciIfc.js:89`](../../js/raciIfc.js#L89)). The file name date is fixed at 1970-01-01, so the same input gives the same bytes ([`js/ifc/ifcOut.mjs:27`](../../js/ifc/ifcOut.mjs#L27)).

## Role words

A role name maps to an `IfcRoleEnum` word, else `USERDEFINED` ([`js/raciIfc.js:43`](../../js/raciIfc.js#L43)).

## CAD block bridge: `cad.like.audio/host@1`

The app sends and receives window messages with the CAD that frames it. The block type is `raci_matrix`.

| Direction | `type` | Fields | Kept by |
|---|---|---|---|
| to CAD | `editorReady` | `editor`, `blockType` | [`vendor/apk-softapp/apk-softapp.js:277`](../../vendor/apk-softapp/apk-softapp.js#L277) |
| to CAD | `blockChanged` | `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:281`](../../vendor/apk-softapp/apk-softapp.js#L281) |
| to CAD | `blockSave` | `editor`, `blockType`, `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:289`](../../vendor/apk-softapp/apk-softapp.js#L289) |
| to CAD | `editorClose` | `editor` | [`vendor/apk-softapp/apk-softapp.js:294`](../../vendor/apk-softapp/apk-softapp.js#L294) |
| from CAD | `load` | `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:257`](../../vendor/apk-softapp/apk-softapp.js#L257) |
| from CAD | `request` | none | [`vendor/apk-softapp/apk-softapp.js:262`](../../vendor/apk-softapp/apk-softapp.js#L262) |

The app takes a message only from `window.parent` at its own origin, with the same protocol string ([`vendor/apk-softapp/apk-softapp.js:254`](../../vendor/apk-softapp/apk-softapp.js#L254)). It never posts to `*`.

## Problem reports on the bus

A problem card also publishes a retained record on `APK.audio/System/Problems/{source}/{key}` and a log line on `APK.audio/System/Log/{source}/{level}` ([`vendor/apk-softapp/apk-softapp.js:1153`](../../vendor/apk-softapp/apk-softapp.js#L1153)). Without a broker the app sends nothing.

## Loaded scripts and shared contracts

| File | Origin |
|---|---|
| `/FrontEnd/shared/apk-bus.js` | the site root; not part of this repository |
| `vendor/apk-contracts/` | generated from the APK.audio `contracts/` tree |
| `vendor/apk-softapp/` | generated from `shared/apk-softapp/` ([`vendor/apk-softapp/apk-softapp.js:3`](../../vendor/apk-softapp/apk-softapp.js#L3)) |

## The app description

`APKSoftapp.describe()` declares the inputs, outputs and controls, and the **?** panel shows them ([`js/raciApp.js:31`](../../js/raciApp.js#L31)). The package script `npm test` runs the node test files.

## OS registration

`display.json` gives the name, icon and menu group to the OS ([`display.json:2`](../../display.json#L2)).

## External standards

| Standard | Use here |
|---|---|
| ISO 16739-1:2024 (IFC4X3_ADD2) | the `.ifc` twin of the saved model |
| RACI responsibility matrix | the four letters |
