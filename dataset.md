
---
title: Dataset
permalink: /dataset.html
---

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Dataset | Wear and Tear in a Public Park</title>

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

html, body {
  min-height: 100%;
  margin: 0;
  background: #f3f5f2;
  color: #1e2a24;
  font-family: Georgia, serif;
  line-height: 1.7;
}

body {
  min-height: 100vh;
}

/* Header */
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

/* Navigation */
nav {
  font-family: system-ui, sans-serif;
  font-size: .9rem;
  background: #f3f5f2;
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
  max-width: 100%;
  margin: 0 auto;
  padding: 0 1.25rem 4rem;
  background: #f3f5f2;
}

h2 {
  max-width: 46rem;
  margin: 2.5rem auto 1rem;
  font-size: 1.5rem;
  padding-left: .8rem;
  border-left: 4px solid var(--accent);
  line-height: 1.25;
}

/* HTML table */
.table-container {
  max-width: 100%;
  overflow-x: auto;
  margin: 1.5rem auto;
  border: 1px solid var(--line);
}

table {
  width: 100%;
  min-width: 850px;
  border-collapse: collapse;
  font-family: system-ui, sans-serif;
  font-size: .85rem;
  line-height: 1.5;
  background: #f3f5f2;
}

th, td {
  padding: .75rem;
  border: 1px solid var(--line);
  text-align: left;
  vertical-align: top;
}

th {
  background: var(--note);
  color: var(--accent);
  font-weight: 700;
  white-space: nowrap;
}

tbody tr:nth-child(even) {
  background: #eaf0eb;
}

tbody tr:hover {
  background: var(--note);
}

/* Footer */
footer {
  font-family: system-ui, sans-serif;
  font-size: .85rem;
  color: var(--muted);
  background: #f3f5f2;
  border-top: 1px solid var(--line);
  padding: 1.5rem 0;
  text-align: center;
}

:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
}
</style>
</head>

<body>

<header>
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

  <h2>Dataset</h2>
<!-- AI used to create formatting due to the repeatdness of trying to put all the iformation into a table using the style instacnce. This is because otherwise the table was inlegigible as spacing the values out within the file ws anot acccurate  measurment for putting them out regularly -->
  <div class="table-container">

    <table>
      <thead>
        <tr>
          <th>Section area</th>
          <th>X</th>
          <th>Y</th>
          <th>Feature</th>
          <th>Estimated usage</th>
          <th>Details</th>
        </tr>
      </thead>

      <tbody>
        <tr><td>1</td><td>-75.697291</td><td>45.379394</td><td>rocks under table</td><td>minimal</td><td>.</td></tr>
        <tr><td>1</td><td>-75.696958</td><td>45.379389</td><td>rocks under table</td><td>minimal</td><td>.</td></tr>
        <tr><td>1</td><td>-75.697173</td><td>45.379218</td><td>rocks under table</td><td>minimal</td><td>.</td></tr>
        <tr><td>1</td><td>-75.697153</td><td>45.379687</td><td>rocks under table</td><td>minimal</td><td>.</td></tr>
        <tr><td>4</td><td>-75.697869</td><td>45.378103</td><td>rocks under table</td><td>minimal</td><td>.</td></tr>
        <tr><td>2</td><td>-75.698017</td><td>45.378691</td><td>occasional</td><td>fire stand</td><td>was in semi-active use during recording</td></tr>
        <tr><td>4</td><td>-75.697932</td><td>45.377864</td><td>notably clear table</td><td>minimal</td><td>surrounding tables were covered in leaves</td></tr>
        <tr><td>4</td><td>-75.697963</td><td>45.377828</td><td>notably clear table</td><td>minimal</td><td>surrounding tables were covered in leaves</td></tr>
        <tr><td>4</td><td>-75.697932</td><td>45.377864</td><td>notably clear table</td><td>minimal</td><td>surrounding tables were covered in leaves</td></tr>
        <tr><td>4</td><td>-75.698042</td><td>45.377823</td><td>notably clear table</td><td>minimal</td><td>surrounding tables were covered in leaves</td></tr>
        <tr><td>4</td><td>-75.698063</td><td>45.377823</td><td>notably clear table</td><td>minimal</td><td>surrounding tables were covered in leaves</td></tr>
        <tr><td>5</td><td>-75.697869</td><td>45.378103</td><td>litter</td><td>high</td><td>food wrapper</td></tr>
        <tr><td>5</td><td>-75.696687</td><td>45.377628</td><td>litter</td><td>high</td><td>food wrapper</td></tr>
        <tr><td>5</td><td>-75.696725</td><td>45.377612</td><td>litter</td><td>high</td><td>ribbon</td></tr>
        <tr><td>5</td><td>-75.696716</td><td>45.377600</td><td>litter</td><td>high</td><td>tissue paper</td></tr>
        <tr><td>5</td><td>-75.696662</td><td>45.377579</td><td>litter</td><td>high</td><td>food wrapper</td></tr>
        <tr><td>5</td><td>-75.696789</td><td>45.377517</td><td>litter</td><td>high</td><td>mic stand</td></tr>
        <tr><td>5</td><td>-75.696655</td><td>45.377630</td><td>Pavilion</td><td>high</td><td>3 roof size, roughly 9 picnic tables underneath</td></tr>
        <tr><td>5</td><td>-75.698964</td><td>45.376778</td><td>Pavilion</td><td>high</td><td>2 roof size, roughly 6 picnic tables underneath</td></tr>
        <tr><td>5</td><td>-75.698917</td><td>45.376779</td><td>litter</td><td>high</td><td>streamer piece by post</td></tr>
        <tr><td>5</td><td>-75.698919</td><td>45.376771</td><td>litter</td><td>high</td><td>popped balloon by post</td></tr>
        <tr><td>5</td><td>-75.698104</td><td>45.376538</td><td>notably clear table</td><td>moderate</td><td>surrounding tables were covered in leaves</td></tr>
        <tr><td>5</td><td>-75.698095</td><td>45.376507</td><td>notably clear table</td><td>moderate</td><td>surrounding tables were covered in leaves</td></tr>
        <tr><td>5</td><td>-75.697477</td><td>45.376602</td><td>minimal</td><td>fire stand</td><td>there were more ashes present than in other fire stands</td></tr>
        <tr><td>5</td><td>-75.694538</td><td>45.377444</td><td>litter</td><td>moderate</td><td>cement block for holding down balloons</td></tr>
      </tbody>
    </table>

  </div>

</main>

<footer>
  <div class="wrap">
    Evan Hesler · CLCV 3000 · Data collected at Vincent Massey Park
  </div>
</footer>

</body>
</html>
