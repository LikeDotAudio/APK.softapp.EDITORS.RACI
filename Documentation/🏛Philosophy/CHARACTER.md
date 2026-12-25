# Character — EDITORS.RACI

← [Wiki home](../README.md)

A project tool that is careful about identity and about people. A renamed role stays the same role.

## What it cares about

- Stable ids, so that a rename keeps the IFC GlobalId.
- No personal data in what is written.
- Byte-identical output for identical input.

## Its voice

- "names and e-mail addresses are personal data: a role is a role, never a person, in what is written." ([`js/raciIfc.js:21`](../../js/raciIfc.js#L21))
- "the id (and so the GlobalId) stays" ([`js/raciModel.js:108`](../../js/raciModel.js#L108))
- "Nothing is a clock: FILE_NAME carries 1970-01-01T00:00:00 as DATABASE.server.BIM does, and every" ([`js/ifc/ifcOut.mjs:12`](../../js/ifc/ifcOut.mjs#L12))
- "no R/A/C/I, so they are USERDEFINED by necessity" ([`js/raciIfc.js:16`](../../js/raciIfc.js#L16))

## Odd choices and scars

- Roles are names on screen but carry ids in the block, added on load for old blocks ([`js/raciModel.js:34`](../../js/raciModel.js#L34)).
- `IfcRoleEnum` has no R, A, C or I, so the four letters are user-defined roles ([`js/raciIfc.js:15`](../../js/raciIfc.js#L15)).
- The same `ifcOut.mjs` sits in three editors: BOM, Readiness and RACI ([`js/ifc/ifcOut.mjs:4`](../../js/ifc/ifcOut.mjs#L4)).
