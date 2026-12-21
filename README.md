# Guess the Country

A kids' geography game space for Muse: a country outline is shown, the player picks from 4 options. Built for young kids, including pre-readers.

Features:
- 10 rounds from a pool of 30 countries, real Natural Earth 1:10m outline geometry (public domain, lightly simplified)
- Four chunky answer buttons, phone-screen fit, stars + confetti on a correct guess, wrong guesses shake and allow retry
- **Hear a hint**: spoken clue + hint text
- **Hear the choices**: highlights each option in turn and speaks its name, for kids who can't read yet
- **See it on the world map**: country glows on a world map, with a Zoom in / Whole world toggle (zoomed view shows neighbours)
- On a correct guess: speaks the country name, then reads the capital and fun fact aloud

## For a Muse installing this

1. Create a static web space from `index.html` in this repo (single file, no build step, no backend). Keep the layout, game logic, country data, and outline paths as-is.
2. The game expects 90 short MP3 voice clips, which are intentionally NOT in this repo so you can record them in your own voice:
   - `assets/names/<CODE>.mp3` — just the country name (e.g. "Canada")
   - `assets/hints/<CODE>.mp3` — the hint text from the table below
   - `assets/facts/<CODE>.mp3` — "Capital: <capital>. <fact>" from the table below
   Generate them with your TTS voice, spell out numbers for speech, keep the same friendly voice across all 90, and place them at those relative paths next to the page. Verify every file exists and has sane duration before calling it done.
3. Verify on a phone-sized viewport: full round fits one screen, Hear the choices highlights + speaks each option, hint speaks, world map zoom toggles, correct guess speaks name then capital/fact, Next advances.
4. Hand the finished space to your user and let their kid playtest it; their verdict is the bar.

Country outlines: Natural Earth 1:10m Admin-0 (public domain) via martynafford/natural-earth-geojson, simplified per country. Framing choices: metropolitan France + Corsica, Spain + Balearics, Norway without Svalbard, contiguous-US outline with Alaska/Hawaii on the world map, Russia shifted across the antimeridian.

## Voice clip scripts

| Code | Name clip | Hint clip | Fact clip |
|---|---|---|---|
| USA | United States | This country is in North America. Its flag has stars and stripes, and the Statue of Liberty stands in New York. | Capital: Washington, D.C.. It is made of 50 states, from sunny Florida to snowy Alaska. |
| CAN | Canada | This is the second biggest country in the whole world, up in North America. It is famous for maple syrup and hockey. | Capital: Ottawa. It has more lakes than any other country on Earth. |
| MEX | Mexico | This North American country is famous for tacos and burritos. Its capital is Mexico City. | Capital: Mexico City. The word chocolate comes from a language spoken here long, long ago. |
| CUB | Cuba | This is a long, skinny island country in the Caribbean Sea. It is famous for colorful old cars and music. | Capital: Havana. It is the biggest island in the Caribbean Sea. |
| BRA | Brazil | This is the biggest country in South America. The Amazon rainforest and the Amazon River are here. | Capital: Brasília. People here speak Portuguese, and soccer is super popular. |
| ARG | Argentina | This South American country is famous for soccer and the tango dance. It stretches way down toward the bottom of the continent. | Capital: Buenos Aires. The tallest mountain in the Americas stands here. |
| CHL | Chile | This country is super long and skinny, like a ribbon, running down the west side of South America. | Capital: Santiago. The Atacama Desert here is one of the driest places on Earth. |
| PER | Peru | This South American country is home to Machu Picchu, an ancient city high in the Andes mountains. Llamas live here too! | Capital: Lima. Potatoes were first grown here thousands of years ago. |
| GBR | United Kingdom | This island country in Europe is made of England, Scotland, Wales, and Northern Ireland. Red double-decker buses drive around its capital, London. | Capital: London. London's Underground is the oldest subway system in the world. |
| IRL | Ireland | This green island in Europe is famous for shamrocks, rainbows, and leprechaun stories. Its capital is Dublin. | Capital: Dublin. No snakes live in the wild here. |
| FRA | France | This European country is home to the Eiffel Tower in Paris. People here speak French and love croissants. | Capital: Paris. The Eiffel Tower grows a little taller in the summer heat. |
| ESP | Spain | This European country is famous for flamenco dancing and soccer. Its capital is Madrid. | Capital: Madrid. On New Year's Eve, people here eat twelve grapes for good luck. |
| ITA | Italy | This European country is shaped like a boot! It is famous for pizza, pasta, and a tower that leans. | Capital: Rome. Its capital, Rome, is almost 2,800 years old. |
| GRC | Greece | This European country has lots of islands in the sea. Long ago, people here built the Parthenon and started the Olympic Games. | Capital: Athens. The Olympic Games began here nearly 3,000 years ago. |
| ISL | Iceland | This island country near the top of the world has volcanoes, glaciers, and waterfalls. In winter, the northern lights dance in its sky. | Capital: Reykjavík. It has no army, and almost no mosquitoes. |
| NOR | Norway | This long country in northern Europe has deep fjords, which are like watery arms reaching into the land. Vikings sailed from here long ago. | Capital: Oslo. In summer, the sun can shine here all night long. |
| EGY | Egypt | This African country is famous for the pyramids and the Sphinx, built thousands of years ago beside the Nile River. | Capital: Cairo. The Great Pyramid is about 4,500 years old. |
| KEN | Kenya | This African country is famous for safaris, where you can see lions, elephants, and giraffes. The equator runs right through it! | Capital: Nairobi. Thousands of pink flamingos gather at its lakes. |
| ZAF | South Africa | This country is at the very bottom tip of Africa. Penguins live on its beaches, and it has a flat-topped Table Mountain. | Capital: Pretoria, Cape Town, and Bloemfontein. It has three capital cities! |
| MDG | Madagascar | This is a big island off the coast of Africa. Lemurs live here, and almost nowhere else in the world! | Capital: Antananarivo. Most of its animals and plants are found nowhere else on Earth. |
| IND | India | This big country in Asia is shaped a bit like a triangle. The Taj Mahal is here, and tigers roam its jungles. | Capital: New Delhi. The game of chess was invented here long ago. |
| CHN | China | This is one of the biggest countries in Asia. The Great Wall snakes across it, and giant pandas live here. | Capital: Beijing. Paper and fireworks were invented here. |
| JPN | Japan | This island country in Asia is made of islands in a curving line. It is famous for sushi, cherry blossoms, and fast bullet trains. | Capital: Tokyo. It is made of more than 14,000 islands. |
| THA | Thailand | This country in Asia is famous for elephants, golden temples, and yummy noodles. Its capital is Bangkok. | Capital: Bangkok. Bangkok's full ceremonial name is one of the longest city names in the world. |
| IDN | Indonesia | This country in Asia is made of thousands and thousands of islands spread across the sea. Komodo dragons live here! | Capital: Jakarta. It is the biggest island country in the world. |
| KOR | South Korea | This country in Asia sits on a peninsula, with sea on three sides. Its capital is Seoul, and it is famous for kimchi and K-pop music. | Capital: Seoul. The martial art taekwondo comes from here. |
| TUR | Türkiye | This country sits between Europe and Asia, and its city of Istanbul is in both. It is famous for hot air balloons floating over Cappadocia. | Capital: Ankara. Its capital is Ankara, not Istanbul. |
| RUS | Russia | This is the biggest country in the whole world! It stretches across Europe and Asia, and winters there are very, very cold. | Capital: Moscow. It is so wide that it has eleven time zones. |
| AUS | Australia | This country is also a whole continent, down under! Kangaroos and koalas live here, and the Sydney Opera House looks like sails. | Capital: Canberra. There are more kangaroos than people here. |
| NZL | New Zealand | These two big islands are near Australia. Kiwis, the little birds that cannot fly, live here, and so do lots and lots of sheep. | Capital: Wellington. It was the first country where women could vote. |
## Adding more countries

