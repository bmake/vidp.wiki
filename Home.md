# Wiki für Videoplattform fbwTube

fbwTube basiert auf OntoWiki und Site Extension. Hier dient OntoWiki als Backend für die Videoplattform, womit Daten eingpflegt und durch SPARQL angefragt werden können. Site Extension dient dazu, diese Daten zu den Videovorlesungen Sinnvoll darzustellen. In dem Repository befinden sich die relevanten Daten zu Site Extension.

## Seitenstruktur

Unter `vidp_test/vidp/types/` befinden sich die 2 Hauptteile der Webseite:

1. `vidp_test/vidp/types/videoLectureList`: Hier befinden sich alle relevanten Dateien zur Hauptseite von fbwTube ([Video Vorlesungen](https://fbwtube.th-brandenburg.de/OntoWiki/fbwTube/VideoVorlesungen.html)).
Auf dieser Seite werden alle Videovorlesungen gelistet, gefiltert und gesucht.

2. `vidp_test/vidp/types/videoLecture`: Hier befinden sich alle relevanten Dateien zur Detailseite von fbwTube, also für eine spezifische Videovorlesung ([AHPM](https://fbwtube.th-brandenburg.de/OntoWiki/fbwTube/VideoVorlesung.html?id=https%3A%2F%2Fbmake.th-brandenburg.de%2Fvide%23AHPM)). Auf dieser Seite wird die jeweilige Videovorlesung im Detail dargestellt.

## Queries

Queries werden in einer phtml-Datei geschrieben und durch den Aufruf einer anderen phtml ausgeführt.

**Zum Beispiel:**

```
<?php $videoLectureCountQuery =  'PREFIX vidp: <https://bmake.th-brandenburg.de/vidp#>
                                  PREFIX schema: <https://schema.org/>
                                  PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
                                  SELECT DISTINCT count(?videoLectures) AS ?VLC
                                  WHERE 
                                  {
                                     ?videoLectures a vidp:VideoLecture .
                                  }';
      $videoLectureCount = $this->querylist($videoLectureCountQuery, 'vidp/types/videoLectureList/videoLectureCount.phtml');
?>
```
