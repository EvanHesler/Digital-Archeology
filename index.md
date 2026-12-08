---
title: Home
permalink: /
---

<style>
:root {
  --bg: #f3f5f2;
  --surface: #ffffff;
  --ink: #1e2a24;
  --muted: #56655d;
  --accent: #2f5d46;
  --line: #cfd8d2;
  --note: #e6efe9;
  --serif: Georgia, "Times New Roman", serif;
  --sans: system-ui, -apple-system, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  color-scheme: light;
}
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --bg: #141a17;
    --surface: #1c2420;
    --ink: #e6ece8;
    --muted: #9fb0a6;
    --accent: #7fc6a0;
    --line: #2f3b35;
    --note: #22302a;
    color-scheme: dark;
  }
}
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  background: var(--bg);
  color: var(--ink);
  font-family: var(--serif);
  font-size: 1.08rem;
  line-height: 1.7;
}
.site-header {
  border-bottom: 3px solid var(--accent);
  background: var(--surface);
}
.wrap {
  max-width: 46rem;
  margin: 0 auto;
  padding: 0 1.25rem;
}
.site-header .wrap { padding-top: 3rem; padding-bottom: 2rem; }
h1 {
  font-size: clamp(1.9rem, 5vw, 2.8rem);
  line-height: 1.15;
  margin: 0 0 .75rem;
  letter-spacing: -.01em;
}
.byline {
  font-family: var(--sans);
  font-size: .95rem;
  color: var(--muted);
  margin: 0;
}
nav {
  font-family: var(--sans);
  font-size: .9rem;
  background: var(--surface);
  border-bottom: 1px solid var(--line);
}
nav .wrap {
  display: flex;
  flex-wrap: wrap;
  gap: .4rem 1.25rem;
  padding-top: .7rem;
  padding-bottom: .7rem;
}
nav a { color: var(--accent); text-decoration: none; }
nav a:hover, nav a:focus-visible { text-decoration: underline; }
main { max-width: 46rem; margin: 0 auto; padding: 0 1.25rem 4rem; }
h2 {
  font-size: 1.5rem;
  margin: 2.5rem 0 .75rem;
  padding-left: .8rem;
  border-left: 4px solid var(--accent);
  line-height: 1.25;
}
h3 {
  font-family: var(--sans);
  font-size: 1.02rem;
  margin: 1.6rem 0 .3rem;
  color: var(--accent);
}
p { margin: 0 0 1rem; }
ul { padding-left: 1.2rem; margin: 0 0 1rem; }
li { margin-bottom: .4rem; }
.fill {
  background: var(--note);
  border-radius: 3px;
  padding: 0 .3rem;
  font-family: var(--sans);
  font-size: .92em;
}
.callout {
  background: var(--note);
  border-left: 4px solid var(--accent);
  padding: .9rem 1.1rem;
  margin: 1.2rem 0;
  font-size: 1rem;
}
.scroll { overflow-x: auto; }
table {
  width: 100%;
  border-collapse: collapse;
  font-family: var(--sans);
  font-size: .92rem;
  margin: 1rem 0 1.5rem;
}
th, td {
  text-align: left;
  vertical-align: top;
  padding: .55rem .6rem;
  border-bottom: 1px solid var(--line);
}
th { background: var(--note); }
.map-section {
  max-width: 62rem;
  margin: 0 auto;
  padding: 0 1.25rem;
}
.map-grid {
  display: grid;
  gap: 1.5rem;
  grid-template-columns: 1fr;
}
figure { margin: 1.2rem 0; }
figure img {
  display: block;
  max-width: 100%;
  height: auto;
  border: 1px solid var(--line);
  background: var(--surface);
}
figcaption {
  font-family: var(--sans);
  font-size: .9rem;
  color: var(--muted);
  margin-top: .5rem;
}
footer {
  font-family: var(--sans);
  font-size: .85rem;
  color: var(--muted);
  border-top: 1px solid var(--line);
  padding: 1.5rem 0;
  text-align: center;
}
:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
@media (min-width: 60rem) {
  .map-grid { grid-template-columns: 2.2fr 1fr; align-items: start; }
}
@media print { nav { display: none; } }
</style>

<header class="site-header">
  <div class="wrap">
    <h1>Wear and Tear in a Public Park: Human Preference vs. Intended Use at Vincent Massey Park</h1>
    <p class="byline">Evan Hesler · CLCV 3000 · December 2026</p>
  </div>
