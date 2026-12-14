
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
/* This was copied across all isntances was established as was discussed in other files. Numerous attempts to create the backgound was tyied and failed as thigns like !important; were not around. Also navigation presented a major issue resulting in the use of a ecxcess aount of headers as it was a very try and fail process of creating different sections to make this work*/
/* Entire page background */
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

/* Keep the page background on layout containers */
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
  <h2>Helpful Exercises</h2>
  
<h3>Introduction: Banana Bread Dataset: September 14</h3>
<p>
  The first relevant exercise involved creating an Excel spreadsheet to record the history of banana bread baking, using columns to organize information such as dates, quantities, ingredients, and outcomes. Although the subject itself was unrelated to my PDAP, the exercise introduced the importance of structuring information into a consistent dataset. One difficulty was recording dates when the exact information was uncertain, which required deciding how much detail was necessary to retain. This relates to my project because I also needed to organize observations into consistent categories, including the section area, geographic coordinates, physical features, and estimated usage. It helped demonstrate the importance of maintaining a clear and consistent dataset so that information could be compared and interpreted later.
</p>

<h3>GIS Workshop: October 3</h3>
<p>
  The GIS workshop introduced the use of geographic information systems through adding and manipulating different map layers, including river outlines, boundaries, and overlapping spatial information. Although the workshop did not involve coding, it demonstrated how separate layers of information could be combined to create a more complete representation of an environment. This was particularly relevant to my PDAP because I used a map of Vincent Massey Park as a spatial reference for dividing the park into sections and plotting recorded evidence. The workshop also highlighted some difficulties with classifying physical features when their condition made identification uncertain. This relates to my own process of categorizing features and estimating their usage, where observations sometimes required interpretation rather than straightforward classification.
</p>

<h3>Google Colab: Working with Spatial Data: October 5</h3>
<p>
  This exercise introduced the use of Python through Google Colab to examine and manipulate archaeological datasets. An important aspect was using geographic information and geometry variables to create maps, as well as selecting and grouping records based on particular conditions. For example, filtering rows by date or other characteristics demonstrated how a large dataset could be narrowed down to examine specific patterns. This relates to my PDAP because the observations I collected could similarly be separated by park section, physical feature, or estimated usage. It helped me consider how the recorded information could be analysed beyond simply displaying individual observations, allowing patterns to emerge between different areas of the park. It also demonstrated the usefulness of clear variable names and organized data when working with spatial information.
</p>

<h3>ORBIS: The Stanford Geospatial Network Model of the Roman World: November 7</h3>
<p>
  ORBIS was particularly interesting because it provided a representation of a fully functioning GIS-based transportation network, allowing users to explore different routes depending on circumstances such as travel time, cost, transportation method, and season. The ability to compare routes based on different conditions demonstrated that the most direct path is not necessarily the most desirable or practical one. This encouraged me to consider the surrounding environment more carefully when analysing my own data, particularly how prominent features and central gathering points might influence the routes people choose to take. I began thinking about this in a similar way to planning a road trip, where people may choose to visit popular destinations rather than simply taking the shortest route. This helped me consider how features within the park, such as central gathering areas and other points of interest, could influence movement and the intended use of different zones. ORBIS also demonstrates how transportation networks can be incorporated into wider research, including environmental reconstruction and agent-based modelling (Scheidel, Weiland and Arcenas 2014).
</p>

</section>
  

<footer>
  <div class="wrap">
    Evan Hesler · CLCV 3000 · Data collected at Vincent Massey Park
  </div>
</footer>
