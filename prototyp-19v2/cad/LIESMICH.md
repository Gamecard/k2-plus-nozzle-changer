# CAD-Daten Prototyp 19 v2

**English summary:** CAD data of prototype 19 v2 (alpha, not built, not tested). `K2-Prototyp19v2.sc` is the native
SolidCraft model with full feature history, `K2-Prototyp19v2.step.zip` the same assembly as STEP (AP242), `stl/` the
printed parts. Third-party reference models (original carriage, rail, motor, fans, camera, hotend, head board …) are not
included. Instead the model contains our own simplified replicas modelled from measured dimensions (names ending in
`_Nachbau`, `TZ_…`): carriage, rail, X beam, belt, motor, part-cooling fan, Cartographer, laser module, bed camera,
probe plate, and a Bambu-style hotend with adapter, PTFE piece and microswitch at slots 0, −62 and +62. Not included:
the original head board, the original K2 hotend at slot 124 (only adapter and our own parts), the wire clip of the
silicone sock and the belt ends. The replicas are simplified and are not the original parts.

## Dateien

| Datei | Inhalt |
|---|---|
| `K2-Prototyp19v2.sc` | Modell in SolidCraft (erstellt mit Version 0.45.0, zuletzt gespeichert mit 0.51.2) mit vollständiger Entstehungsgeschichte; 2522 Merkmale, 660 Körper, baut ohne Fehler |
| `K2-Prototyp19v2.step.zip` | dieselbe Baugruppe als STEP (AP242), gepackt; entpackt etwa 140 MB |
| `stl/` | die neun Druckteile (PA-CF) als STL, in Einbaulage – zum Drucken selbst ausrichten |
| `fertigung/K2-Prototyp19v2_Fertigung_ohne_Gewinde.step.zip` | dieselbe Baugruppe als STEP **ohne eingeschnittene Gewinde** (glatte Kernlöcher), für Fräser und CAM; entpackt etwa 60 MB |
| `fertigung/gewindeliste.csv` | die 92 Gewindebohrungen: Teil, Gewindegröße, Kernloch-Ø und ein Punkt auf der Bohrungswand (mm, Modellkoordinaten); Trennzeichen Semikolon, Dezimalkomma |
| `einzeln/` | die Baugruppe in Teilen als STEP (gepackt, ohne eingeschnittene Gewinde, Teile in Einbaulage): Kopf ohne Platine und Patrone, Kopfplatine, Patrone mit Hotend, Ablage mit drei Patronen, Extruder, nachgebaute Kaufteile, Hotend, Adapter |

## Was im Modell fehlt und warum

Zum Konstruieren wurden Bezugsmodelle von Teilen des Druckers und von Kaufteilen benutzt, die nicht aus diesem Projekt
stammen. Sie dürfen hier nicht mitveröffentlicht werden und sind aus dem Modell entfernt. An ihrer Stelle enthält das Modell
**eigene, vereinfachte Nachbauten in den gemessenen Maßen** (Namen mit `_Nachbau` bzw. `TZ_…`):

- Linearwagen, Schiene, X-Träger und Riemen
- Motor, Bauteillüfter, Cartographer, Lasermodul, Bettkamera, Messplatte
- Hotend der Bambu-Bauform (`TZ_…`: Düse, Heatbreak, Heizblock, Silikonsocke, Heizleitungen, Fühler) samt Adapter
  (`Adapter_A1_TZ2_Nachbau`), PTFE-Stück und Mikroschalter an den Plätzen 0, −62 und +62 (Endung `_P-62`, `_P62`)

Weiterhin nicht enthalten:

- Original-Kopfplatine des Druckers (nur als Größenvergleich benutzt)
- Original-K2-Hotend am Platz 124 (dort nur Adapter und eigene Teile)
- Drahtclip der Silikonsocke, Riemenenden

Hinweise zu den Nachbauten:

- Sie sind vereinfacht: Lüfterschaufeln gerade, Gewinde der Düse glatt, Fenster der Messplatte nur auf etwa 0,25 mm genau,
  Messplatte unten 0,2 mm ausgespart.
- Genauer als zuvor nachgebaut: Heizleitungen (Ø 0,35 mm, gebogen; je 2,4 mm³), Fühlerleitung (flache Platte mit zwei
  Ummantelungen, in die die Heizleitungen eingesteckt sind; ein Körper `TZ_Fuehler`), Mikroschalter (Gehäuse mit zwei
  Querbohrungen) und Silikonsocke (Wände, Boden, Fenster, Deckel mit Öffnung; Hülle auf etwa 0,06 mm, Fasen und Rundungen
  unter 0,3 mm fehlen, Volumen etwa 1 % unter dem Bezugsteil, ohne Drahtclip). Bohrbilder von Lüfter und Messplatte
  sitzen auf den Schraubenachsen; die vier Schrauben der Messplatte überschneiden sich gleich stark (je etwa 5,4 mm³,
  Gewindesitz).
- Die Nachbauten sind eingefärbt (Motor dunkelgrau, Wagen, Schiene und Messplatte Stahl, X-Träger und Adapter Alu natur,
  Riemen und Lüfter schwarz, Düse und Laser Messing, Silikonsocke und Heizleitungen rot, Fühler und PTFE weiß).
- Der Riemen-Nachbau überschneidet den X-Träger um etwa 125 mm³ und den Kopfrahmen um etwa 15 mm³, weil der Riemen im
  Modell 1,92 mm höher liegt als in seinem Soll-Netz (offener Punkt).
- Düse und Heizblock überschneiden sich um etwa 42 mm³ je Platz (Gewindesitz, gewollt).

Die Lage der übrigen fehlenden Teile ergibt sich aus den Aufnahmen im Modell (Bohrbilder, Taschen, Kanäle) und aus den
Bildern in `../bilder/`.

## Hinweise zum Modell

- Koordinaten: X quer zum Kopf, Y nach hinten, Z nach oben; Maße in Millimetern.
- Die Kopfplatine ist als STEP ohne Leiterbahnen eingefügt (Stand Fassung 10); die Stecker stammen aus der
  KiCad-Bibliothek.
- Kabel sind als Rohre modelliert. Die dünnen Stücke am Stecker (Ø 1,2 mm) stehen für eine Lage nebeneinander
  liegender Einzellitzen, nicht für ein rundes Bündel. Kabel mit „ANNAHME“ im Namen haben einen angenommenen Abgang am Gerät.
- Körper mit `PRUEF_`, `TEST_` oder `PK19_Grenze` im Namen sind Prüf- und Bauraumkörper, keine Bauteile.
- `Kettenhalter_PA-CF` ist die Kabelführung zum Drucker (Stand 29.11.2026); `PRUEF_Kette_…` sind Platzhalter für das Ende der
  Kabelkette, `Kabel_Kopfleitung_…` angenommene Leitungen.
- Gewinde: In 92 Bohrungen ist das metrische Gewinde als Geometrie eingeschnitten (Merkmale `GW_…`, `KR_Gewinde_…`); die
  Schrauben selbst sind glatte Zylinder. Bei Schrauben in Kaufteilen und Einsätzen ohne Kernloch im Modell fehlt es.
- Die Gewindestangen der Messplatte (`DIN976_M3x73_…`) sitzen 4,0 mm tief im Kopfrahmen (vorher 2,5 mm).
- Die vier Patronenplätze (`…_P-62`, ohne Zusatz, `…_P62`, `…_P124`) sind Kopien derselben Patrone.
