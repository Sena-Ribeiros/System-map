# System Map

---


# Description

An interactive HTML map for documenting the full hardware and software architecture of a 2-photon mesoscope, or of any other microscope or lab system. Every component of the system - lasers, optics, detectors, electronics, software - is a node on an interactive network diagram. Clicking a node opens a detail panel where you can read and fill in technical specifications, cable connection to other nodes, light path connections, and link documents, and highlights every light path that passes through it. The map also holds the setup checklist / experimental workflow, and shows the system's issues log from GitHub Issues.

The code (`index.html`) and each system's data (`system-data.js`) are separate files, so every lab can keep its own system while still receiving code updates from this repository (see *Using it with GitHub*).

---


# Getting Started

**Files**

| File | What it is | Who changes it |
|------|------------|----------------|
| `index.html` | The map: all the code, no system data | This (main) repository only |
| `system-data.js` | One system's data: nodes, light paths, cables, documents, setup checklist, system name, GitHub repository for issues, and the history of its changes | The lab that owns the system (its fork) |
| `.github/ISSUE_TEMPLATE/system-issue.yml` | The form used to log issues on GitHub | This repository |

This main repository has **no `system-data.js`**, so `index.html` opens an empty map, ready to describe a new system.

**Opening a map:** put `index.html` and `system-data.js` in the same folder (e.g. download or clone the repository) and open `index.html` in a web browser (Chrome or Edge recommended, see *Saving*). No server or installation is needed. The page loads D3.js from a CDN, so the first opening on each computer needs internet access.

**Viewing another system:** click **Open** in the header and choose a data file (`.js` or `.txt`), e.g. one sent by another lab. Any copy of the map can show any system. See *Sending a system to another lab*.

**Starting a new system:** open `index.html` without a `system-data.js`, click **New system** in the header to name it, add nodes, then **Save data ↓** to create `system-data.js`.

---


# The network map

Nodes are laid out automatically using a force-directed simulation (D3.js). Connected nodes attract each other; unconnected nodes repel. The layout settles into a natural arrangement based on the actual connections in your system.

**Navigation**
- **Drag background** to pan
- **Scroll** to zoom in/out
- **+/− buttons** (bottom right) to zoom; **⊙** to reset
- **Drag a node** to reposition it manually - it snaps back into the simulation when released

**Visual elements**
- **Coloured squares**: nodes, colour-coded by category (see legend, bottom left)
- **White arrows**: light path - direction of light travel between components
- **Dashed lines**: cable connections between components


## Light path highlighting

Any node can be marked as a **path start**: open it, and in **Light Path** tick **Path start** and pick a colour. Use this for the main light sources (in the mesoscope, the four lasers), not for components that only happen to emit light (VR screens, IR eye light). Each path start defines one path in its colour. Clicking any node:

- highlights, for every path start whose light reaches that node, the route from the start to the node and onward from it (following the **Next in path** connections);
- dims every component that is not on those paths (cable neighbours of the selected node stay visible);
- shows a key (top left) listing the paths through the node. Click a source in the key to open it, or **⤢ Fit path** to zoom the map to the whole highlighted path.

Segments shared by several paths are drawn as parallel lines (up to 3 paths) or as an alternating colour stripe (4 or more). The same list appears in the node panel under **Light Path - Paths through this node**. Path starts and their colours are saved in the file and can be undone like any other change. Closing the panel clears the highlight.

To set this up for a new system: connect the light path with **Next in path**, then tick **Path start** on each main light source.


## Node categories and colours

| Colour | Category |
|--------|----------|
| 🔴 Orange-red | Light Sources |
| 🔵 Blue | Lenses, Mirrors, & Light Modulators |
| ⬜ White | Sample |
| 🟢 Green | Detectors |
| 🟠 Orange | Electronics, Signal Modulators, & Other |
| ⬜ Grey | Mechanical Components | 
| 🟣 Purple | Software |
| 🟡 Yellow | Other Systems - Experiment-specific |

Custom colours can be set per node using the colour picker in the Add/Edit Node section.


## Al components list

At the bottom of the legend (bottom-left of the map), there is a "All components" button. Clicking it opens a floating panel listing every node in the system map, grouped by category and sorted alphabetically within each group. Each node appears as a coloured chip matching its colour on the map. Clicking any chip closes the panel and opens that node's detail panel directly.

