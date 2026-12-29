# QUDT at a glance

![QUDT overview: Schema; Core vocabularies; Supporting vocabularies](overview.svg)

Drawn from QUDT, repository main branch. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Schema | QUDT schema (176), Data types (258), Coordinates (48) |
| Core vocabularies | Quantity kinds (1,248), Units (2,951), Dimension vectors (275) |
| Supporting vocabularies | Systems of units (10), Systems of quantity kinds (9), Prefixes (33), Physical constants (662) |

## Relationships on the map

- Units → `applicable system` → Systems of units
- Units → `unit for quantity kind` → Quantity kinds
- Units → `has dimension vector` → Dimension vectors
- Quantity kinds → `has dimension vector` → Dimension vectors
- Systems of quantity kinds → `has quantity kind` → Quantity kinds
- Physical constants → `has unit` → Units
- Physical constants → `has quantity kind` → Quantity kinds
- Systems of units → `prefix` → Prefixes
- Systems of quantity kinds → `has unit system` → Systems of units

## Try a query

This lists the largest class families. It works in any SPARQL 1.1 tool.

```sparql
# The classes with the most direct subclasses: a quick way to see how an ontology is organized.
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?children (SAMPLE(STR(?l)) AS ?label) ?class WHERE {
  { SELECT ?class (COUNT(DISTINCT ?child) AS ?children) WHERE {
      ?child rdfs:subClassOf ?class FILTER(isIRI(?class) && isIRI(?child))
    } GROUP BY ?class ORDER BY DESC(?children) LIMIT 12 }
  OPTIONAL { ?class rdfs:label|skos:prefLabel ?l FILTER(LANG(?l) = "" || LANGMATCHES(LANG(?l), "en")) }
} GROUP BY ?class ?children ORDER BY DESC(?children) ?class
```

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
