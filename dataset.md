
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
  <div class="wrap">

    <h2>Dataset</h2>

    <div markdown="1" class="table-container">

      | Section area | X | Y | Feature | Estimated usage | Details |
      |---:|---:|---:|---|---|---|
      | 1 | -75.697291 | 45.379394 | rocks under table | minimal | . |
      | 1 | -75.696958 | 45.379389 | rocks under table | minimal | . |
      | 1 | -75.697173 | 45.379218 | rocks under table | minimal | . |
      | 1 | -75.697153 | 45.379687 | rocks under table | minimal | . |
      | 4 | -75.697869 | 45.378103 | rocks under table | minimal | . |
      | 2 | -75.698017 | 45.378691 | occasional | fire stand | was in semi-active use during recording |
      | 4 | -75.697932 | 45.377864 | notably clear table | minimal | surrounding tables were covered in leaves |
      | 4 | -75.697963 | 45.377828 | notably clear table | minimal | surrounding tables were covered in leaves |
      | 4 | -75.697932 | 45.377864 | notably clear table | minimal | surrounding tables were covered in leaves |
      | 4 | -75.698042 | 45.377823 | notably clear table | minimal | surrounding tables were covered in leaves |
      | 4 | -75.698063 | 45.377823 | notably clear table | minimal | surrounding tables were covered in leaves |
      | 5 | -75.697869 | 45.378103 | litter | high | food wrapper |
      | 5 | -75.696687 | 45.377628 | litter | high | food wrapper |
      | 5 | -75.696725 | 45.377612 | litter | high | ribbon |
      | 5 | -75.696716 | 45.377600 | litter | high | tissue paper |
      | 5 | -75.696662 | 45.377579 | litter | high | food wrapper |
      | 5 | -75.696789 | 45.377517 | litter | high | mic stand |
      | 5 | -75.696655 | 45.377630 | Pavilion | high | 3 roof size, roughly 9 picnic tables underneath |
      | 5 | -75.698964 | 45.376778 | Pavilion | high | 2 roof size, roughly 6 picnic tables underneath |
      | 5 | -75.698917 | 45.376779 | high |  | streamer piece by post |
      | 5 | -75.698919 | 45.376771 | litter | high | popped balloon by post |
      | 5 | -75.698104 | 45.376538 | notably clear table | moderate | surrounding tables were covered in leaves |
      | 5 | -75.698095 | 45.376507 | notably clear table | moderate | surrounding tables were covered in leaves |
      | 5 | -75.697477 | 45.376602 | minimal | fire stand | there were more ashes present than in other fire stands |
      | 5 | -75.694538 | 45.377444 | litter | moderate | cement block for holding down balloons |

    </div>

  </div>
</main>