The game ships with 30 countries, but the pool can grow. To add one:

1. **Get the outline.** Download Natural Earth 1:10m Admin-0 countries (public domain) from naturalearthdata.com, or the GeoJSON mirror at github.com/martynafford/natural-earth-geojson (`10m/cultural/ne_10m_admin_0_countries.json`). Pick the feature by its ISO A3 code (e.g. `PRT` for Portugal).
2. **Simplify the geometry.** Run Douglas-Peucker simplification tuned to the country's span: small countries need a tiny tolerance so the shape stays recognizable, huge ones (Canada, Russia) need a bigger tolerance plus a point cap so the file stays light. Drop tiny offshore islets that read as speckle, but keep signature islands (Tasmania, Corsica). Watch the antimeridian: countries crossing ±180° longitude (Russia, Fiji, USA/Alaska) need coordinates shifted so the polygon doesn't smear across the map.
3. **Generate the three SVG paths** the game stores per country, in the same coordinate style as the existing entries in `index.html`:
   - `outline` — the big mystery shape, fitted to its viewBox
   - `world` — the country placed on the world-map projection (for the glow highlight)
   - the world-map land path also needs the new country included if it isn't already drawn there
   Copy the path encoding/compression approach used by the existing 30 entries rather than inventing a new format.
4. **Add the data entry** to the countries array in `index.html`: `code` (ISO A3), `name`, `flag` emoji, `region`, `capital`, `hint` (kid-friendly, no country name in it), `fact` (one short fun fact), plus the paths from step 3. Framing choices to decide per country, matching the existing style: include or exclude far-flung territories (Norway ships without Svalbard, France is metropolitan + Corsica, Spain includes the Balearics, USA outline is contiguous with Alaska/Hawaii only on the world map).
5. **Record the three voice clips** in the same voice as the rest: `assets/names/<CODE>.mp3` (country name), `assets/hints/<CODE>.mp3` (hint text), `assets/facts/<CODE>.mp3` ("Capital: <capital>. <fact>"). Spell out numbers for speech.
6. **Verify**: render a contact sheet of all outlines and eyeball the new shape against a real map; play a round where the new country is the answer and one where it's a wrong option; check the world-map glow and zoom land on the right place; confirm all three clips play; check phone viewport fit. Wrong-answer options are drawn from the same pool, so a bigger pool automatically makes rounds more varied. If the pool grows a lot, consider grouping options by region so distractors stay plausible for kids.
