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
* { box-sizing: border-box; }
html,
body {
  background: #f3f5f2 !important;
  background-color: #f3f5f2 !important;
}

body > * {
  background-color: #f3f5f2 !important;
}

body {
  min-height: 100vh;
  margin: 0;
  background-color: #f3f5f2 !important;
  color: #1e2a24;
  font-family: Georgia, serif;
  line-height: 1.7;
}
header {
  background: #f3f5f2;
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
nav {
  font-family: system-ui, sans-serif;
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
nav a {
  color: var(--accent);
  text-decoration: none;
}
nav a:hover { text-decoration: underline; }
main {
  max-width: 46rem;
  margin: 0 auto;
  padding: 0 1.25rem 4rem;
  background-color: transparent;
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
p { margin: 0 0 1rem; }
ul, ol { padding-left: 1.4rem; }
li { margin-bottom: .4rem; }
.callout {
  background: var(--note);
  border-left: 4px solid var(--accent);
  padding: .9rem 1.1rem;
  margin: 1.2rem 0;
  font-size: 1rem;
}
footer {
  font-family: system-ui, sans-serif;
  font-size: .85rem;
  color: var(--muted);
  border-top: 1px solid var(--line);
  padding: 1.5rem 0;
  text-align: center;
}
:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
}
html,
body,
body > header,
body > nav,
body > main,
body > footer {
  background: #f3f5f2 !important;
  background-color: #f3f5f2 !important;
}

body {
  min-height: 100vh;
}
</style>

<header>
  <div class="wrap">
    <h1> Human Preference vs. Intended Use at Vincent Massey Park</h1>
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

## Exercises

<!-- Add an introduction here -->

Your introductory text goes here.

## Exercise 1

<!-- Add your first exercise here -->

### Description

Write your exercise description here.

### Results

Add your results or observations here.

## Exercise 2

<!-- Add your second exercise here -->

### Description

Write your exercise description here.

### Results

Add your results or observations here.

## Additional reflections

<!-- Add any final thoughts here -->

Write your concluding reflections here.

</main>

<footer>
  <div class="wrap">
    Evan Hesler · CLCV 3000 · Data collected at Vincent Massey Park
  </div>
</footer>
