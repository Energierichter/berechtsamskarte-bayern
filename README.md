# Berechtsamskarte – Erdwärme in Bayern und Norddeutschland

**Stand: Bayern November 2026, Norddeutschland (LBEG) 08.12.2026 – nur für private Zwecke: Keine kommerzielle Nutzung gestattet!**

Interaktive Übersicht der bergrechtlichen Erlaubnisse (Aufsuchung, § 7 BBergG) und Bewilligungen (Gewinnung, § 8 BBergG) auf Erdwärme in Bayern sowie im Zuständigkeitsgebiet des LBEG (Niedersachsen, Schleswig-Holstein, Hamburg, Bremen, Nordsee). Die Seite enthält eine Karte, in der sich Erlaubnisse, Bewilligungen, potenzielle Aufsuchungsfelder (Karte 2008), die eingepasste Karte von 2008, das bayerische Molassebecken mit den Isothermen an der Malm-Oberkante, die emissionshandelspflichtigen Anlagen (ETS) im Molassebecken und andere Bodenschätze ein- und ausblenden lassen, sowie eine durchsuchbare Liste aller Felder.

Die Seite besteht aus einer einzigen Datei (`index.html`) mit eingebetteten Daten und wird über GitHub Pages ausgeliefert.

## Quellenangabe

### Bayern

Copyright und alle Rechte liegen beim Bayerischen Staatsministerium für Wirtschaft, Landesentwicklung und Energie, Referat 86.

- Seite des Ministeriums zu Bergbau und Bergbauberechtigungen: https://www.stmwi.bayern.de/energie/bergbau/
- Shapefiles Erlaubnisse: https://www.stmwi.bayern.de/fileadmin/user_upload/stmwi/Energie/Rohstoffe/Bergbauberechtigungen/Shapefiles-Erlaubnisse.zip
- Shapefiles Bewilligungen: https://www.stmwi.bayern.de/fileadmin/user_upload/stmwi/Energie/Rohstoffe/Bergbauberechtigungen/Shapefiles-Bewilligungen.zip
- Berechtsamskarte von Bayern (PDF): https://www.stmwi.bayern.de/fileadmin/user_upload/stmwi/Energie/Rohstoffe/Bergbauberechtigungen/Bewilligungen_Erlaubnisse.pdf

Verwendet wurden die Shapefiles „Erlaubnis_Bestand_erweitert“ und „Bewilligung_Bestand_erweitert“, Stand November 2026.

### Karte 2008 und potenzielle Aufsuchungsfelder

Karte „Erteilte Erlaubnisse und Bewilligungen für Erdwärme und Kohlenwasserstoffe (KW) in Südbayern“, Stand: 16. Juni 2008, © Bayerisches Staatsministerium für Wirtschaft, Infrastruktur, Verkehr und Technologie, Referat VI/5. Die Nutzungsrechte an der Karte liegen vor.

Die Karte wurde umgerechnet und eingepasst (`karte2008_3857.jpg`, Web-Mercator). Die potenziellen Aufsuchungsfelder sind frühere gewerbliche Erdwärme-Erlaubnisse aus dieser Karte, die heute erloschen sind; sie sind halbautomatisch abgezeichnet und nur näherungsweise lagerichtig (±0,5 bis ±1 km). Schraffiert ist jeweils der Teil, der heute nicht von einer gewerblichen Erlaubnis oder Bewilligung auf Erdwärme belegt ist.

### Molassebecken und Temperaturen (Bayerischer Geothermieatlas)

Datenquelle: Bayerischer Geothermieatlas, Bayerisches Staatsministerium für Wirtschaft, Landesentwicklung und Energie (www.stmwi.bayern.de); Herausgeber der Karten: Bayerisches Landesamt für Umwelt (www.lfu.bayern.de); Fachdaten Temperatur: Leibniz-Institut für Angewandte Geophysik (LIAG). Geobasisdaten der Atlaskarten: DLM 1000, © GeoBasis-DE / BKG 2018. Daten verändert.

- Karte 13 „Malm – Verbreitung, Tiefenlage und Faziesverteilung“, Stand Mai 2022: https://www.stmwi.bayern.de/fileadmin/user_upload/stmwi/Energie/Rohstoffe/Geothermie/GeologieS/2022-10-28_Geologie_Malm.pdf
- Karten 22–32 „Temperaturverteilung in Südbayern, 250 bis 4.500 m unter NHN“, Stand November 2021: https://www.stmwi.bayern.de/energie/erneuerbare-energien/tiefengeothermie/
- Geothermieatlas (PDF, Februar 2024): https://www.stmwi.bayern.de/fileadmin/user_upload/stmwi/publikationen/pdf/2024-02-19_Bayerischer_Geothermieatlas_akt24.pdf

Umriss des Molassebeckens (Verbreitung des Malm), Nordrand der Faltenmolasse und Alpenrand sind aus Karte 13 ausgelesen. Die Isothermen an der Malm-Oberkante (30 bis 150 °C, 10-°C-Schritte) sind eine eigene Ableitung aus der Tiefenlage der Malm-Oberkante und den Temperaturkarten je Tiefenstufe; keine amtliche Karte.

### Molassebecken Baden-Württemberg (HotLime)