On the top of the list there is a search bar that fuzzy matches and presents the matching components.

This panel is useful when filling in the Components column of the issues log - you can see all valid node names at a glance and copy the exact label into the Google Sheet "components" column.

Click the X or anywhere outside the panel to close it.

---


# Working with nodes


## Opening a node
Click any node to open its detail panel on the right side. The panel shows the node's label and sublabel, all detail fields, cables, light path connections, linked documents, and Edit/Delete buttons at the bottom.


## Adding a node
Click **+ Add Node** in the bottom-left corner, bellow the legend. Fill in:
- **Label** (this also becomes the node's ID - keep it short, no spaces)
- **Sublabel** (shown below the label on the map)
- **Colour / category**
- **Fields** - tick the ones relevant to this component; untick the rest. All are unticked by default. You can also add custom fields.


## Editing a node
Open the node panel, scroll to the bottom, click **✎ Edit Node**. This reopens the same modal pre-filled with the current values. You can change the label, sublabel, colour, and field selection without losing any filled-in content.


## Deleting a node
Open the node panel, scroll to the bottom, click **✕ Delete Node**. A confirmation dialog appears. Deleting a node also removes it from all light path and cable connections elsewhere.


## Filling in system details


### Detail fields
Each node has a set of fields relevant to its component type (model number, wavelength, channel assignment, etc.). Click a node and type directly into the fields. Changes are held in memory until you save the document and download it as a new decimal version (v10.0 -> v10.1).


### Cables
The **Cable / Connection Map** table lists physical cable connections from this node to others. For each cable entry:
- **ID**: an optional label for the cable (e.g. `HDMI-01`)
- **Connected To**: type the **node label** of the other end (autocomplete will suggest matching nodes as you type)
- **Signal**: what signal the cable carries (e.g. `TTL sync`, `analog voltage`)
- **Connector**: connector type (e.g. `HDMI`, `SMA`, `USB-HDMI`)

Cables are bidirectional - a cable defined on one node automatically appears on the other node's panel (as well as its information).

Dashed lines appear on the map between nodes that share a cable connection, when a node is selected its cable connections are highlighted.


### Light path
The **Light Path** section shows which nodes light enters from and exits to.

- **Next in path**: nodes that receive light from this node. Click **+** to add, type to search. Click **✕** on a chip to remove.
- **Previous in path**: nodes that send light to this node. Same controls. Editing either direction automatically updates the other.

White arrows appear on the map following the light path.


### Documents & Links
Paste a URL (Google Drive, SharePoint, OneDrive) or a local file path. Give it a label. The entry appears as a clickable link in the panel. For local paths, the file opens directly in the browser if it's on the same machine - for sharing across computers, cloud links work better.

---


# Undo and Redo

**↶ Undo** and **↷ Redo** in the header (or **Ctrl+Z** and **Ctrl+Y**, **Cmd** on a Mac; Ctrl+Shift+Z also redoes) step back and forward through every change to the data: field text, cables, light path connections, path starts, documents, adding, editing, duplicating and deleting nodes, and saved checklist edits. Typing is grouped, so a burst of typing is undone in one step. Moving nodes around the layout is not recorded, and undoing never moves the layout.

While the cursor is inside a text field, Ctrl+Z is left to the browser's own text undo; use the header buttons to undo map changes from there. The undo steps last for the browser session only. The permanent record of changes is the *Change history*, below.

---


# Change history

Every **Save data** that changes the system adds an entry to the history inside `system-data.js`: the date and time, what changed (components, fields, cables, light path, documents, checklist), and optionally why and who. The record stays with the file wherever it goes.

Click **◷ History** in the header to:
- **Read the changes**, newest first, and search them by component, field, note or person
- **View** the system as it was after any save
- **View a day**: choose a date and click **View that day** to see the system as it was at the end of that day

While an earlier version is on screen, an orange bar shows which one it is. The map, the component panels, the checklist and the light paths all show that version, and nothing can be edited. **← Older** and **Newer →** step through the versions, keeping the same component open. **Back to current** returns to the present, including any unsaved edits.

**What to know**
- One save is one entry, dated when it was saved. Save after each real change to the system, so that the dates mean something.
- The record starts at the first version saved with v31.0 or later. For an older file, that is the version it held when it was opened.
- Moving nodes around the layout is not recorded. Issues are not part of the history: they show their current state from GitHub.
- **Removed information stays in the history.** A password that was saved once can still be read there after you delete it from the component. Never put private information in the map.
- Edit the system only through the map. If `system-data.js` is edited by hand, or two people's versions are merged by hand, earlier versions may be rebuilt incorrectly. Pull before editing.

---


# System Setup Checklist
 
The System Setup Checklist is a persistent, editable list of steps for setting up the mesoscope at the start of each session, and the step-by-step experimental workflow after it (levelling the window, imaging, visual stimulation, photostimulation, local Suite2p analysis, retinotopic mapping, NAS sync, and a troubleshooting checklist). In v29.0 it was rebuilt from the lab's *Mesoscope Experimental Workflow* document. It lives inside the map file itself and is designed to be worked through interactively: check off steps as you go, with the checked state resetting automatically each time you open the file so the list is always fresh for the next session.
 
Click **⏻ Setup** in the header to open the checklist.

 
## Structure
 
The checklist supports two types of entries:
 
**Top-level steps** - standalone steps that sit outside any section. Use these for things that are always required regardless of the experiment type (e.g. powering on the laser rack, launching ScanImage).
 
**Sections** - collapsible groups of steps for a specific subsystem or experiment type (e.g. *Visual stimulus experiment*, *Photostimulation*). Sections can be collapsed if that subsystem is not being used in a given session, keeping the list uncluttered. Sections can be marked to **start collapsed** (used for the optional and experiment-specific parts), and can have a short **note** shown in italics at the top (e.g. "Requires the Suite2p pipeline first"). Each section header shows how many of its steps are ticked (e.g. `3/5`). Steps not belonging to any particular subsystem should remain as top-level steps.

**Sub-steps** - any step can be indented under the step above it (e.g. the individual ScanImage settings under "In ScanImage:").
 
 
## Checking steps
 
Click the checkbox next to any step to mark it done. Checked steps are shown with a strikethrough. The checked state is **session-only** - it is never saved to the file and resets when you reload the page. **↺ Reset** unticks everything.

 
## Editing the checklist
 
Click **✎ Edit** in the top-right of the checklist window to enter edit mode. The entire list becomes editable at once:
 
- **Edit step text** - click into any step's text field and type
- **Add a step** - use the **+ Add Step** button at the bottom of the list, or the **+ Add** row at the bottom of any section
- **Delete a step** - click **✕** to the right of any step
- **Reorder steps** - use the **↑ / ↓** buttons to move a step up or down within its group
- **Make a sub-step** - click **⇥** to indent a step under the one above it; **⇤** turns it back into a normal step
- **Section note / start collapsed** - type into the italic line under the section name; tick **COLLAPSED** in the section header
- **Add a section** - click **+ Add Section** at the bottom of the list; give it a name by clicking into the section title
- **Edit a section name** - click directly into the section title text
- **Delete a section** - click **✕** on the section header; you will be asked to confirm if the section contains steps
- **Reorder sections** - use the **↑ / ↓** buttons on the section header
When you are done, click **Save Changes**. This commits the edits, marks the map as having unsaved changes, and returns to view mode. The updated checklist will be included in the next **Save data ↓**.
 
To discard your edits, click **✕** to close the window - changes made in edit mode that have not been saved are discarded.


## Tagging components
 
Within any step's text, type **#** followed by a component name to link that step to a node in the map. A dropdown appears as you type, fuzzy-matching node labels. Select a node from the dropdown (arrow keys + Enter, or click) to insert a coloured chip.
 
In view mode, chips are clickable - clicking one closes the checklist and opens that component's detail panel on the map.
 
If a tagged component is later deleted, its chip will be shown with a red highlight to indicate a broken reference. To fix it, go to edit mode, delete the broken chip text from the step, and re-tag the correct component with **#**.


## Live field values (e.g. software versions)

Type **$** followed by part of a component or field name to insert the **current value of a node's field** into a step (e.g. `$scanim` → *SCANIMAGE › Launcher version*). In the checklist it appears as a dashed chip showing the value as it is in the map right now, so details such as software versions are written in one place only: update the field in the node and every step that shows it is updated too. Clicking the chip opens the node.

The ScanImage steps use this: the SCANIMAGE node has a **Launcher version (selected at start-up)** field (currently `PS-SI2026`), and the ScanImage section note shows its **Model / Version** field. When ScanImage is updated, change those fields in the node and the checklist follows.

In edit mode these appear as `{{nodeId:fieldKey}}`; component tags appear as `[[nodeId|LABEL]]`.

---


# Issues Log Section

The Issues Log is a shared, lab-wide record of problems encountered with the system - hardware failures, alignment issues, software bugs, cross-talk problems, unexplained behaviour, and their solutions. It is designed to be searched and consulted when troubleshooting new problems.

Since v29.0 the issues log is the **GitHub Issues** of the repository that holds the map's code (it replaces the Google Sheet + Apps Script setup). Everyone in the lab reads and writes issues on GitHub, and the map fetches them through the GitHub API and links them to the components.

Each fork of the project has its own Issues tab. Each issue also names its **System**, and each map shows only the issues of its own system, so one fork (e.g. a lab's) can hold the maps and issues of several systems. Note that GitHub turns Issues off by default in a new fork (see step 1).


## Setting up

1. Make sure the repository's **Issues** are enabled (Settings → General → Features → Issues).
2. Add the issue form to the repository at `.github/ISSUE_TEMPLATE/system-issue.yml` (included with the map). It asks for **System**, **Components**, **Description** and **Resolution**, which is what the map reads.
3. Create a label called `band-aid` (Issues → Labels) for problems with a temporary workaround.
4. Tell the map which repository and system to use: open **⚠ Issues**, type `owner/repo` (or paste the repository's GitHub URL) and the system name (e.g. `Ranson 2P Holographic Mesoscope`), then click **↻ Update**. Both are saved into `system-data.js` with **Save data ↓**. Leave the system name empty to show every issue in the repository.

**Private repositories:** reading issues from a private repository needs a token. Click **⚿ Token** and paste a fine-grained personal access token with read-only access to that repository's Issues. The token is stored in that browser only and is never written into the saved HTML file. Without a token, GitHub allows 60 requests per hour per network, which is plenty for normal use (one request per 100 issues on each update).


## How an issue maps onto the map

| On GitHub | In the map |
|-----------|------------|
| Open issue | **Open** |
| Open issue with the `band-aid` label | **Band-Aid** |
| Closed issue (completed) | **Resolved** |
| Closed issue (not planned) | **Closed** |
| *Components* field of the form, and/or labels named `component: <NODE LABEL>` | Component chips, and the issue appears in those nodes' panels |
| *Description* and *Resolution* fields | Description and Resolution |
| Created / closed dates | Opened / Closed dates |
| *System* field of the form, or a label named `system: <name>` | Which map shows the issue (must match the map's system name, any capitalization) |
| Other labels | Coloured label chips |

Issues written without the form also work: the whole text becomes the description. Pull requests are ignored.


## Logging and editing issues

- **＋ New issue** (Issues view) opens GitHub's issue form with the **System** field already filled in.
- **＋ Report an issue with this component** (bottom of every node panel) opens the form with **System** and **Components** already filled in.
- **↗ Open / edit on GitHub** on each issue card opens it on GitHub to comment, edit, label or close it. Write the fix in the *Resolution* field (edit the issue) or as a comment before closing.


## Tagging components

List the affected components in the **Components** field, separated by commas, using the exact node labels - the "All components" panel (bottom left on the map view) is useful for copying them. Capitalization does not matter and approximate names are fuzzy-matched (fuzzy matches are shown with an orange glow in the Issues view, so you can tidy them). A name that cannot be matched still appears as a plain grey chip. It is fine to leave the field blank if the affected component is unknown or the issue is not component-specific.


## Using the Issues view

**Sorting** - open issues first, then Band-Aid, Resolved and Closed, each sorted by date (newest first).

**Searching and filtering** - the search bar filters across title, description, resolution, dates, status, author, components, labels and issue number (`#12`). The drop-down filters by status (e.g. *Open + Band-Aid*).

**Component chips** - clicking a chip closes the Issues view and opens that node's panel.

**Comments** - click **💬 Show comments** on a card to load the discussion from GitHub.

**Updating** - the map loads the issues once when it opens; click **↻ Update** to re-fetch. The status line says how many issues of other systems were hidden. The red dot on the **⚠ Issues** button shows that there are open or Band-Aid issues.


## Viewing issues from a node panel

Every node panel has a **Related Issues** section (above the Edit/Delete buttons) listing the issues that name the component, with status, number, title and date. Clicking an entry opens the Issues view and scrolls to that issue; the button below it reports a new issue for the component.

---


# Saving

Click **Save data ↓** in the header. This writes **`system-data.js`**, the only file that holds the system's data. `index.html` is never rewritten.

- **Chrome / Edge:** the first save in a session asks where to save: choose the existing `system-data.js` next to `index.html` and confirm replacing it. Later saves in the same session overwrite it directly.
- **Other browsers:** `system-data.js` is downloaded to your Downloads folder. Move it next to `index.html`, replacing the old one (check the browser did not rename it to `system-data (1).js`).

Each save increases the data **revision** shown in the header (`data rev 12`). The file is plain, pretty-printed text, so on GitHub every change shows up as a readable diff.

Before saving, a small window lists the changes that will be recorded in the *Change history*. You can add why they were made and your name (remembered in that browser), or just press **Enter**.

The saved data includes the nodes, the setup checklist, the system name, the GitHub repository for issues and the change history. It never includes a GitHub token, the undo steps or the ticked checklist steps.

If you close the browser tab with unsaved changes, the browser asks if you're sure you want to leave without saving.

**Standalone copy:** **Export → Standalone map** downloads one self-contained `.html` file with code and data together, to send to someone or keep offline. It is a snapshot; saving from it still writes a `system-data.js`.


## Sending a system to another lab

1. Click **Export → System data file**. This downloads `<system-name>_system_data.txt`, with the whole system and its history. It has the same contents as `system-data.js`, but as `.txt`, because some e-mail services (e.g. [Gmail](https://support.google.com/mail/answer/6590)) block `.js` attachments.
2. The other lab opens their own `index.html`, clicks **Open** and chooses the file. Nothing in their own system changes. Reloading the page brings their system back.

To make it the system that a folder or fork opens by default, rename the file to `system-data.js` and put it next to `index.html`.

A file opened with **Open** is only read as data, never run as code. A `system-data.js` placed next to `index.html` is run by the browser as a script, so for files from people you do not know, use **Open**.

---


# Using it with GitHub

The project is meant to live as **one main repository plus one fork per lab**:

- **Main repository** (e.g. `your-account/system-map`): the code (`index.html`), this README, the issue form. No `system-data.js`.
- **Each lab's fork** (e.g. `lab-organization/system-map`): the same files **plus its `system-data.js`**, and its own GitHub Issues.

Because the lab's fork only ever adds or changes `system-data.js`, and the main repository never contains that file, code updates merge without conflicts:

1. Improve the code in the main repository and commit `index.html` (and bump `VERSION`, see below).
2. In the lab's fork on GitHub, click **Sync fork → Update branch**. The fork gets the new `index.html` and keeps its own `system-data.js`.
3. Lab members pull the update (or download the files again) and open `index.html` as usual.

**Rules that keep syncing conflict-free**
- Never commit a `system-data.js` to the main repository.
- In a fork, change only `system-data.js` (through the map's **Save data**). Code improvements go to the main repository first, then reach the forks by syncing.
- If the data layout ever has to change, `index.html` upgrades older `system-data.js` files when it opens them (`migrateSystemData()`), so forks never need hand edits.

**Saving changes to the lab's fork:** after **Save data**, commit and push `system-data.js` (e.g. with GitHub Desktop), or upload it on GitHub (**Add file → Upload files**, same name, to replace it). Write in the commit message what you changed.

**Before making a fork public:** a fork of a public repository is always public, including its `system-data.js` and its full history. Keep passwords and other private information out of the map: anything committed once stays in the history even after it is deleted.

**Issues:** each fork has its own Issues tab, which GitHub turns off by default in new forks: enable it in the fork's **Settings → General → Features → Issues**, and set the fork as the map's repository in the Issues view (see *Issues Log Section*).

---


# Version control

There are two separate numbers, both shown in the header (`v31.0 · data rev 12`):

- **Code version** (`const VERSION` at the top of the script in `index.html`): changed by hand in the main repository whenever the code changes. Use `vMAJOR.MINOR`, e.g. `v31.1` for small fixes, `v32.0` for larger changes.
- **Data revision** (`revision` in `system-data.js`): increases automatically on every **Save data**.

Git keeps the full history of both files, so file names no longer carry version numbers: the files are always `index.html` and `system-data.js`. `system-data.js` also records which code version saved it (`savedWith`) and when (`savedAt`).

---


# Exporting all information as plain text and csv

Click Export in the header. A small dialog appears with five options:

- System Map only - downloads `<system-name>_knowledge_export.txt`, a plain-text file with all node details, light path connections, cables, and linked documents. Structured for use as a knowledge base with AI tools or for offline reference
- Issues Log only - downloads `<system-name>_issues_export.csv`, a CSV of all currently loaded GitHub issues (number, status, title, dates, components, labels, description, resolution, author, link). Requires the issues to have been loaded in the Issues view first
- Both - downloads both files in sequence (allow multiple downloads in the browser pop-up box)
- Standalone map - one self-contained `.html` file with code and data (see *Saving*)
- System data file - the system and its history as `.txt`, to send to another lab (see *Sending a system to another lab*)

For AI-assisted troubleshooting, use Both - paste or upload the .txt and .csv together to give the AI full context on both the system architecture and its issue history.

---


# Editing the code

Edit `index.html` in the **main repository** with any text editor (VS Code recommended), then let the forks sync. Key areas:

| What to change | Where |
|----------------|-------|
| Code version | `index.html`, top of the script: `const VERSION = ...` |
| Node categories / colours | `index.html`: `const COLOR_CATEGORIES = [...]` |
| Force simulation behaviour | `index.html`: `buildNetwork()` - the `d3.forceSimulation(...)` block |
| Field templates for Add Node modal | `index.html`: `const ALL_FIELD_TEMPLATES = [...]` |
| Issue form file name the map links to | `index.html`: `const ISSUE_TEMPLATE = ...` |
| Light path colour suggestions | `index.html`: `const PATH_PALETTE = [...]` |
| Upgrading old data files after a layout change | `index.html`: `DATA_FORMAT` and `migrateSystemData()` |
| Nodes, setup checklist, system name, issues repository | `system-data.js` (written by **Save data**; edit it in the map, not by hand) |


## Troubleshooting

**Nodes all pile up in the centre on load** - this happens if multiple nodes have the same starting coordinates. The circle-placement code at the start of `buildNetwork()` should prevent this; if it persists, check that no two nodes share the same `x`/`y` values in `system-data.js`.

**The map opens empty** - `system-data.js` is missing or not in the same folder as `index.html`, or it was saved under another name (e.g. `system-data (1).js` in Downloads). In the main repository an empty map is expected.

**Changes are gone after reopening** - the new `system-data.js` was saved somewhere else (e.g. Downloads) and not moved next to `index.html`.

**"Saved by a newer version" warning** - `system-data.js` was saved with a newer `index.html`. Sync the fork (or download the latest `index.html`) before editing.

**"This version cannot be rebuilt"** - the history in `system-data.js` was edited or cut. The current system is not affected. Older copies of the file are in the fork's git history on GitHub.

**Light path arrows point to the wrong node** - two nodes had the same starting position when the simulation initialised. The arrows are drawn correctly once the simulation spreads the nodes, but the first frame may show them pointing to the wrong place. This resolves itself within a second or two as the simulation runs.

**Autocomplete not appearing** - make sure you're typing in the **Connected To** column of the cable table, not a different field. The autocomplete is only active on that column.

**Issues do not load** - the status line under the Issues header gives the reason: *repository not found* (check `owner/repo`; a private repository needs a token), *rate limit reached* (wait up to an hour, or add a token), or a network error (the map needs internet access to reach api.github.com).

**A node is not highlighted when clicked** - no path start's light reaches it. Check its connections in **Light Path - Next / Previous in path**, and that the light source upstream has **Path start** ticked.

**An issue does not appear in the map** - its *System* does not match the map's system name (see the Issues view status line), or the map's repository is wrong.

---


# Author

João Sena Ribeiros 
joao.sena.ribeiros@uab.cat
joaodesenaribeiros@hotmail.com

## License

Copyright (c) 2026 João Sena Ribeiros

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
