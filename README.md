# 06026207 & 06016414 NoSQL Database Systems - Cypher Lab Autograder

Check your Cypher answers for the Neo4j labs before you hand them in. 

The autograder runs entirely in your web browser: your file is never uploaded anywhere.

# For Tuesday Section only

[Autograder](https://noswolf.github.io/nosql/workchecker/index.html)

# For Wednesday Section only
## Open your exercise

| Exercise | Link (DSBA) | Link (IT) |
|---|---|---|
| Lab 2 Exercise 3: Filtering queries using relationships | [Ex3](https://noswolf.github.io/nosql/?assignment=labs/exercise3.json) | [Ex3](https://noswolf.github.io/nosql/workchecker/#/a/EX-03) |
| Lab 2 Exercise 4: Filtering queries with WHERE | [Ex4](https://noswolf.github.io/nosql/?assignment=labs/exercise4.json) | [Ex4](https://noswolf.github.io/nosql/workchecker/#/a/EX-04) |
| Lab 3 Exercise 5: Sorting and Limiting Results | [Ex5](https://noswolf.github.io/nosql/?assignment=labs/exercise5.json) | [Ex5](https://noswolf.github.io/nosql/workchecker/#/a/EX-05) |
| Lab 3 Exercise 6: Multiple Patterns in Queries | [Ex6](https://noswolf.github.io/nosql/?assignment=labs/exercise6.json) | [Ex6](https://noswolf.github.io/nosql/workchecker/#/a/EX-06) |
| Lab 3 Exercise 7: Traversing Paths | [Ex7](https://noswolf.github.io/nosql/?assignment=labs/exercise7.json) | [Ex7](https://noswolf.github.io/nosql/workchecker/#/a/EX-07) |
| Lab 3 Exercise 8: Aggregation Functions | [Ex8](https://noswolf.github.io/nosql/?assignment=labs/exercise8.json) | [Ex8](https://noswolf.github.io/nosql/workchecker/#/a/EX-08) |

Note: The first visit downloads the graph engine (about 10 MB), so give it a moment.
Later visits are faster.

## Step by step

1. **Write your queries in Neo4j Desktop or Aura DB**, on the Movies database from class.
2. **Save each query to Saved Cypher, in question order.** Any names are fine.
   Keep them in one folder (for example `Lab2`: Exercise 3's 12 queries, then
   Exercise 4's 16), or in one folder per exercise.
3. **Export your Saved Cypher as a CSV file** from the Saved Cypher panel.
4. **Open the exercise's link** and drop the CSV onto the *Submit* box (or click the box to choose the file).
5. **Read your results.** Fix what failed in Neo4j Desktop, export again, and check again.
   You can check as often as you like.

### How your queries are matched to questions

* **By order (default):** queries are graded in the order you see them in your
  Saved Cypher list (Neo4j Desktop exports them in that order). The first is
  question 1, the second is question 2, and so on. One file holding both exercises works on both links:
  Exercise 4 uses the queries after Exercise 3's 12.
* **Skipped a question?** Save a placeholder query in its place (for example
  `RETURN 0`), otherwise every later answer moves up one question.
* **By name (optional):** if you name your saved queries after the questions,
  like `Ex3-1` or `3.1 Top Gun writers`, the names are used and the order doesn't matter.
  Saved queries without such a name are then skipped and listed on the page.
* Above your results the page says which way it matched, and each question shows
  the query that was graded for it, so you can check.

## Reading your results

| Mark | Meaning |
|---|---|
| ✓ | Passed. |
| ✗ | Wrong output. The page lists the rows in your output that shouldn't be there (or shows your output), and says how many expected rows are missing or where the order goes wrong. The missing rows themselves aren't shown. |
| ! | Your query has an error. The error message is shown. |
| – | No answer for this question in your file. |
| ? | A problem with the lab itself, not your answer. Tell your instructor. |

Each question runs several tests:

* **Movies graph:** your output must match the expected output. Row order only
  matters when the question asks for an order. Column order never matters, and
  column names only matter when the question names them (Exercise 3 Q7: `actor`, `roles`).
* **Changed data (hidden):** your query runs again on a slightly changed copy of
  the graph. A hard-coded answer fails here. Hidden tests show pass or fail only.
* **Exercise 4 rules** (each worth half a test):
  * Rule 1: every condition goes in a `WHERE` clause. No property values inside the
    `MATCH` pattern, so `MATCH (m:Movie {title: 'The Matrix'})` is not allowed.
  * Rule 2: every returned column has an alias, e.g. `RETURN m.title AS title`.
  * Q13 must also use the `IN` operator.

Your score is at the top of the results. *Download results (.csv)* saves a copy.

## Explore the graph

The *Explore the graph* box at the bottom runs any query on the lab's graph.
Every run starts from a fresh copy, so nothing you do there can break anything.

## Good to know

* **This page gives feedback only. It does not hand in your work.** Submit your
  CSV the way your instructor tells you.
* The page runs Cypher with Relate, Neo4j's graph database built to run inside a
  browser. Almost all Cypher behaves the same as in Neo4j Desktop. If a query works
  in Neo4j Desktop but shows an error here, tell your instructor and include the message.
* Use a recent Chrome, Edge, Firefox or Safari.

## Troubleshooting

| You see | What to do |
|---|---|
| "No assignment selected" | Open the full link from the table above. |
| "Engine failed to load" | Check your internet connection. An ad blocker or a school network may block `cdn.jsdelivr.net`; try another browser or network. |
| The wrong query was graded for a question | Check the order of your saved queries (or name them `Ex3-1`, `Ex3-2`, …) and export again. |
| "… saved queries aren't named after a question" | You named some queries after questions, so names are used. Name those too, or remove the names. |
| Every question says "No answer submitted" | Make sure you exported your **Saved Cypher** as CSV, not the results of a query. |
| A test looks wrong to you | Refresh the page (Ctrl+F5, or Cmd+Shift+R on a Mac) in case it's an old copy, then ask your instructor. |
