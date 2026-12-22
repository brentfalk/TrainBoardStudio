# Train Board Studio

Design printable train route boards with a self-contained browser editor. Open [map-editor.html](map-editor.html) directly to start. It works offline without installation or third-party packages.

## Build a board

1. In **Elements**, enter a name and choose **Place** or press **Enter**, then click or tap where the city should go. Press **Esc** to cancel. Type `\n` for a line break, as in `New\nTown`. Drag the city dot to move it, or drag its label to reposition the text. To rename a city, select its dot, edit the name and click **Update**. Click a blank spot on the map or press **Esc** to clear the selection.
2. Select two cities to see **Connection 1** and **Connection 2**. Under **Lanes**, click **1**, **2**, or **3** in either section to create a grey connection and reveal its controls. Click **0** and confirm to remove that connection and all its lanes. Destination tickets are kept.
   - Each connection shares **Length**, **Curve**, and **Counter** across its lanes. Slide from 1 to 6 trains or enter a length up to 999. Drag a track to adjust the curve.
   - Move **Counter** from **0%** at one end of the track to **100%** at the other. Double-click the slider or enter **50%** to centre the number along the curve. Overlaps are allowed.
   - Each lane can have **Ferries** or a **Tunnel**. Setting one above zero turns the other off. Each light blue dash represents one required locomotive, up to 3 or the track length.
   - Tunnels have a pointed length counter. The usual draw of 3 needs no extra marks. For draws of 1, 2, 4, 5 or 6, each burgundy asterisk represents one card. Use the arrow beside **Ferries** or **Tunnel** to move the marks to the other end of the lane.
3. In **Tickets**, choose the blank **Add ticket** card at the end of the grid. Select two cities, adjust the suggested points if needed, and click **Create ticket**. Select an existing card to change its cities or points and click **Update**, or choose **Delete**. The **Create ticket** shortcut beside the city names in **Elements** uses the shortest route in trains (1 point if disconnected).
4. Use **Board** to choose Letter, 11 × 17, or A3 in portrait or landscape, adjust network spacing with **Scale** and element size with **Elements**, or upload an SVG background. Choose **Theme** to style the map, tickets, and scoreboard together. The theme supplies the paper colour on a plain board. On supported SVGs, **Apply theme to map** colours water, elevation and borders by default. Uncheck it to restore the original SVG colours. Other artwork and the colour beneath uploaded maps stay unchanged. Turn on **Show title** to display the board title. While **Board** is open, drag the title to move it or click it to edit the text in the sidebar. Drag elsewhere on the map to move uploaded artwork.

In **File → Project**, **Save** updates the named browser project. **Save as** lets you name another copy. **Open** lists browser projects you can open or delete. **New** starts an empty board. The status under the project name shows whether your edits match the named copy. The editor also remembers your working board between sessions.

Under **JSON backup**, use **Export** to download a portable copy and **Import** to reopen it. Both browser projects and JSON backups include uploaded backgrounds.

## Print and export

| Output | Tab | Controls |
| --- | --- | --- |
| Map | **File** | **Export SVG** downloads an editable vector map. **Print** uses the selected paper size and orientation. |
| Destination tickets | **Tickets** | **Print tickets** and **Export tickets** alternate fronts (odd pages) and matching backs (even pages). Print double-sided on Letter portrait at 100% and **flip on the long edge**. For fronts only, print odd pages single-sided. Cut up to eight 82.9 × 57.5 mm inserts per sheet using the front guides. Leave 3 mm of clear film per side for a finished 3.5 × 2.5 in card. |
| Scoreboard | **File** | **View scoreboard** opens the built-in preview. **Print** prints one Letter portrait sheet with five 45-train counters and five score lanes from 0 to 300. **Export** downloads a printable HTML copy. |

Print at **100% / actual size** with browser headers and footers off. Choose **Save as PDF** in the print dialog for a PDF copy.

## Repository files

- [map-editor.html](map-editor.html) contains the interface and all map, ticket, and scoreboard generators.
- [MAP-GENERATION.md](MAP-GENERATION.md) explains how to generate theme-compatible SVG backgrounds and includes a working example.
- [serve-editor.mjs](serve-editor.mjs) is an optional local preview server. Run `node serve-editor.mjs` and open `http://127.0.0.1:8787`.