</header>

<nav aria-label="Main navigation">
  <div class="wrap">
    <a href="{{ '/' | relative_url }}">Home</a>
    <a href="{{ '/paradata.html' | relative_url }}">Paradata</a>
    <a href="{{ '/dataset.html' | relative_url }}">Dataset</a>
    <a href="{{ '/exercises.html' | relative_url }}">Exercises</a>
  </div>
</nav>

<main>

## Research question

Public spaces are designed with an intended use in mind: where people should walk, sit, gather and leave their things. The people who actually use them do not always follow the design. This project asks how human preference differs from intended use at Vincent Massey Park in Ottawa, and whether the physical evidence people leave behind (litter, cleared areas, desire paths, and other signs of human interaction) shows which parts of the park are used in which ways.

I aimed to treat the park as an archaeologist would treat a site: I record what is physically observable first and not actively in use, and only then interpret what that evidence says about the usage of the area. The wider aim is a classification of which areas of the park suit which kinds of events or use, based on how it is currently used.

## Data and methods

### Site and zones

Fieldwork took place at Vincent Massey Park during October in the fall season. Using the published park map as a spatial reference, I divided the picnic areas into numbered zones (Zones 1 to 5). The map gave me a consistent way to organise observations by location and to present the results visually.

### What was recorded

- Trail paths and desire paths (unofficial routes worn into the grass), including leaf-covered paths and grass damage
- Items around picnic tables: debris on and around them, structural damage
- Signs of use such as smoke remains, tire tracks, and moved or relocated objects
- Kickable rocks, added after an early open "description" field showed they appeared in only one area

About 15 photographs were taken as field data. They are not in the project repository because they were collected only to support recording and are not part of the analysis.

### Dataset and mapping

Observations were organised into a structured dataset with a flexible "feature" variable, so that evidence beyond picnic tables (general paths, desire paths, undeclared grass between areas) could be recorded. My first approach was to store x and y coordinates in the dataset and plot them with a script. That proved difficult and was abandoned. Instead I placed points directly in the university's ArcGIS tools (ArcGIS Field Maps and ArcGIS Pro). The map layers include the zone sections, expected high-leaf areas, tables with clear signs of use, rock locations, litter points with descriptions, and the path network.

### Comparing expected and actual

To separate natural processes from human ones, I mapped where leaf and pine-needle cover would be expected, then overlaid the tables that actually showed signs of use. Tables near the forest edge, for example, held fewer pine needles than the ground beside them even though the needles fell evenly, which points to people clearing or using those tables.

<div class="callout"><strong>Note on statistics.</strong> Once the points were plotted, the correlations between zones and evidence types were already visually obvious. That made me question whether a t-test or chi-square test would add anything, so the analysis here is spatial and descriptive.</div>

## Observations by zone

<div class="scroll">
<table>
  <thead>
    <tr><th>Zone</th><th>Who was there</th><th>Physical evidence</th></tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">1</th>
      <td>Mostly people travelling through (cyclists, walkers). No sign of staying for long.</td>
      <td>Some debris on tables, moss on tables further from the path, and no litter. One table missing half a plank. Four kickable rocks, found in no other zone. The only desire path connects straight to the main path and is short, like a first step. Grass in good condition.</td>
    </tr>
    <tr>
      <th scope="row">2</th>
      <td>People staying in the area, with fires lit.</td>
      <td>Evidence of fires. Grass in good condition. <span class="fill">Add any further Zone 2 detail from your notes</span></td>
    </tr>
    <tr>
      <th scope="row">3</th>
      <td>People staying, with fires lit. Significantly more families.</td>
      <td>Evidence of fires. The path between Zones 3 and 4 had the most damaged grass of the park.</td>
    </tr>
    <tr>
      <th scope="row">4</th>
      <td>Large parties.</td>
      <td>Clear litter left behind. Debris on 19 of 23 tables in the upper-left half, closer to the edges. Smoke remains and debris on inner tables while outer tables were clear. Tire tracks along the main path. Cracks in picnic table bases. Long stretches of tables beside the path and edge. The only zone without the equal spacing seen elsewhere. Much more ground damage, with bare earth.</td>
    </tr>
    <tr>
      <th scope="row">5</th>
      <td>Geese were more active here.</td>
      <td>Cracks in picnic table bases. Many desire paths, especially from Zone 4, including one from the main path by the washroom out to Zone 5.</td>
    </tr>
  </tbody>