HotLime Case Study 1 West: Central Molasse Basin Upper Jurassic carbonate footwall geothermal reservoir (Baden-Wurttemberg part), © Regierungspräsidium Freiburg, Abteilung 9 – Landesamt für Geologie, Rohstoffe und Bergbau (LGRB), 2021. Lizenz: CC BY-NC-ND 4.0 (https://creativecommons.org/licenses/by-nc-nd/4.0/).

- Metadaten: https://metadata.europe-geology.eu/record/basic/60892ecc-19a0-4f1b-97df-74060a010833
- Projekt GeoERA HotLime, gefördert aus dem Programm Horizont 2020 der Europäischen Union (Finanzhilfevereinbarung Nr. 731166)
- Donau zur Begrenzung: Natural Earth (https://www.naturalearthdata.com, gemeinfrei)

Verwendet sind das Temperaturraster an der Oberkante des Oberjura (500 m) und die Verbreitungsfläche des Reservoirs. Gezeigt ist nur der Teil südöstlich der Donau, ohne die Randbereiche, in denen die Oberjura-Oberkante höher als 480 m über NHN liegt. Änderungen: umprojiziert (EPSG:3034 nach Web-Mercator, `temp_bw_3857.png`), in 10-°C-Klassen eingefärbt und zugeschnitten; die Werte selbst sind nicht verändert, Isothermen sind wegen der Lizenz (keine Bearbeitungen) nicht abgeleitet. An der Landesgrenze liegen die HotLime-Temperaturen im Mittel rund 10 °C über den aus dem Bayerischen Geothermieatlas abgeleiteten; die Grenze ist auf der Karte als Quellenwechsel markiert.

### ETS-Anlagen

Quelle: Deutsche Emissionshandelsstelle (DEHSt) im Umweltbundesamt, „Emissionshandelspflichtige Anlagen in Deutschland 2025“ (Stand 02.05.2026), https://www.dehst.de

- Standortadressen: EU-Transaktionsprotokoll (EUTL), Auszug des Projekts ETS-Watch (https://github.com/OSUKED/ETS-Watch)
- Koordinaten: EUETS.INFO, J. Abrell (https://www.euets.info, https://github.com/jabrell/eutl_scraper); einzelne Adressen eigene Recherche, Lage über OpenStreetMap/Nominatim (© OpenStreetMap-Mitwirkende)
- Branchengruppen: Abbildung 5 in „Dekarbonisierung von Prozesswärme – Warum Tiefengeothermie jetzt eine realistische Option darstellt“, Rödl & Partner (2026), in Anlehnung an Ifeu/DLR/ZSW (2010)

Suchraum ist das Molassebecken (Bayern und Baden-Württemberg) plus 10 km. Dargestellt sind 194 Anlagen: 171 im Becken (156 in Bayern einschließlich des malmfreien Bereichs am Landshut-Neuöttinger Hoch, 15 in Baden-Württemberg) und 23 Randstandorte bis 10 km außerhalb. Farbe nach Branche des Betreibers, Kreisfläche nach den Emissionen 2025; Anlagen am selben Standort und in derselben Branche sind zusammengefasst.

### Transmissivität (Gebirgsdurchlässigkeit T/H)

- Linien gleicher Gebirgsdurchlässigkeit T/H (10⁻⁴ bis 10⁻⁷ m/s) und Übergangsbereich zur helvetischen Fazies: HotLime Case Study 1, GeoERA; bayerischer Teil © Bayerisches Landesamt für Umwelt (CC BY 4.0), baden-württembergischer Teil © LGRB (CC BY-NC-ND 4.0). Nur umprojiziert und beschriftet, sonst unverändert.
- Bohrungen mit T/H-Klasse: Bayerischer Geothermieatlas, Abbildung 14 „Gebirgsdurchlässigkeiten (T/H) des Malm-Aquifers im süddeutschen Molassebecken“ (modifiziert nach Birner et al. 2012); Lage über die Stadtsymbole der Abbildung eingepasst (Abweichung unter 0,5 km).

T/H ist die Transmissivität je Meter Mächtigkeit; die Transmissivität einer Bohrung ergibt sich aus T/H mal der erschlossenen Mächtigkeit.

### Abfallverbrennung (nicht im EU-Emissionshandel)

- CO₂-Werte: Umweltbundesamt, Schadstofffreisetzungs- und -verbringungsregister (PRTR), https://thru.de/downloads/ (CSV-Export 2007–2024, Stand 20.03.2026), einschließlich biogenem Anteil, meist Berichtsjahr 2024
- Standorte: VDZ, „Anforderungen an eine CO₂-Infrastruktur in Deutschland“, Düsseldorf 2024, Abbildung 2 (https://www.vdz-online.de/co2-infrastruktur)
- München Nord: PRTR-Wert des Standorts 2024 abzüglich der ETS-Emissionen 2024; Durchsatz laut Abfallbilanz Bayern 2023
- Ulm-Donautal: kein PRTR-Wert; geschätzt aus dem Durchsatz 2024 (Zweckverband TAD laut EUWID) mit 1 t CO₂ je t Abfall wie in der VDZ-Studie

Sonderabfall (GSB Baar-Ebenhausen) und Altholz (Heizkraftwerk Altenstadt) sind gekennzeichnet. Acht kleine Abfallquellen der VDZ-Abbildung ließen sich keiner Anlage zuordnen und sind als leere Rauten gezeigt.

### Norddeutschland

Copyright: LBEG, Stand: 08.12.2026

Erlaubnisse und Bewilligungen © Landesamt für Bergbau, Energie und Geologie, LBEG.
NIBIS® Kartenserver (2010): Erlaubnisse; Bewilligungen. – Landesamt für Bergbau, Energie und Geologie (LBEG), Hannover.

- NIBIS® Kartenserver des LBEG: https://nibis.lbeg.de/cardomap3/
- Bergbauberechtigungen beim LBEG: https://www.lbeg.niedersachsen.de/bergbau/bergbauberechtigungen/bergbauberechtigungen-807.html

Alle Daten wurden für diese Darstellung bearbeitet (umprojiziert, vereinfacht, ausgewertet). Keine amtliche Darstellung, ohne Gewähr.

Hintergrundkarte: © OpenStreetMap-Mitwirkende (https://www.openstreetmap.org/copyright).
