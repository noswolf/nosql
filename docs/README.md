# Cypher autograder (runs in the browser)

Students drop a CSV of Cypher answers onto a web page and get per-question test
results instantly. There is no server and no Neo4j install. The graph database
runs inside the browser tab, the way Pyodide runs Python.

The engine is **Relate** (`@relate/relate-wasm` 1.6.0, Apache-2.0), Neo4j's
embedded graph database compiled to WebAssembly. It speaks Cypher 25. The page
loads it from jsDelivr, about 9.5 MB once, after which the browser caches it.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole grader. The example lab is embedded, so it works on its own. |
| `lab-films.json` | The example assignment (same as embedded). Copy it to write your own. |
| `sample_submission.csv` | An example student submission (scores 5.67/10 on purpose). |

## Run it

Double-clicking `index.html` works. The engine then runs on the page itself,
because browsers won't start background workers for `file://` pages. Serving
the folder over HTTP is better: the engine runs in a worker, so a runaway query
can be force-stopped and the page never freezes.

```sh
python -m http.server 8000      # Windows: py -m http.server 8000
# or: npx serve .
# then open http://localhost:8000/
```

You don't need the Relate CLI (the `install.ps1` / `install.sh` installer) for
this page. The page uses Relate's WebAssembly build, which it downloads from
jsDelivr.

To host it for a class, put the folder on GitHub Pages, Netlify, your LMS's
static files, or any web server.

* **Your own assignment:** `index.html?assignment=lab4.json` (a JSON file next to the page),
  or use *Instructor tools → Load assignment*.
* **Fully offline lab machines:** `npm pack @relate/relate-wasm@1.6.0`, unpack the
  `package/` folder as `relate/` beside `index.html`, then open
  `index.html?engine=relate/relate.js`. Your server must send `.wasm` files as
  `application/wasm`.

## Submission CSV

```csv
question_id,cypher
q1,"MATCH (f:Film) WHERE f.released > 2000
RETURN f.title AS title, f.released AS year ORDER BY year DESC"
q2,"MATCH (p:Person)-[:ACTED_IN]->(f) RETURN p.name, count(f)"
```

* The page accepts headers `question_id`/`id`/`question` and `cypher`/`query`/`answer`,
  separated by commas, semicolons (Excel in some locales) or tabs.
* Quote any query containing commas, quotes (`""`) or line breaks. Excel does this automatically.
* The ids `1` and `Q1` both match `q1`. Unknown ids, duplicates and blank answers produce warnings.
* The *Download answer template* button gives students a ready-made file.

## Assignment JSON

```jsonc
{
  "title": "Lab 3", "description": "...",
  "timeLimitMs": 5000,               // per student query
  "seed": "CREATE ...",              // string or array of lines; run before every test
  "questions": [{
    "id": "q1", "points": 2, "prompt": "Markdown-ish text, `code` allowed",
    "reference": "MATCH ... RETURN ...",   // the model answer
    "ordered": false,                // true = row order must match (use with ORDER BY)
    "columns": "ignore",             // "match" = column names/aliases must match too
    "sortLists": false,              // true = compare lists like collect() ignoring order
    "write": false,                  // true = query may modify the graph (CREATE/MERGE/SET/DELETE)
    "check": "MATCH ... RETURN ...", // for write questions: read the graph afterwards and compare that
    "tests": [
      { "name": "Assignment graph" },
      { "name": "Edge case", "hidden": true, "seedAppend": "CREATE ..." },
      { "name": "Other input", "params": { "name": "Dara Novak" } },
      { "name": "Fresh data", "seed": "CREATE ..." },        // replaces the seed
      { "name": "Literal answer", "expected": [["Ana", 3]] }  // instead of running reference
    ]
  }]
}
```

How a test runs: the page empties the graph and runs `seed` (plus `seedAppend`).
It then runs the student query (read questions are forced read-only) and the
`check` query if there is one. The output is compared with the reference run on
the same graph. Points are split evenly across a question's tests.

Comparison rules:
* Columns are compared by position, so aliases don't matter unless `"columns": "match"`.
* Nodes compare by labels and properties, relationships by type and properties. Internal ids are ignored.
* Floats are compared to 12 significant digits.
* Failed visible tests show missing and extra rows, or expected vs actual order.
  Hidden tests show only pass/fail, plus any error message.

## Instructor tools (bottom of the page)

* **Check assignment** runs every reference query and reports row counts and errors.
* **Grade many submissions** takes a folder of CSVs and builds a gradebook table,
  with *View* per student and a gradebook CSV download.
* **Export student copy** writes `assignment.student.json`. Reference queries
  and literal answers are removed and replaced by hashes of the expected
  output. Give students that file so the page source doesn't contain the answers.

## Limits to know

* **Client-side grading can be bypassed.** A student can edit the page or brute-force a
  small answer even when it's hashed. Use the page for instant feedback. For marks that
  count, collect the CSVs and run *Grade many submissions* yourself.
* **Relate is not the Neo4j server.** It covers Cypher 25 (openCypher/GQL), but has no APOC,
  no GDS, no `CYPHER 5` prefix, no users/roles or multiple databases, and the browser build
  has no `LOAD CSV`. Run your reference queries through *Check assignment* first. If a course
  depends on APOC or Neo4j-specific behaviour, grade those labs against a real Neo4j
  (Docker + the Python driver) instead.
* Relate is new (launched November 2026). Pin the version, and re-check the
  lab before each term if you upgrade.
