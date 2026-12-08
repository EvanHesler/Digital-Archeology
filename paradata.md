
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

## 1. Success: Using the park map as a spatial reference

Using an existing map of Massey Park as the basis for identifying and plotting different areas was a successful methodological decision. Rather than treating the park as one continuous space, the map provided a consistent reference for dividing it into sections and identifying the locations of relevant features. This made it easier to organize observations geographically and establish relationships between different areas. It also provided a way to communicate the results visually, allowing patterns in debris, desire paths, and park usage to be understood in relation to the physical layout of the park. It also assisted in initial dataset development by making it easier to categorize observations by area.

## 2. Success: Developing a classification system for physical evidence

Developing a structured set of categories for recording physical evidence was another success. By identifying variables such as debris around picnic tables, types of litter, desire paths, and levels of wear, I was able to establish a more consistent approach to documenting the park. This helped distinguish between directly observable evidence and interpretations about how an area might be used. The decision to organize these observations into a dataset also created opportunities for comparing different sections of the park. An initial, flexible description field was included to accommodate additional observations. This led to the identification of the used-tables category and kickable rocks. However, it required considering which characteristics were relevant enough to record and how they could be categorized consistently.

## 3. Challenge: Creating scripts and plotting points that were ultimately unused

One challenge encountered during the project was the development of scripts and methods for plotting individual points that ultimately did not become part of the final approach. Although these methods were intended to help organize and visualize the collected information, they introduced additional complexity without necessarily improving the final representation of the park. This required reconsidering whether the technical approach was actually contributing to the project's objectives. The first aspect that was not included was the use of x and y coordinates in the dataset, followed by the mapping script I had written to create the points. In the end, point plotting was already built into the GIS system, and using its direct map-plotting method proved most beneficial. An implication of this was recognizing that the use of digital tools does not automatically improve archaeological documentation. The choice of tools should be based on how effectively they represent the evidence rather than their technical complexity.

## 4. Challenge: Determining the scope of the dataset

Another challenge was determining how much of the physical environment should be included in the dataset. For example, Massey Park contains a large number of picnic tables arranged in a grid-like layout, but the tables themselves are not particularly relevant to the project beyond the debris and evidence of activity on or around them. Recording every individual feature could introduce unnecessary information and make the dataset more difficult to manage, while excluding too much could remove useful context. This decision was also informed by the reading about big and small data and the importance of context over quantity. It also addressed a practical limitation: my mapping methods were not precise enough to handle the quantity of picnic tables in each section. This required considering the balance between collecting comprehensive information and maintaining a focused dataset. It also highlighted how decisions about what to include or exclude influence the resulting representation of a place and which aspects of human activity become visible through the data.
