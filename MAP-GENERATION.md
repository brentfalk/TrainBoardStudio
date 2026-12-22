# Generating SVG backgrounds for Train Board Studio

Create one self-contained SVG per region, such as `north-america.svg`. Use the same file for every theme. Train Board Studio recognises geography by **case-sensitive SVG IDs**, so the original colours are yours to choose.

Use [north-america.svg](north-america.svg) as a landscape reference, [nordic.svg](nordic.svg) for portrait, and [canada.svg](canada.svg) for a highlighted region with neighbouring land.

## Build the geography

1. **Choose the extent and page.** Decide which places need room for stations and labels. Leave space around the outermost cities. At 100% zoom the editor centres the map and scales it uniformly to cover the page, cropping excess width or height. Match the `viewBox` proportions to the intended paper. For landscape, use `1100 × 850` for Letter, `1700 × 1100` for 11 × 17, or `1680 × 1188` for A3. Swap the dimensions for portrait.
2. **Gather and align the layers.** The repository examples use [Natural Earth](https://www.naturalearthdata.com/downloads/) for geography and [NOAA ETOPO](https://www.ncei.noaa.gov/products/etopo-global-relief-model) for elevation. Use one projection, crop and rotation for all layers. Record the sources, extent, projection, rotation and elevation thresholds in the source SVG's `<metadata>`.
3. **Simplify for print.** Keep distinctive coastlines, islands, major lakes and rivers. Simplify dense paths at the intended print scale. Preserve shared borders and polygon holes. Omit cities, labels, tracks, titles and legends so the editor can place the game elements.
4. **Draw from back to front.** Start with water, then land and elevation. Draw coastlines, regional borders, international borders, rivers and lakes on top. Clip elevation to the land outline. Use a separate land clip for rivers where needed.
5. **Choose local elevation thresholds.** Start with a lowland fill. Add four progressively higher bands as a starting point, adjusting for local relief. Draw each higher band over the previous one. The editor sorts thresholds numerically and interpolates shades for additional levels.

## Layer names

Use unique `id` attributes on groups or paths. Inkscape layer labels alone do not trigger theming. Keep IDs intact when optimising the SVG.

| Layer ID | Geometry and paint |
| --- | --- |
| `oceans` | A water rectangle covering the viewBox, behind all land. |
| `land` | Land polygons, including neighbouring regions that have no elevation shading. |
| `elevation` | A group with a base fill covering the lowlands, clipped to land. |
| `elevation-250m` | A filled path or group for terrain above 250 metres. Replace `250` with each whole-metre threshold. |
| `coastlines` | Shoreline strokes with `fill="none"`. |
| `provinces`, `regional-boundaries` or `state-province-boundaries` | Regional border strokes. Choose one ID for the group. |
| `boundaries` | International border strokes. A dashed line helps distinguish them. |
| `rivers` | Waterway strokes with `fill="none"`. Use child groups for different widths. |
| `lakes` | Lake polygons with water fill and shoreline stroke. |

**Apply theme to map** appears when the uploaded SVG meets either condition.

- **Coastal maps** include `oceans` and at least one of `land` or `elevation`.
- **Inland maps** include `elevation`, at least one numbered elevation band, `rivers` and `lakes`. An ocean layer is optional.

For new maps, use `elevation-250m`. The importer also recognises the older `elevation-above-250m` spelling.

## SVG requirements

- Use UTF-8, the SVG namespace and a numeric `viewBox` with positive width and height. Keep the file at or below 2,000,000 bytes and 20,000 nodes. Keep individual path data below 1,500,000 characters.
- Use basic shapes and paths inside `<g>` groups. Set solid `fill` and `stroke` attributes explicitly on the group or shape. The theme replaces existing paint, preserving `none`, `transparent` and gradient references. Stroke widths, opacity and dash patterns remain yours to set.
- Put local clip paths in `<defs>` and reference them with `clip-path="url(#land-mask)"`. Use `clip-rule="evenodd"` for holes in clip paths and `fill-rule="evenodd"` for holes in filled paths.
- Expand symbols and `<use>` references into paths. Avoid raster images, external files, stylesheets, scripts, filters, masks, document type declarations and entities. The importer strips unsupported content or rejects the file.

## Working example

Save this illustrative coastline as `sample.svg` to test the importer. Substitute your own projected geometry when generating a real map.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 340">
  <title>Sample coast</title>
  <defs>
    <clipPath id="land-mask">
      <path d="M0 0H320L280 80L360 180L290 235L330 340H0Z"/>
    </clipPath>
  </defs>
  <g id="oceans">
    <rect width="440" height="340" fill="#bedfe9"/>
  </g>
  <g id="elevation" clip-path="url(#land-mask)">
    <rect width="440" height="340" fill="#eff0d6"/>
    <path id="elevation-250m" fill="#c9dfab" d="M0 0H210L145 100L200 245L135 340H0Z"/>
    <path id="elevation-800m" fill="#93bc82" d="M0 0H80L115 90L50 210L90 340H0Z"/>
  </g>
  <path id="coastlines" d="M320 0L280 80L360 180L290 235L330 340"
        fill="none" stroke="#688c95" stroke-width=".7"/>
  <path id="rivers" d="M75 147Q135 105 185 160T317 214"
        fill="none" stroke="#5994aa" stroke-width="1.2"/>
  <ellipse id="lakes" cx="185" cy="160" rx="22" ry="11"
           fill="#bedfe9" stroke="#688c95" stroke-width=".6"/>
</svg>
```

## Check the result

1. Open [map-editor.html](map-editor.html) and use **Board → Upload** on a board without artwork. Set **Opacity** to 100% for inspection.
2. Confirm **Apply theme to map** appears and is checked. Switch between **Azure** and **Western**. Check that water, elevation and borders change colour. Uncheck it to compare with the source artwork.
3. Check the intended print orientation, coastlines, clipping and contrast at normal playing opacity. Try placing a city and a track over both light and dark terrain.
4. Export the board as SVG and inspect the result. Save and reopen a project to verify the artwork and placement. Keep the source SVG separately. Projects embed a copy, so changing the source file on disk does not update existing boards.
