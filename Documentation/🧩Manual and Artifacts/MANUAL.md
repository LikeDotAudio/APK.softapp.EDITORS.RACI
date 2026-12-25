# RACI Matrix Editor — user manual

← [Wiki home](../README.md)

This manual is in ASD-STE100 Simplified Technical English.

## Purpose

Use this app to say who is Responsible, Accountable, Consulted and Informed for each deliverable. The app marks each deliverable that has no Accountable owner.

## Before you start

- Use a current web browser.
- Serve the files from a web server. The browser does not load the modules from a `file:` address.

## Start the app

1. In the APK.audio OS, open the **Design** group.
2. Select **RACI Matrix Operational Editor**.

As an alternative, open `index.html` through your web server. The app then runs standalone.

Inside the CAD, **Save** puts the block in the drawing. Standalone, **Save** writes files to your computer.

## The screen

![RACI Matrix Editor](../%F0%9F%93%B8Shots/raci.png)

*Screenshot of `index.html` served standalone: no CAD and no message broker. The four roles and four deliverables are the starting matrix.*

| Area | Contents |
|---|---|
| Top bar | Matrix title, Open, Save & Return, close |
| Matrix card | Accountability status, role input, Add Role, Add Deliverable and the letter key |
| Matrix table | One row for each deliverable, one column for each role |
| Role table | Rename or delete a role |

## Operate the app

### Build the matrix

1. Type a role name, then select **+ Add Role**.
2. Select **+ Add Deliverable**.
3. Type the deliverable name in the table.
4. Select a cell to change the letter.
5. Give each deliverable one **A**.

### Change a role

1. Type the new name in the role table.
2. To delete a role, select the cross on its row.

### Save and open

1. Select **Save & Return**.
2. Select **Open** to read a `.json` or `.ifc` file.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The status shows a deliverable without an owner | No cell in the row is **A** | Set one cell to **A**. |
| A card says the file cannot be read | The file is not JSON, or is not a model of this app | Select a file that this app saved. |
| A new role name is refused | The name is empty or in use | Type a different name. |

## Limits

- The warning counts rows with no **A**. It does not count rows with two or more **A** cells.
- Use role names. Do not type the names of persons.
