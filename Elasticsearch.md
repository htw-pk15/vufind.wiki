Im Rahmen des Projekt linked.swissbib.ch wird die Suchmaschine Elasticsearch ([Elasticsearch](https://www.elastic.co/)) verwendet. Auf der virtuellen Maschine für den PK ist Elasticsearch bereits installiert (/usr/local/elasticsearch-1.7.2). Momentan ist die Suchmaschine so konfiguriert, dass Sie beim hochfahren des Systems nicht automatisch gestartet wird. Für den Start muss man in das Verzeichnis /usr/local/elasticsearch-1.7.2/bin wechseln und dort den Befehl /.elasticsearch ausführen.

Im Index der lokalen Suchmaschine sind momentan bereits ca. 300'000 Datensätze von swissbib zu Testzwecken hinterlegt (Indexname testsb). Für das Monitoring der Suchmaschine kann bspw. das Plugin Marvel genutzt werden (lizenzpflichtig, jedoch für Entwicklungszwecke frei nutzbar). Auf der VM ist im Firefox ein Lesezeichen hinterlegt - http://localhost:9200/_plugin/marvel/sense/index.html. Marvel liefert Echtzeitinformationen zum belegten Speicherplatz, Prozessorbelastung, Anzahl der Dokumente in den Indizes usw.). Daneben können über die Komponente Sense bspw. Indizes erstellt und gelöscht werden sowie Abfragen im Datenbestand durchgeführt werden. Für Abfragen wird die queryDSL (Domain Specific Language) genutzt. Detaillierte Informationen hierzu sind unter [Elasticsearch: The Definitive Guide](https://www.elastic.co/guide/en/elasticsearch/guide/master/index.html) zu finden.

**Erstellung Beispieldatensätze/Indexierung mit Elasticsearch**

* Für Transformationen bzw. die Indexierung werden die drei Repositories mfWorkflows, swissbib-metafacture-commands und utilities benötigt (sind auf der VM bereits vorhanden unter /usr/localhost/vufind)  
git clone https://github.com/linked-swissbib/mfWorkflows.git  
git clone https://github.com/linked-swissbib/swissbib-metafacture-commands.git  
git clone https://github.com/linked-swissbib/utilities.git  
* Das notwendige Skript für die Transformation/Indexierung liegt im Verzeichnis /usr/local/vufind/mfWorkflows/src/main/resources/transformation/jsonld/transformation/transformation.flux (dort die Pfadangaben für den Speicherort der MARC21-Datensätze sowie den Ausgabeort anpassen – z.B. /usr/local/vufind/data; für die Indexierung muss noch die Variable esNodes angepasst werden – beim default-System kann localhost:9300 verwendet werden)  
* Für die Wahl zwischen Transformation und Indexierung müssen die Zeilen entsprechend aktiviert bzw. auskommentiert werden (write-esbulk bzw. index-esbulk)  
* Ausführen der Transformation/Indexierung – Wechsel in das Root-Verzeichnis von mfWorkflows (/usr/local/vufind/mfWorkflows) und dann den Befehl ./flux.sh /usr/local/vufind/mfWorkflows/src/main/resources/transformation/jsonld/transformation.flux verwenden  
* Nach dem Schreiben der Datensätze in Dateien müssen ggf. um valide JSON-Dateien zu erhalten (**wichtig für die Gruppe "Visualisierung"**) noch die Headerzeilen entfernt werden. Hierfür ist auf dem System ein Skript vorhanden (/usr/local/utilities/shellscripts/noBulkHeader.sh)  
* Weitere Infos sind ggf. im [Swissbib-Wiki](http://www.swissbib.org/wiki/index.php?title=JSON-LD_workflow_in_Metafacture) zu finden. 

