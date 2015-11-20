## URL für Coverbilder
Zurzeit werden die Coverbilder über die ISN [ISN](https://github.com/htw-pk15/vufind/wiki/Diverses#via-isbn10) (= ISBN/ISSN ohne Bindestriche) aufgerufen, früher geschah dies via [swissbib-ID](https://github.com/htw-pk15/vufind/wiki/Diverses#via-swissbib-id-fr%C3%BChere-vorgehensweise)). 

Die meisten Bilder sind nur in einer Grösse erhältlich (small oder medium oder large). In der Kurztitelanzeige auf der Trefferliste werden die Bilder automatisch als =small angezeigt, auf der Volltitelaufnahme als =medium. Dies führt dazu, dass einige Bilder nicht angezeigt werden („No  image“). Kann keine ISBN10 gefunden werden, wird je nach Mediantyp ein [Media Icon](https://github.com/htw-pk15/vufind/wiki/Diverses#media-icons) angezeigt.

### Via ISN am Beispiel ISBN10
Die URL zu den Coverbildern kann via [https://resources.swissbib.ch/Cover/Show?isn=**XXX**&size=**ZZZ**](#) aufgerufen werden. **XXX** wird dabei durch die 10-stellige ISBN (ISBN10) ohne Leerzeichen oder Bindestriche ersetzt, während **ZZZ** durch eine Grössenangabe (small oder medium oder large) ersetzt wird (z.B. [https://resources.swissbib.ch/Cover/Show?isn=**290244463**&size=**medium**](https://resources.swissbib.ch/Cover/Show?isn=290244463&size=medium)).
Die ISBN10 kann manuell bei swissbib.ch über die Volltitelanzeige eines Mediums in den MARC-Feldern (Tab „Felder“) abgerufen werden: Die ISBN befindet sich im MARC-Feld 020. Die ISBN steht ausserdem auch in der URL der Volltitelanzeige (z.B. [https://www.swissbib.ch/Record/**290244463**](https://www.swissbib.ch/Record/290244463)).  Alternativ kann via Rechtsklick auf das Coverbild das Kontextmenü aufgerufen und die URL für ein Coverbild mit „Grafikadresse speichern“ (je nach Browser auch „Bild-URL speichern“ o.ä.) zwischengespeichert werden.
 
Die ISBN ist ebenfalls in den linked.swissbib-Datensätzen zu finden, und zwar als bibo:isbn10 im type bibliographicResources in den Feldern: "bibo:isbn10": "2800141964".

### Via swissbib-ID (frühere Vorgehensweise)
Die URL zu den Coverbildern kann via [https://resources.swissbib.ch/Cover/Show?isn=**XXX**&size=**ZZZ**](#) aufgerufen werden. **XXX** wird dabei durch die swissbib-ID, während **ZZZ** durch eine Grössenangabe (small oder medium oder large) ersetzt wird (z.B. [https://resources.swissbib.ch/Cover/Show?isn=**290244463**&size=**medium**](https://resources.swissbib.ch/Cover/Show?isn=290244463&size=medium)).
Die swissbib-ID kann manuell bei swissbib.ch über die Volltitelanzeige eines Mediums in den MARC-Feldern (Tab „Felder“) abgerufen werden: Die swissbib-ID befindet sich im MARC-Feld 001 und befindet sich ausserdem auch in der URL der Volltitelanzeige (z.B. [https://www.swissbib.ch/Record/**290244463**](https://www.swissbib.ch/Record/290244463)).  Alternativ kann via Rechtsklick auf das Coverbild das Kontextmenü aufgerufen und die URL für ein Coverbild mit „Grafikadresse speichern“ (je nach Browser auch „Bild-URL speichern“ o.ä.) zwischengespeichert werden.

Diese swissbib-ID ist ebenfalls in den linked.swissbib-Datensätzen zu finden, und zwar als ID im type bibliographicResources in den Feldern
* _id (z.B. _id: [http://data.swissbib.ch/resource/290244463])
* rdfs:isDefinedBy (z.B. rdfs:isDefinedBy: {@id: http://data.swissbib.ch/resource/290244463/about})
* bf:instanceOf (falls vorhanden) (z.B. bf:instanceOf: {@id: http://data.swissbib.ch/work/290244463}).

### Media Icons
Die Media Icons von swissbib.ch befinden sich im Ordner

    /use/local/vufind/httpd/themes/sbvfrd/images/mediaicons

Der Medientyp in linked.swissbib.ch befindet sich im type bibliographicResources unter:
"rdf:type": 
{
    "@id": "http://purl.org/ontology/bibo/Book"
}
