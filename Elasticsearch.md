Im Rahmen des Projekts linked.swissbib.ch wird die Suchmaschine Elasticsearch ([Elasticsearch](https://www.elastic.co/)) verwendet. Auf der virtuellen Maschine für den PK ist Elasticsearch bereits installiert (/usr/local/elasticsearch-1.7.2). Momentan ist die Suchmaschine so konfiguriert, dass Sie beim Hochfahren des Systems NICHT automatisch gestartet wird. Für den Start geht man wie folgt vor: Terminal öffnen -> `cd /usr/local/elasticsearch-1.7.2/bin` und dort `./elasticsearch` ausführen. Beenden mit `Ctrl-c`.

Im Index der lokalen Suchmaschine sind momentan bereits ca. 300'000 Datensätze von swissbib zu Testzwecken hinterlegt (Indexname testsb). Für das Monitoring der Suchmaschine kann bspw. das Plugin Marvel genutzt werden (lizenzpflichtig, jedoch für Entwicklungszwecke frei nutzbar). Auf der VM ist im Firefox ein Lesezeichen hinterlegt - http://localhost:9200/_plugin/marvel/sense/index.html. Marvel liefert Echtzeitinformationen zum belegten Speicherplatz, Prozessorbelastung, Anzahl der Dokumente in den Indizes usw.). Daneben können über die Komponente Sense bspw. Indizes erstellt und gelöscht werden sowie Abfragen im Datenbestand durchgeführt werden. Für Abfragen wird die queryDSL (Domain Specific Language) genutzt. Detaillierte Informationen hierzu sind unter [Elasticsearch: The Definitive Guide](https://www.elastic.co/guide/en/elasticsearch/guide/master/index.html) zu finden.

# Erstellung Beispieldatensätze/Indexierung mit Elasticsearch

* Für Transformationen bzw. die Indexierung werden die drei Repositories mfWorkflows, swissbib-metafacture-commands und utilities benötigt (sind auf der VM bereits vorhanden unter /usr/localhost/vufind)  
git clone https://github.com/linked-swissbib/mfWorkflows.git  
git clone https://github.com/linked-swissbib/swissbib-metafacture-commands.git  
git clone https://github.com/linked-swissbib/utilities.git  
* Das notwendige Skript für die Transformation/Indexierung liegt im Verzeichnis /usr/local/vufind/mfWorkflows/src/main/resources/transformation/jsonld/transformation.flux (dort die Pfadangaben für den Input- und Output-Ordner sowie den Speicherort der MARC21-Datensätze anpassen – z.B. /usr/local/vufind/data; für die Indexierung müssen ggf. noch die Variablen esNodes und index angepasst werden – beim default-System kann mit den Default-Werten localhost:9300 und testsb gearbeitet werden)  
* Für die Wahl zwischen Transformation und Indexierung müssen die Zeilen entsprechend aktiviert bzw. auskommentiert werden (write-esbulk bzw. index-esbulk). Wichtig ist in diesem Kontext auch noch die Anpassung der beiden Variablen bulkheader und jsoncompliant. Für die Erstellung von JSON-LD-Dateien muss bulkheader=false und jsoncompliant=true verwendet werden; für die Indexierung mit ES bulkheader=true und jsoncompliant=false.  
* Ausführen der Transformation/Indexierung – Wechsel in das Root-Verzeichnis von mfWorkflows (/usr/local/vufind/mfWorkflows) und dann den Befehl ./flux.sh /usr/local/vufind/mfWorkflows/src/main/resources/transformation/jsonld/transformation.flux verwenden  
* Weitere Infos sind ggf. im [Swissbib-Wiki](http://www.swissbib.org/wiki/index.php?title=JSON-LD_workflow_in_Metafacture) zu finden. 

# DSL

## Begriffe

- Queries: Suchabfragen bestehen aus einer oder mehreren Queries
- Filter: Sind eine spezielle Art von Query (sie beziehen sich auf ein Feld und sind speziell performant)

## Beispiele

### Alles ausgeben

Variante 1:
```
GET testsb/bibliographicResource/_search
```

Variante 2:
```
GET testsb/bibliographicResource/_search
{
    "query": {
        "match_all": {}
    }
}
```

Quelle: http://okfnlabs.org/blog/2013/07/01/elasticsearch-query-tutorial.html

### Exakte Suche nach einem bestimmten Autor/Werk etc. (mittels ID)
```
GET /testsb/person/_search
{
"query": {
"filtered": {
"filter": {
"bool": {
  "must": {"term": {"_id": "http://data.swissbib.ch/person/c7a1a5c2-903c-3524-a839-4e87fccbd7f1"}}
}
}
}
}
}
```

### Exakte Suche nach mehreren Autoren/Ressourcen etc. (mittels ID)
```
GET testsb/bibliographicResource/_search
{
    "query" : {
        "filtered" : {
            "filter" : {
                "terms" : {
                    "_id" : ["http://data.swissbib.ch/resource/009970630", 
                    "http://data.swissbib.ch/resource/007402635"] 
                }
            }
        }
    }
}
```

### Exakte Suche nach Autoren mittels Vor- und Nachname
```
GET /testsb/person/_search
{
"query": {
"filtered": {
"filter": {
"bool": {
  "must": {"term": {"foaf:lastName": "bolz"}},
  "must": {"term": {"foaf:firstName": "reinhardt"}}
}
}
}
}
}
```
**Achtung:** Hier können dennoch mehrere Resultate zurückgeliefert werden, da die Kombination von Vor- und Nachname im Gegensatz zur Personen-ID selbst nicht eindeutig ist (z.B. könnten im Index mehere Autoren mit dem Namen Max Meier enthalten sein).

### Suche nach mehreren Personen mit gegebenen IDs

```
GET /testsb/person/_search
{
  "query": {
    "filtered": {
      "filter": {
        "in": {
          "@id": ["http://data.swissbib.ch/person/825b0ab5-c490-38e8-af50-4ed444e87b44", "http://data.swissbib.ch/person/5b590f17-2263-309f-bf3a-6c21e1970ad9", "http://data.swissbib.ch/person/4ca6d8e1-694e-3fea-9cde-bc09a7b7f61c"]
        }
      }
    }
  }
}
```

### Suche nach Werken mit gegebener GND-ID (dct:subject)

```
GET testsb/bibliographicResource/_search
{
  "query": {
    "filtered": {
      "filter": {
        "bool": {
          "must": [
            {
              "terms": {
                "dct:subject": ["http://d-nb.info/gnd/4037822-6"]
              }
            }
          ]
        }
      }
    }
  }
}

```

# Abfragen mit curl machen

## Einmalige Vorbereitungsschritte

```bash
sudo apt-get install openjdk-8-jdk-headless python-pip
sudo pip install colout
echo "alias ppj='python -m json.tool | native2ascii -encoding UTF-8 -reverse | colout -t json'" >> ~/.bash_aliases
source ~/.bash_aliases 
```

Quellen:
- http://stackoverflow.com/a/1920585
- https://stackoverflow.com/questions/352098/how-can-i-pretty-print-json#comment17494666_1920585
- http://stackoverflow.com/a/8872702
- https://stackoverflow.com/questions/352098/how-can-i-pretty-print-json#comment25596405_1920585

## Abfragen durchführen (Beispiele)

**Wichtig!** Das abschliessende Anführungszeichen `'` muss auf eine neue Zeile gesetzt werden, sonst wird die letzte Zeile der Abfrage ignoriert. (Symptome sind dann, dass eine unvollständige oder leere Antwort zurückgeliefert wird.)

### Beliebige Treffermenge

```bash
curl -XGET 'sb-s2.swissbib.unibas.ch:8080/testsb/person/_search' -d '
{
"query": {"match_all": {}}, "size": 100, "from": 10
}
'
```

Bedeutung:
- `size` : Anzahl zurückzugebende Treffer
- `from` : Offset

Quelle: https://www.elastic.co/guide/en/elasticsearch/reference/current/_introducing_the_query_language.html

### Exakte Suche nach Autor aufgrund ID

```bash
curl -XGET 'sb-s2.swissbib.unibas.ch:8080/testsb/person/_search' -d '
{
"query": {
"filtered": {
"filter": {
"bool": {
  "must": {"term": {"@id": "http://data.swissbib.ch/person/51119347-fb51-37d9-ba90-af15b9b8aeff"}}
}
}
}
}
}
'
```

### Exakte Suche nach bibliographicResource aufgrund ID

```bash
curl -XGET 'sb-s2.swissbib.unibas.ch:8080/testsb/bibliographicResource/_search' -d '
{
"query": {
"filtered": {
"filter": {
"bool": {
  "must": {"term": {"@id": "http://data.swissbib.ch/resource/091861764"}}
}
}
}
}
}
'
```

### Exakte Suche nach Subject aufgrund ID

```bash
curl -XGET 'sb-s2.swissbib.unibas.ch:8080/gnd/_search' -d '
{
"query": {
"filtered": {
"filter": {
"bool": {
  "must": {"term": {"_id": "http://d-nb.info/gnd/4134999-4"}}
}
}
}
}
}
'
```

Bemerkung: Suchen nach `@id` funktioniert bei `gnd` nicht.

### Exakte Suche nach Subject über beliebiges Feld

```bash
curl -XGET 'sb-s2.swissbib.unibas.ch:8080/gnd/_search' -d '
{"query":{"multi_match":{"fields":["@id"],"type":["cross_fields"],"operator":["and"],"query":"http://d-nb.info/gnd/4134999-4"}}}
'
```

### Autor mit bestimmtem Feld suchen

```bash
curl -XGET 'sb-s2.swissbib.unibas.ch:8080/testsb/person/_search' -d '
{
"query": {"match_all": {}}, "size": 10000, "from": 0
}
' | ppj | grep -A50 -B200 'lsb:dbpNationalityAsLiteral'
```

Mittels `grep` wird nach dem gewünschten Feld gesucht. Es werden auch die 200 vorhergehenden Zeilen (**B**efore), sowie die 50 nachfolgenden Zeilen (**A**fter) ausgegeben. Die Resultate werden abgetrennt mittels einer Zeile mit Inhalt `--`.

Falls die Konsole anschliessend eingefärbt oder sonstwie kaputt ist, kann sie mit `reset` zurückgesetzt werden.


### Multisearch

```bash
curl -XGET 'sb-s2.swissbib.unibas.ch:8080/testsb/person/_msearch' -d '
{"index":"testsb","type":"person"}
{"query":{"multi_match":{"fields":["@id"],"type":["cross_fields"],"operator":["and"],"query":"http://data.swissbib.ch/person/825b0ab5-c490-38e8-af50-4ed444e87b44"}}}
{"index":"testsb","type":"bibliographicResource"}
{"query":{"multi_match":{"fields":["dct:contributor"],"type":["cross_fields"],"operator":["and"],"query":"http://data.swissbib.ch/person/825b0ab5-c490-38e8-af50-4ed444e87b44"}}}
'
```

### Multisearch auf Subjects

```bash
curl -XGET 'sb-s2.swissbib.unibas.ch:8080/gnd/_msearch' -d '
{"index":"gnd","type":"DEFAULT"}
{"query":{"multi_match":{"fields":["@id"],"type":["cross_fields"],"operator":["and"],"query":"http://d-nb.info/gnd/807915-8"}}}
{"index":"gnd","type":"DEFAULT"}
{"query":{"multi_match":{"fields":["@id"],"type":["cross_fields"],"operator":["and"],"query":"http://d-nb.info/gnd/4134999-4"}}}
'
```

### Mehrere Subjects aufgrund ihrer ID suchen

```bash
curl -XGET 'sb-s2.swissbib.unibas.ch:8080/gnd/_search' -d '
{
"query": {
"filtered": {
"filter": {
"in": {
"_id": ["http://d-nb.info/gnd/807915-8", "http://d-nb.info/gnd/4134999-4", "http://d-nb.info/gnd/4134999-4"]
}
}
}
}
}
'
```

### Anzahl Treffer zählen

Der Unterschied besteht in der ersten Zeile (`_count` anstatt `_search`)

```bash
curl -XGET 'sb-s2.swissbib.unibas.ch:8080/gnd/_count' -d '
{
"query": {
"filtered": {
"filter": {
"in": {
"_id": ["http://d-nb.info/gnd/807915-8", "http://d-nb.info/gnd/4134999-4", "http://d-nb.info/gnd/4134999-4"]
}
}
}
}
}
'
```

Quelle: https://www.elastic.co/guide/en/elasticsearch/reference/current/search-count.html

## Ausgabe verschönern

Die Ausgabe kann verschönert dargestellt werden, indem folgendes an die curl-Abfrage angehängt wird:

`| ppj` (dessen Inhalt wir weiter oben definiert haben)

## Beispiel-Autoren

### Autoren mit vielen Infos

- http://data.swissbib.ch/person/4ca699c9-5d74-3a9b-a24d-9d295f34508e (Eric Khoo)
- http://data.swissbib.ch/person/4ca6d8e1-694e-3fea-9cde-bc09a7b7f61c (Johan van der Zande)
- http://data.swissbib.ch/person/51119347-fb51-37d9-ba90-af15b9b8aeff (Jakob Wassermann)
- http://data.swissbib.ch/person/5b590f17-2263-309f-bf3a-6c21e1970ad9 (Juan Vecchi)

### Autor mit Werk mit vielen Ko-Autoren und Name in foaf:name

- http://data.swissbib.ch/person/514ac9b2-4204-3bd1-b7e1-bf6a58d81530 (Cucca)

### Autor mit hinterlegten Themen (Autor mit Werken, die Themen enthalten)
- http://data.swissbib.ch/person/b0f9a499-7578-365d-b947-fb2f8c2ef042 (Shakespeare)