# GEK52 Datenmodellierung

**Name:** Volodymyr Shchyrov  
**Klasse:** 3CHIT
**Katalognummer:** 18  
**Abgabe:** 07.10.26

## Einführung

In der Datenmodellierung wird festgelegt, welche Informationen in einer Datenbank gespeichert werden und wie diese Informationen zusammenhängen. Aus einer nicht technischen Beschreibung wird ein konzeptionelles Datenmodell als Entity-Relationship-Modell (ERM) beziehungsweise Entity-Relationship-Diagramm (ERD) entwickelt.

## Ziele

Aus einer fachlichen Beschreibung werden Objekte, Entitäten, Attribute, Schlüsselkandidaten und Beziehungen erkannt. Daraus entsteht ein konzeptionelles Entity-Relationship-Modell (ERM) beziehungsweise ein Entity-Relationship-Diagramm (ERD) mit Kardinalitäten und Optionalitäten.


## Detaillierte Aufgabenbeschreibung

### Grundanforderungen

#### 1. Data and Tables

Die Spalten und Tabellendefinitionen wurden auf dem Arbeitsblatt eingetragen:

![Lösung Data and Tables](./img/INSY_GK52_1.jpg)



#### 2. Doughnuts

Das Arbeitsblatt wurde ausgefüllt:

_Tabellenname:_ `jelly_filled_donuts_ratings`

![Lösung Doughnuts](./img/Aufgabe2.jpg)


---

#### 3. Richtungssätze

| Objekttypen, Beziehung               | Richtungssätze                                                                                                                                             | Kardinalität, Optionalität (MC-Notation) |
| :----------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------: |
| **Hersteller, Auto, produzieren**    | Ein Hersteller kann einen oder mehrere Autotypen produzieren.<br />Ein Autotyp muss von genau einem Hersteller produziert werden.                          |                **`1:cn`**                |
| **Schiff, Hafen, ankern**            | Ein Schiff kann in keinem, einem oder mehreren Häfen ankern.<br />In einem Hafen kann kein, ein oder können mehrere Schiffe ankern.                        |       **`cn:cm`** _(bzw. `mc:mc`)_       |
| **Lehrer, Gegenstand, unterrichten** | Ein Lehrer kann keinen, einen oder mehrere Gegenstände unterrichten.<br />Ein Gegenstand kann von keinem, einem oder mehreren Lehrern unterrichtet werden. |       **`cn:cm`** _(bzw. `mc:mc`)_       |
| **Mann, Frau, heiraten**             | Ein Mann kann mit keiner oder genau einer Frau verheiratet sein.<br />Eine Frau kann mit keinem oder genau einem Mann verheiratet sein.                    |                **`c:c`**                 |


---

#### 4. Landwirtschaftsbetrieb

##### 4.1 Objekttypen, Attribute und Schlüsselkandidaten

| Objekttyp            | Attribute                                                                                   | Schlüsselkandidat                 |
| :------------------- | :------------------------------------------------------------------------------------------ | :-------------------------------- |
| **Tier**             | Zuchtregisternummer, Name, Geburtsdatum, Schulterhöhe, Gewicht, Tierart (Kuh, Schwein etc.) | **Zuchtregisternummer**      |
| **Futtersorte**      | Bezeichnung, Preis                                                                          | **Bezeichnung**               |
| **Futterhersteller** | Name, Anschrift (Straße, PLZ, Ort), Vertretername, Vertretertelefonnummer                   | **Name**                      |
| **Stall**            | Stallnummer                                                                                 | **Stallnummer**             |
| **Box**  | Boxnummer, Art (für welche Tierart geeignet)                                                | **(Stallnummer, Boxnummer)**  |
| **Belag**            | Bezeichnung (Heu, Sand etc.)                                                                | **Bezeichnung**              |

##### 4.2 Beziehungen

1. `Tier cn:1 Futtersorte (bevorzugt)`: Jedes Tier bevorzugt genau eine Futtersorte (1); eine Futtersorte kann von keinem, einem oder mehreren Tieren bevorzugt werden (cn).
2. `Futtersorte n:1 Futterhersteller (hergestellt_von)`: Ein Hersteller produziert eine oder mehrere Futtersorten (n); jede Futtersorte stammt von genau einem Hersteller (1).
3. `Box n:1 Stall (befindet_sich_in)`: Ein Stall enthält eine oder mehrere Boxen (n); jede Box gehört zu genau einem Stall (1). Identifizierende Beziehung!
4. `Tier c:1 Box (steht_in)`: Ein Tier steht zu einem Zeitpunkt in höchstens einer Box (c); in einer Box steht ein Tier (bzw. bei Gruppenhaltung mehrere Tiere gleicher Art, dann `c:n`).
5. `Box cn:1 Belag (verwendet)`: Jede Box benötigt genau einen Belag (1); ein Belag kann in keiner, einer oder mehreren Boxen gestreut werden (cn).

##### 4.3 ERD nach Chen

Das Chen-Diagramm wird wie folgt gezeichnet:

