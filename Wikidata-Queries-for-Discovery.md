Here we are collating follow on work from LD4P2 to understand connections between library data and Wikidata (https://github.com/LD4P/Wikidata/blob/master/Discovery/WikidataQueriesForDiscovery.txt)

As of 2020-10-27 Humans are the most likely entity type to be connected from traditional library authorities to Wikidata entities (991507). See: https://w.wiki/i$c

With this in mind, the initial focus here is on collating queries for useful information on Humans/Persons.

# Making Connections to Notable Works and other Works for Persons associated with Cornell

SELECT distinct ?p2 ?CornellPerson ?CornellPersonLabel ?NotableWork ?title

# Persons associated with Cornell with an LCNAF, and lists of their notable and other works. TODO figure out optionals and connecting these works with local holdings. The latter will involve some combination of work identifiers and text searching the catalog.

WHERE
{
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
  ?CornellPerson ?p2 wd:Q49115 .
  ?CornellPerson wdt:P244  ?LCNAF .
  ?CornellPerson ?p1 wd:Q5.
  ?CornellPerson wdt:P800 ?NotableWorks .
  ?NotableWork wdt:P1476 ?title .
}
LIMIT 1000

We can expand the query above to all persons by removing the association with Cornell (wd:Q49115).

