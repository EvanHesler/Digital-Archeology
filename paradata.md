

<style>
:root {
  --bg: #f3f5f2;
  --surface: #f3f5f2;
  --ink: #1e2a24;
  --muted: #56655d;
  --accent: #2f5d46;
  --line: #cfd8d2;
  --note: #e6efe9;
}

* {
  box-sizing: border-box;
}

/* Entire page background */
  /* yemplate gottenfrom random site with numerous attmepts to create blac backgounf which frequently failed resulting In Ai requested template to resolve the issue as well as connctect with the roiginal index file*/
html {
  min-height: 100%;
  background: #f3f5f2 !important;
}

body {
  min-height: 100vh;
  margin: 0;
  background: #f3f5f2 !important;
  background-color: #f3f5f2 !important;
  color: #1e2a24;
  font-family: Georgia, serif;
  line-height: 1.7;
}

/* Header */
header {
  background: #f3f5f2 !important;
  border-bottom: 3px solid var(--accent);
}

.wrap {
  max-width: 46rem;
  margin: 0 auto;
  padding: 0 1.25rem;
}

header .wrap {
  padding-top: 3rem;
  padding-bottom: 2rem;
}

h1 {
  font-size: clamp(1.9rem, 5vw, 2.8rem);
  line-height: 1.15;
  margin: 0 0 .75rem;
}

.byline {
  font-family: system-ui, sans-serif;
  font-size: .95rem;
  color: var(--muted);
  margin: 0;
}

/* Navigation */
nav {
  font-family: system-ui, sans-serif;
  font-size: .9rem;
  background: #f3f5f2 !important;
  border-bottom: 1px solid var(--line);
}

nav .wrap {
  display: flex;
  flex-wrap: wrap;
  gap: .4rem 1.25rem;
  padding-top: .7rem;
  padding-bottom: .7rem;
}

nav a {
  color: var(--accent);
  text-decoration: none;
}

nav a:hover {
  text-decoration: underline;
}

/* Main content */
main {
  max-width: 46rem;
  margin: 0 auto;
  padding: 0 1.25rem 4rem;
  background: #f3f5f2 !important;
}

h2 {
  font-size: 1.5rem;
  margin: 2.5rem 0 .75rem;
  padding-left: .8rem;
  border-left: 4px solid var(--accent);
  line-height: 1.25;
}

h3 {
  font-family: system-ui, sans-serif;
  font-size: 1.02rem;
  margin: 1.6rem 0 .3rem;
  color: var(--accent);
}

p {
  margin: 0 0 1rem;
}

ul, ol {
  padding-left: 1.4rem;
}

li {
  margin-bottom: .4rem;
}

/* Callout boxes retain their separate green background */
.callout {
  background: var(--note) !important;
  border-left: 4px solid var(--accent);
  padding: .9rem 1.1rem;
  margin: 1.2rem 0;
  font-size: 1rem;
}

/* Footer */
footer {
  font-family: system-ui, sans-serif;
  font-size: .85rem;
  color: var(--muted);
  background: #f3f5f2 !important;
  border-top: 1px solid var(--line);
  padding: 1.5rem 0;
  text-align: center;
}
  
header .wrap,
nav .wrap,
main,
footer .wrap {
  background-color: #f3f5f2 !important;
}

/* Keyboard accessibility */
:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
}
</style>


<header>
  <div class="wrap">
    <h1> Exercises That assisted with development</h1>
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
  <!--Process refelction-->
<div class="wrap">
<section id="reflection">
  <h2>Process reflection</h2>
  <h3>Success: the park map as a spatial reference</h3>
  <p>Building on an existing map let me divide the park into comparable sections instead of treating it as one space. It organized observations by area, supported early dataset design, and gave me a way to communicate patterns in debris, desire paths and park use in relation to the physical layout.</p>
  <h3>Success: a classification system for physical evidence</h3>
  <p>Defining categories such as debris around tables, litter type, desire paths and wear helped me separate what I could observe from what I interpreted. Organizing these into a dataset made comparison between zones possible. An early open description field also led to two useful categories: used tables and kickable rocks. The challenge was deciding which characteristics were relevant and how to categorize them consistently.</p>
  <h3>Challenge: scripts and plotting that went unused</h3>
  <p>The x/y coordinate fields and the mapping script I wrote added complexity without improving the result. Originally, I realized I didn't have a means of recording those values; this resulted in my use of KoboToolbox, which had a coordinate feature on the form; however, it proved quite time-consuming and difficult to zoom in from the full world view on my phone, leading me to use the plotting on the GIS program or the form through my computer. The lesson is that digital tools do not automatically improve archaeological documentation: a tool should be chosen for how well it represents the evidence, not for how technical it is.</p>
  <h3>Challenge: scoping the dataset</h3>
  <p>The park has a large grid of near-identical picnic tables, but the tables matter only for the debris and activity around them. Recording every feature would have buried useful context, while recording too little would have removed it. This fits the course reading on big and small data and the importance of context over quantity. It was also a practical limit, since my mapping method could not be precise enough for every table. These choices shape which park qualities become visible in the data.</p>
  <h3>Minor Challenge: Cleanliness</h3>
  <p> Through nearly all observations, there were park employees walking through the park, picking up trash, and replacing damaged picnic tables. This generally resulted in significantly less litter around the park for my hypothesis. This primarily meant less trash in non-actively used areas, with those areas also not being acceptable since litter from them was not part of the park in such an instance but rather simply theirs, which is omitted from the dataset.</p>
</section>
  