- **Entitäten (Rechtecke):** `Tier`, `Futtersorte`, `Futterhersteller`, `Stall`, `Belag`.
- **Schwache Entität (Doppelrechteck):** `Box`.
- **Beziehungen (Rauten):**
  - `bevorzugt` zwischen `Tier` (cn) und `Futtersorte` (1)
  - `hergestellt_von` zwischen `Futtersorte` (n) und `Futterhersteller` (1)
  - `steht_in` zwischen `Tier` (c) und `Box` (1)
  - `verwendet` zwischen `Box` (cn) und `Belag` (1)
  - `befindet_sich_in` als **Doppelraute** mit doppelten Linien zwischen `Box` (n) und `Stall` (1)
- **Attribute (Ellipsen):** Schlüsselattribute unterstreichen (`Bezeichnung`, `Name`, `Stallnummer`, Teilschlüssel `Boxnummer`).

![ERD Automobilhersteller nach Chen](./img/TierERD.jpg)

---

#### 5. Automobilhersteller

##### 5.1 Objekttypen, Attribute und Schlüsselkandidaten

| Objekttyp                        | Attribute                                                                  | Schlüsselkandidat                        |
| :------------------------------- | :------------------------------------------------------------------------- | :--------------------------------------- |
| **Kunde**             | Kunden-Nr., Name, Straße, PLZ, Ort, Tel, Fax, E-Mail                       | **Kunden-Nr.**                       |
| **Auftrag**                      | Auftrags-Nr., Auftragsdatum, Rechnungsdatum, Zahlungseingang               | **Auftrags-Nr.**                     |
| **Auftragsposition**  | Positionsnummer, Bestellmenge, Liefertermin                                | **(Auftrags-Nr., Positionsnummer)** |
| **Modell**                       | Modell-Nr., Modell-Bez., Baujahr, Modell-Preis                             | **Modell-Nr.**                      |
| **Bauteil**                      | Bauteil-Nr., Bauteil-Funktion                                              | **Bauteil-Nr.**                     |
| **Zulieferfirma**                | Lieferanten-Nr., Name, Straße, PLZ, Ort, Tel, Fax, E-Mail, Internetadresse | **Lieferanten-Nr.**                  |

_Hinweis zu den Beziehungsattributen im Chen-Modell:_

- `Bestellmenge` und `Liefertermin` sind positionsbezogen und gehören zur schwachen Entität `Auftragsposition`.
- `Stückzahl` hängt an der m:n-Beziehungsraute `besteht_aus` zwischen `Modell` und `Bauteil`.
- `Bauteil-Kosten`, `Lieferzeit` und `Qualitätsklasse` variieren je Zulieferer und Bauteil und hängen daher direkt an der m:n-Beziehungsraute `liefert` zwischen `Bauteil` und `Zulieferfirma`.

##### 5.2 Beziehungen und Kardinalitäten (MC-Notation)

1. `Kunde 1:cn Auftrag (erteilt)`: Ein Kunde kann mehrere Aufträge erteilen (cn); jeder Auftrag gehört zu genau einem Kunden (1).
2. `Auftrag 1:n Auftragsposition (umfasst)`: Ein Auftrag umfasst mindestens eine Position (n); jede Position gehört zu genau einem Auftrag (1). Identifizierende Beziehung (Doppelraute)!
3. `Auftragsposition cn:1 Modell (bezieht_sich_auf)`: Jede Position bestellt genau ein Modell (1); ein Modell kann in keinem oder vielen Aufträgen bestellt werden (cn).
4. `Modell mc:mc Bauteil (besteht_aus)`: Ein Modell besteht aus mehreren Bauteilen; ein Bauteil kann in mehreren Modellen verbaut werden. Attribut an der Raute: **`Stückzahl`**.
5. `Bauteil mc:mc Zulieferfirma (liefert)`: Ein Bauteil kann von mehreren Zulieferern bezogen werden; eine Zulieferfirma kann mehrere Bauteile fertigen. Attribute an der Raute: **`Bauteil-Kosten`**, **`Lieferzeit`**, **`Qualitätsklasse`**.

##### 5.3 ERD nach Chen

Das Chen-Diagramm wird wie folgt gezeichnet:

- **Entitäten (Rechtecke):** `Kunde`, `Auftrag`, `Modell`, `Bauteil`, `Zulieferfirma`.
- **Schwache Entität (Doppelrechteck):** `Auftragsposition`.
- **Rauten mit Beziehungsattributen:**
  - Raute `besteht_aus` (mit Attributellipse `Stückzahl`)
  - Raute `liefert` (mit Attributellipsen `Bauteil-Kosten`, `Lieferzeit`, `Qualitätsklasse`)
- **Identifizierende Beziehung:** Doppelraute `umfasst` zwischen `Auftrag` und `Auftragsposition`.

![ERD Automobilhersteller nach Chen](./img/GK52_5.jpg)

---

## Erweiterte Aufgabe



## Quellen

- [Datenmodellierung 1 – Konzepte, Begriffe](https://github.com/TGM-HIT/insy-exercises/blob/main/docs/sem05/52_Datenmodellierung/Datenmodellierung%201%20-%20Konzepte%2C%20Begriffe.pdf) (Erhard List, TGM)
- [Datenmodellierung 2 – ERM, ERD](https://github.com/TGM-HIT/insy-exercises/blob/main/docs/sem05/52_Datenmodellierung/Datenmodellierung%202%20-%20ERM%2C%20ERD.pdf) (Erhard List, TGM)
