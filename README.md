# The ontology of Dune

An interactive, animated graph of the *Dune* characters that explains what an **ontology** is, built with [Neo4j](https://neo4j.com) and [d3.js](https://d3js.org).

**[Explore it live →](https://kemi-elizabeth.github.io/dune_ontology/)**

Paul has four names, his grandad is his family's sworn enemy, and the man he fights at the end of *Part Two* is his mum's cousin. The Dune family tree is a lot. This page turns it into a graph and uses it to show, step by step, how an ontology helps a computer (or an AI agent) make sense of it all.

## What's inside

The page has four chapters:

1. **Who's who.** Meet the characters, grouped by house. Click anyone to read about them, or drag them around.
2. **The taxonomy.** Sort characters into groups with one connection: "is a kind of". Ask who the Bene Gesserit are, and the taxonomy finds everyone, even people who were never labelled that way.
3. **The ontology.** First the dictionary merges Usul, Muad'Dib and Lisan al-Gaib into one Paul. Then the rulebook runs and works out grandparents, cousins and secret bloodlines that were never in the data.
4. **Explore.** Everything at once. Follow the red lines to find out who is secretly related to their family's sworn enemy, or search for any character or nickname.

There's also a soundtrack. Trust me, you want to listen to it.

## No spoilers for Part Three

Everything on the page comes from the first *Dune* book and the first two films. There are spoilers for those, but none for *Dune: Part Three*.

## How it's built

- **One file.** Everything lives in `index.html`: the data, the styles and the code.
- **d3.js** draws the force-directed graph, the taxonomy tree and the animations.
- **The rules are real.** The page only stores the facts (who is whose parent, who belongs to which house). The grandparent, sibling, cousin and enemy-blood relationships are worked out in the browser by applying the rules to those facts, the same way an ontology would in Neo4j.
- **The house sigils are original** drawings made for this page.
- **The music** plays through Spotify's own embedded player, and only loads when you click the button.

## Run it yourself

You don't need to install anything. Download `index.html` and open it in your browser.

## Build the graph in Neo4j

Want the real thing in a database? The companion blog post on GraphAcademy has the full Cypher to build this ontology in a free [Neo4j Aura](https://console.neo4j.io) instance, plus the queries to ask it questions and a Bloom recipe for spotting the family secret with a graph algorithm.

- **The blog post:** [Lisan al-Gaib or Paul Atreides? How building an ontology in Neo4j can make sense of the Dune movies and books](https://graphacademy.neo4j.com/blog/dune-ontology-family-tree)
- **Learn graph data modeling:** [Graph Data Modeling Fundamentals](https://graphacademy.neo4j.com/courses/modeling-fundamentals/), a free course
- **Build your own d3.js visual from Neo4j:** [From Neo4j Graph to Interactive Hive Plot](https://graphacademy.neo4j.com/blog/neo4j-graph-to-interactive-hive-plot)
- **Another story as a graph:** [EPIC: The Musical vs Nolan's The Odyssey](https://graphacademy.neo4j.com/blog/odyssey-graph-database-neo4j)

## Credits

Made by [Kemi Elizabeth](https://github.com/Kemi-Elizabeth).

*Dune* was written by Frank Herbert. This is a fan-made learning project and isn't affiliated with or endorsed by the *Dune* books, films or their rights holders.