</table>
</div>

</main>

<section class="map-section" id="map">
  <h2>Map of evidence</h2>
  <p>The map shows the zones and each recorded point. Use the legend to read the symbols. <span class="fill">Add 2 to 3 sentences here describing what the viewer should notice on the map.</span></p>
  <div class="map-grid">
    <figure>
      <img src="{{ '/map.jpg' | relative_url }}" alt="Map of Vincent Massey Park showing zones and recorded evidence points">
      <figcaption>Figure 1. Zones and evidence points at Vincent Massey Park. <span class="fill">Add source / date</span></figcaption>
    </figure>
    <figure>
      <img src="{{ '/legend.png' | relative_url }}" alt="Legend explaining the map symbols">
      <figcaption>Figure 2. Map legend.</figcaption>
    </figure>
  </div>
</section>

<main>

## Process reflection

### Success: the park map as a spatial reference

Building on an existing map let me divide the park into comparable sections instead of treating it as one space. It organised observations by area, supported early dataset design, and gave me a way to communicate patterns in debris, desire paths and park use in relation to the physical layout.

### Success: a classification system for physical evidence

Defining categories such as debris around tables, litter type, desire paths and wear helped me separate what I could observe from what I interpreted. Organising these into a dataset made comparison between zones possible. An early open description field also led to two useful categories: used tables and kickable rocks. The challenge was deciding which characteristics were relevant and how to categorise them consistently.

### Challenge: scripts and plotting that went unused

The x/y coordinate fields and the mapping script I wrote added complexity without improving the result, because the GIS already provided point placement and direct plotting worked best. The lesson is that digital tools do not automatically improve archaeological documentation: a tool should be chosen for how well it represents the evidence, not for how technical it is.

### Challenge: scoping the dataset

The park has a large grid of near-identical picnic tables, but the tables matter only for the debris and activity around them. Recording every feature would have buried useful context, while recording too little would have removed it. This fits the course reading on big and small data and the importance of context over quantity. It was also a practical limit, since my mapping method could not be precise enough for every table. These choices shape which human activity becomes visible in the data.

## Conclusion

Each interpretation below is tied to the evidence and method described above. The zones differ clearly in how they are used compared with how they were designed.

### Zone 1: a transit and rest-stop area

People here were mostly moving through. The evidence supports that: little litter, no fire remains, grass in good condition, and a single short desire path that begins at the main path. The kickable rocks, found nowhere else, fit a rest stop where a child leaves behind a rock they were kicking. Moss on tables far from the path shows that those tables are used less than the ones beside it.

### Zone 2: a stay-and-gather area

Observers recorded people staying and fires lit, and the grass remained in good condition. This suggests moderate, sustained use without the heavy wear seen in Zone 4. <span class="fill">Strengthen with any additional Zone 2 evidence.</span>

### Zone 3: a family-oriented gathering area

The higher number of families, together with lit fires and people staying, supports use as a social, longer-stay picnic area. The badly worn grass on the path between Zones 3 and 4 shows that people prefer to move between these zones directly, regardless of the designated routes.

### Zone 4: the most heavily used area, and the most worn

Large parties, litter, debris on 19 of 23 tables in one section, smoke remains on inner tables, tire tracks and bare ground all point to intensive group use. The inner tables carry the debris while the outer ones are clear, so use is concentrated at the centre. The cracked table bases and the uneven layout (the only zone without equal spacing) suggest the area takes more load than it was set out for.

### Zone 5: an overflow and edge area

The many desire paths from Zone 4, including the one from the washroom, and the cracked table bases suggest that Zone 5 receives spill-over movement from Zone 4. Geese were more active here, so wildlife is part of the use pattern. <span class="fill">Confirm what Zone 5 contains on your map.</span>

### Overall

The evidence supports a gradient from pass-through use (Zone 1) to gathering use (Zones 2 and 3) to intensive group use (Zones 4 and 5). This points to which areas suit which events: Zone 1 for quick stops and trail users, Zones 2 and 3 for families and smaller gatherings, and Zone 4 for large parties, which also needs the most maintenance. Limits to keep in mind: the data come from a single afternoon (October 3), the patterns were clear enough that formal statistical testing seemed unnecessary, and the interpretations about intent are inferences from physical evidence rather than direct observation of behaviour.

</main>

<footer>
  <div class="wrap">Evan Hesler · CLCV 3000 · Data collected at Vincent Massey Park</div>
</footer>
