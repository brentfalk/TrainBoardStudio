# Train Board Studio

Design printable train route boards with a self-contained browser editor. Open [map-editor.html](map-editor.html) directly to start. It works offline without installation or third-party packages.

## Build a board

1. In **Elements**, enter a name and choose **Place** or press **Enter**, then click or tap where the city should go. Press **Esc** to cancel. Type `\n` for a line break, as in `New\nTown`. Drag the city dot to move it, or drag its label to reposition the text. To rename a city, select its dot, edit the name and click **Update**. Click a blank spot on the map or press **Esc** to clear the selection.
2. Select two cities to see **Connection 1** and **Connection 2**. Under **Lanes**, click **1**, **2**, or **3** in either section to create a grey connection and reveal its controls. Click **0** and confirm to remove that connection and all its lanes. Destination tickets are kept.
   - Each connection has its own **Length** and **Curve**, shared by its lanes. Slide from 1 to 6 trains or enter a length up to 999. Drag a track to adjust the curve.
   - Select a lane on the map or in the sidebar to edit its color, **Water**, and **Tunnel**. Water requires up to 3 locomotives, capped at the track length. Each blue capsule represents one locomotive. Drag a capsule to move the group. Tunnel sets the number of cards to draw, up to 6. Both requirements start at 0 (off).
3. In **Tickets**, choose the blank **Add ticket** card at the end of the grid. Select two cities, adjust the suggested points if needed, and click **Create ticket**. Select an existing card to change its cities or points and click **Update**, or choose **Delete**. The **Create ticket** shortcut beside the city names in **Elements** uses the shortest route in trains (1 point if disconnected).
4. Use **Board** to choose Letter, 11 × 17, or A3 in portrait or landscape, adjust network spacing with **Scale** and element size with **Elements**, or upload an SVG background. New boards use ivory paper. Toggle **Show title**, **Decorative border**, and **Compass rose** independently. Drag the compass or the uploaded artwork on the map while **Board** is open.

In **File → Project**, **Save** updates the named browser project. **Save as** lets you name another copy. **Open** lists browser projects you can open or delete. **New** starts an empty board. The status under the project name shows whether your edits match the named copy. The editor also remembers your working board between sessions.

Under **JSON backup**, use **Export** to download a portable copy and **Import** to reopen it. Both browser projects and JSON backups include uploaded backgrounds.

## Print and export

| Output | Tab | Controls |
| --- | --- | --- |
| Map | **File** | **Export SVG** downloads an editable vector map. **Print** uses the selected paper size and orientation. |
| Destination tickets | **Tickets** | **Export tickets** downloads a printable HTML file. **Print tickets** fits eight 82.9 × 57.5 mm inserts on each Letter portrait sheet. Leave 3 mm of clear film on each side for a finished 3.5 × 2.5 in card. |
| Scoreboard | **File** | **View scoreboard** opens the built-in preview. **Print** prints one Letter portrait sheet with five 45-train counters and five score lanes from 0 to 300. **Export** downloads a printable HTML copy. |

Print at **100% / actual size** with browser headers and footers off. Choose **Save as PDF** in the print dialog for a PDF copy.

## Repository files

- [map-editor.html](map-editor.html) contains the interface and all map, ticket, and scoreboard generators.
- [serve-editor.mjs](serve-editor.mjs) is an optional local preview server. Run `node serve-editor.mjs` and open `http://127.0.0.1:8787`.
