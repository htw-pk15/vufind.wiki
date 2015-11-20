### URL für Coverbilder

## Via ISBN10
Die URL zu den Coverbildern kann via [https://resources.swissbib.ch/Cover/Show?isn=**XXX**&size=**ZZZ**](#) aufgerufen werden. **XXX** wird dabei durch die 10-stellige ISBN (ISBN10) ohne Leerzeichen oder Bindestriche ersetzt, während **ZZZ** durch eine Grössenangabe (small oder medium oder large) ersetzt wird (z.B. [https://resources.swissbib.ch/Cover/Show?isn=**290244463**&size=**medium**](https://resources.swissbib.ch/Cover/Show?isn=290244463&size=medium)).
Die ISBN10 kann manuell bei swissbib.ch über die Volltitelanzeige eines Mediums in den MARC-Feldern (Tab „Felder“) abgerufen werden: Die ISBN befindet sich im MARC-Feld 020. Die ISBN steht ausserdem auch in der URL der Volltitelanzeige (z.B. [https://www.swissbib.ch/Record/**290244463**](https://www.swissbib.ch/Record/290244463)).  Alternativ kann via Rechtsklick auf das Coverbild das Kontextmenü aufgerufen und die URL für ein Coverbild mit „Grafikadresse speichern“ (je nach Browser auch „Bild-URL speichern“ o.ä.) zwischengespeichert werden.
 
Diese swissbib-ID ist ebenfalls in den linked.swissbib-Datensätzen zu finden, und zwar als ID im type bibliographicResources in den Feldern
* _id (z.B. _id: [http://data.swissbib.ch/resource/290244463])
* rdfs:isDefinedBy (z.B. rdfs:isDefinedBy: {@id: http://data.swissbib.ch/resource/290244463/about})
* bf:instanceOf (falls vorhanden) (z.B. bf:instanceOf: {@id: http://data.swissbib.ch/work/290244463}).

# Via swissbib-ID (frühere Vorgehensweise)


Momentanes Problem: Die meisten Bilder sind nur in einer Grösse erhältlich (small oder medium oder large). In der Kurztitelanzeige auf der Trefferliste werden die Bilder automatisch als =small angezeigt, was dazu führt, dass einige Bilder nicht angezeigt werden („No  image“) – analog auf der Volltitelaufnahme aber mit =medium. => Antwort von Basel für eine mögliche Lösung für dieses Problem steht noch aus.