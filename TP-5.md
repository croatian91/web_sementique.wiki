
### Le 29/11/19
# Web sémantique - T.P. 5

**A la découverte de DBpedia et Sparql**
Par Ivan Hanzek

***Lien pour tester les requêtes:***
[http://dbpedia.org/sparql/]([http://dbpedia.org/sparql/](http://dbpedia.org/sparql/))

## Familiarisation avec l’ontologie Film et Person

1.

```sql
prefix dbpedia-owl: <http://dbpedia.org/ontology/>

select distinct ?title ?abstract where {
	?film a <http://dbpedia.org/ontology/Film>.
	?film rdfs:label ?title.
	?film rdfs:comment ?abstract.
	?film dbpedia-owl:starring <http://dbpedia.org/resource/Angelina_Jolie>.

	filter langMatches(lang(?title), 'fr')
	filter langMatches(lang(?abstract), 'fr')
} 
limit 100
```

2.

```sql
prefix dbpedia-owl: <http://dbpedia.org/ontology/>

select distinct ?title ?author ?abstract where {
	?film a <http://dbpedia.org/ontology/Film>.
	?film rdfs:label ?title.
	?film dbp:author ?author.
	?film rdfs:comment ?abstract.

	filter langMatches(lang(?title), 'fr')
	filter langMatches(lang(?abstract), 'fr')
} 
limit 100
```

3.

```sql
prefix dbpedia-owl: <http://dbpedia.org/ontology/>

select distinct ?title ?basedOn ?abstract where {
	?film a <http://dbpedia.org/ontology/Film>.
	?film rdfs:label ?title.
	?film dbp:basedOn ?basedOn.
	?film rdfs:comment ?abstract.

	filter langMatches(lang(?title), 'fr')
	filter langMatches(lang(?abstract), 'fr')
} 
limit 100
```

4.

```sql
prefix dbpedia-owl: <http://dbpedia.org/ontology/>

select distinct ?title ?actor ?abstract where {
	<http://dbpedia.org/resource/The_Chorus_(2004_film)> rdfs:label ?title.
	<http://dbpedia.org/resource/The_Chorus_(2004_film)> rdfs:comment ?abstract.
	<http://dbpedia.org/resource/The_Chorus_(2004_film)> dbpedia-owl:starring ?actor.

	filter langMatches(lang(?title), 'fr')
	filter langMatches(lang(?abstract), 'fr')
} 
limit 100
```

6.

```sql
prefix dbpedia-owl: <http://dbpedia.org/ontology/>

select distinct ?actor ?name ?birthDate ?birthPlace ?nameStar ?websiteLabel ?description ?photo ?abstract where {
	?actor a <http://dbpedia.org/ontology/Person>.
	?actor rdfs:label ?name.
	?actor dbpedia-owl:birthDate ?birthDate.
	?actor dbpedia-owl:birthPlace ?birthPlace.
	?actor rdfs:comment ?abstract.

	optional { ?actor foaf:name ?nameStar }.
	optional { ?actor foaf:homepage ?websiteLabel }.
	optional { ?actor dct:description ?description }.
	optional { ?actor dbpedia-owl:thumbnail ?photo }.

	filter regex(?name, "^Tom\\sCruise$")
	filter xsd:date(?birthDate)
	filter langMatches(lang(?name), 'fr')
	filter langMatches(lang(?abstract), 'fr')
}
limit 100
```

## Familiarisation avec l’ontologie Book et Person

1.

```sql
prefix dbpedia-owl: <http://dbpedia.org/ontology/>

select distinct * where {
	?book a <http://dbpedia.org/ontology/Book>.
	?book rdfs:label ?title.
	?book rdfs:comment ?abstract.
	?book dbpedia-owl:writer ?writer.
	?writer rdfs:label ?author.
	
	filter langMatches(lang(?title), 'fr').
	filter langMatches(lang(?abstract), 'fr').
	filter langMatches(lang(?author), 'fr').
	filter regex(?author, "Jules\\sVerne", "i").
}
limit 100
```

2.
> **Note:** Livre non existant dans la base de données

## Travail libre

> Liste des films joués par Matt Damon sans Ben Affleck

```sql
prefix dbpedia-owl: <http://dbpedia.org/ontology/>
prefix dbpedia: <http://dbpedia.org/resource/>

select * where {
	?film a dbpedia-owl:Film.
	?film dbpedia-owl:starring dbpedia:Matt_Damon minus
	{
		?film dbpedia-owl:starring dbpedia:Ben_affleck
	}
}
limit 100
```