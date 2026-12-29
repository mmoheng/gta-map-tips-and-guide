# gta-map-tips-and-guide

Leonida completion guide: an unofficial GTA 6 companion app with an interactive map, missions, missables, a 100% tracker, cheat codes and trophies. It is a static web app that works offline, with no build step.

## Turn on the site

Settings > Pages > Deploy from a branch > `main`, `/ (root)` > Save. The site appears at https://mmoheng.github.io/gta-map-tips-and-guide/.

GitHub Free needs the repository to be public for Pages. The site itself is public either way.

## Install on iPhone or iPad

Open the site in Safari, then Share > Add to Home Screen. Progress is stored on each device. To move it, use Home > Backup, reset and sources.

## Updating

Edit `index.html`, then raise the cache name in `sw.js` (`leonida-v3`).

## Credits

Map data (`map.json`) comes from [Open GTA 6 Map](https://github.com/fbritoferreira/gta6) by fbritoferreira and contributors, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes: filtered to 43 categories, geometry simplified and re-encoded, screenshots left out. Snapshot of commit `79416f5`, December 27, 2026. Keep this credit when you reuse the file.

Not affiliated with Rockstar Games or Take-Two Interactive.
