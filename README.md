# florariuM

*built for someone special*

A procedural 3D botanical atlas and a digital garden for creating something personal. Explore 87 representative flower models across eight groups.

## Play

- **Explore:** search the catalog, rotate, zoom, and change the lighting.
- **Bouquet:** choose up to seven flowers, recolor petals, adjust stems, size, rotation and position, and choose paper and ribbon. Drag rows to reorder. Send the finished arrangement as a gift.
- **Grow:** scroll or move the growth slider, water your flower, and tap it to sway. Blooming is a playful geometry deformation, not a biological growth simulation.
- **Dedicate:** choose a flower, add a recipient, sender and message, and create a link that reveals the message when the recipient blooms the flower.
- **Discover:** flower symbolism, birth flowers, a playful personality quiz, and mathematically generated customizable flowers that can also be gifted.
- **Garden:** plant up to seven flowers, save locally, and share a copy that a friend can add to and send back. No real-time synchronization.
- **Atmosphere:** sunlight, sunset, moonlight, wind, optional original synthesized music, PNG photography and a six-second animated wallpaper video where supported.

## Run

Open `index.html` in a modern browser, or serve it over HTTPS with GitHub Pages. No build step, account or external dependencies. For public gift links, enable GitHub Pages from `main` and `/ (root)` or host the page elsewhere.

## Sharing and privacy

Gift and garden data are serialized in the URL fragment; links are not encrypted, so anyone with the link can decode the message. Do not include sensitive information. Shared gardens are turn-based copies, not a synchronized multi-user database. Local gardens are stored in browser local storage.

## Notes

WebGL with a Canvas fallback. The 87 botanical models are procedural approximations, not scientifically certified replicas. Hardware rendering, full browser interaction and media export require browser-level testing. Flower symbolism varies across cultures; the birth-flower guide follows common Western conventions (see [Farmers’ Almanac](https://www.farmersalmanac.com/birth-month-flowers-how-to-plant-a-family-garden)). Video export depends on MediaRecorder and canvas capture support.
