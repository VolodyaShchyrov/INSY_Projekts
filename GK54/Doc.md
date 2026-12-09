# GEK54 Logische Modellierung

**Name:** Volodymyr Shchyrov  
**Klasse:** 3CHIT
**Katalognummer:** 18  
**Abgabe:** 18.11.26

## Einführung

Das ERD ist für nicht technische Personen sehr anschaulich, um dieses jedoch in ein vollständiges logisches Datenbankmodell umwandeln zu können ist noch ein weiterer Schritt notwendig.

## Ziele

Es wird versucht ein ERD mittels wenigen Regeln in ein vollständiges Relationenmodell umzuwandeln. Das Relationenmodell kann dann einfach in ein SQL Create-Script überführt werden.

## Detaillierte Aufgabenbeschreibung

### Grundanforderungen
Erstelle aus dem ERD aus GEK52 Datenmodellierung Landwirtschaftsbetrieb und Automobilhersteller ein RM und in weiterer Folge ein SQL Create-Script. Halte dich an die 7 Regeln aus Datenmodellierung 3 - RM. Das Skript soll keine Fehler werfen, auch nicht bei wiederholten ausführen, sollte das Ergebnis immer das selbe sein. Füge testweise halbwegs sinnvolle Werte in jede Tabelle ein.

# Teil 1: RM aus ERD erstellen

![ERD_Tier](./img/TierERD.jpg)

### 1. Landwirtschaftsbetrieb


| RM |
| :--- |
| **stall**(<u>stallnum</u> ) |
| **futterhersteller**(<u>name</u>, anschrift, vertretername, vertretertelefonnummer) |
| **futtersorte**(<u>bezeichnung</u>, *futterhersteller.name < not null >*, preis) |
| **belag**(<u>bezeichnung</u>) |
| **box**(*stall.stallnummer < not null >*, <u>boxnummer</u>, art, *belag.bezeichnung*) |
| **tier**(<u>zuchtregisternummer</u>, tierart, name, geburtsdatum, gewicht, *futtersorte.bezeichnung*, *box.stallnummer < not null >*, *box.boxnummer < not null >*) |

![ERD_Automobilhesrteller](./img/GK52_5.jpg)

### 2. Automobilhersteller

| RM |
| :--- |
| **kunde**(<u>kunden_nr</u>, name, strasse, plz, ort, email, fax, tel) |
| **auftrag**(<u>auftrags_nr</u>, *kunde.kunden_nr < not null >*, auftragsdatum, rechnungsdatum, zahlungseingang) |
| **modell**(<u>modell_nr</u>, modell_bez, baujahr, modell_preis) |
| **auftragsposition**(<u>*auftrag.auftrags_nr*, pos_nr</u>, *modell.modell_nr < not null >*, bestellmenge, liefertermin) |
| **zulieferfirma**(<u>zulieferer_nr</u>, name, strasse, plz, ort, email, fax, tel, internetadresse) |
| **bauteil**(<u>bauteil_nr</u>, *modell.model_nr < not null >*, stueckzahl) |
| **lieferung**(<u>*zulnr: zulieferfirma.zulieferer_nr*</u>, <u>*baunr: bauteil.bauteil_nr*</u>) |



# Teil 2: SQL Script aus RM erstellen

``` SQL



   -- DATENBANK 1: landwirtschaftsbetrieb_sv

DROP DATABASE IF EXISTS landwirtschaftsbetrieb_sv;
CREATE DATABASE landwirtschaftsbetrieb_sv;
USE landwirtschaftsbetrieb_sv;

CREATE TABLE stall(
    stallnum INT PRIMARY KEY
);

CREATE TABLE futterhersteller(
    name VARCHAR(255) PRIMARY KEY,
    anschrift VARCHAR(255),
    vertretername VARCHAR(255),
    vertretertelnum INT
);

CREATE TABLE futtersorte(
    bezeichnung INT PRIMARY KEY,
    name VARCHAR(255),
    preis INT,
    CONSTRAINT fk_futtersorte_hersteller
        FOREIGN KEY (name) REFERENCES futterhersteller(name)
        ON UPDATE CASCADE ON DELETE RESTRICT
);

CREATE TABLE belag(
    bezeichnung INT PRIMARY KEY
);

CREATE TABLE box(
    stall INT,
    boxnummer INT PRIMARY KEY,
    art VARCHAR(255),
    bezeichnung INT,
    CONSTRAINT fk_box_stall
        FOREIGN KEY (stall) REFERENCES stall(stallnum)
        ON UPDATE CASCADE ON DELETE RESTRICT,
    CONSTRAINT fk_box_belag
        FOREIGN KEY (bezeichnung) REFERENCES belag(bezeichnung)
        ON UPDATE CASCADE ON DELETE RESTRICT
);

CREATE TABLE tier(
    zuchtregnum INT PRIMARY KEY,
    tiarart VARCHAR(255),
    name VARCHAR(255),
    geburtdt INT,
    gewicht INT,
    bezeichnung INT,
    stallnum INT,
    box INT,
    CONSTRAINT fk_tier_futtersorte
        FOREIGN KEY (bezeichnung) REFERENCES futtersorte(bezeichnung)
        ON UPDATE CASCADE ON DELETE RESTRICT,
    CONSTRAINT fk_tier_stall
        FOREIGN KEY (stallnum) REFERENCES stall(stallnum)
        ON UPDATE CASCADE ON DELETE RESTRICT,
    CONSTRAINT fk_tier_box
        FOREIGN KEY (box) REFERENCES box(boxnummer)
        ON UPDATE CASCADE ON DELETE RESTRICT
);

/* TEST */
DELETE FROM tier;
DELETE FROM box;
DELETE FROM belag;
DELETE FROM futtersorte;
DELETE FROM futterhersteller;
DELETE FROM stall;

INSERT INTO stall (stallnum) VALUES
(101),
(102);

INSERT INTO futterhersteller (name, anschrift, vertretername, vertretertelnum) VALUES
('AgroAg GmbH', 'Musterstraße 1, 1010 Wien', 'Hans Müller', 12345678),
('BioFutters AG', 'Dorfstraße 5, 4020 Linz', 'Anna Schmidt', 87654321);

INSERT INTO futtersorte (bezeichnung, name, preis) VALUES
(1, 'AgroAg GmbH', 45),
(2, 'BioFutters AG', 60);

INSERT INTO belag (bezeichnung) VALUES
(10),
(20);

INSERT INTO box (stall, boxnummer, art, bezeichnung) VALUES
(101, 1, 'Einzelbox', 10),
(101, 2, 'Gruppenbox', 20),
(102, 3, 'Quarantänebox', 10);

INSERT INTO tier (zuchtregnum, tiarart, name, geburtdt, gewicht, bezeichnung, stallnum, box) VALUES
(1001, 'Kuh', 'Berta', 20210515, 650, 1, 101, 1),
(1002, 'Rind', 'Max', 20220810, 520, 2, 101, 2),
(1003, 'Kuh', 'Bella', 20230101, 480, 1, 102, 3);

SELECT * FROM stall;
SELECT * FROM futterhersteller;
SELECT * FROM futtersorte;
SELECT * FROM belag;
SELECT * FROM box;
SELECT * FROM tier;


-- DATENBANK 2: automobilhersteller_sv

DROP DATABASE IF EXISTS automobilhersteller_sv;
CREATE DATABASE automobilhersteller_sv;
USE automobilhersteller_sv;

CREATE TABLE kunde(
    kunden_nr INT PRIMARY KEY,
    name VARCHAR(255),
    strasse VARCHAR(255),
    plz VARCHAR(20),
    ort VARCHAR(255),
    email VARCHAR(255),
    fax VARCHAR(50),
    tel VARCHAR(50)
);

CREATE TABLE auftrag(
    auftrags_nr INT PRIMARY KEY,
    kunden_nr INT NOT NULL,
    auftragsdatum DATE,
    rechnungsdatum DATE,
    zahlungseingang DATE,
    CONSTRAINT fk_auftrag_kunde
        FOREIGN KEY (kunden_nr) REFERENCES kunde(kunden_nr)
        ON UPDATE CASCADE ON DELETE RESTRICT
);

CREATE TABLE modell(
    modell_nr INT PRIMARY KEY,
    modell_bez VARCHAR(255),
    baujahr INT,
    modell_preis DECIMAL(10, 2)
);

CREATE TABLE auftragsposition(
    auftrags_nr INT,
    pos_nr INT,
    modell_nr INT NOT NULL,
    bestellmenge INT,
    liefertermin DATE,
    PRIMARY KEY (auftrags_nr, pos_nr),
    CONSTRAINT fk_pos_auftrag
        FOREIGN KEY (auftrags_nr) REFERENCES auftrag(auftrags_nr)
        ON UPDATE CASCADE ON DELETE RESTRICT,
    CONSTRAINT fk_pos_modell
        FOREIGN KEY (modell_nr) REFERENCES modell(modell_nr)
        ON UPDATE CASCADE ON DELETE RESTRICT
);

CREATE TABLE zulieferfirma(
    zulieferer_nr INT PRIMARY KEY,
    name VARCHAR(255),
    strasse VARCHAR(255),
    plz VARCHAR(20),
    ort VARCHAR(255),
    email VARCHAR(255),
    fax VARCHAR(50),
    tel VARCHAR(50),
    internetadresse VARCHAR(255)
);

CREATE TABLE bauteil(
    bauteil_nr INT PRIMARY KEY,
    model_nr INT NOT NULL,
    stueckzahl INT,
    CONSTRAINT fk_model_nr
        FOREIGN KEY (model_nr) REFERENCES modell(modell_nr)
        ON UPDATE CASCADE ON DELETE RESTRICT
);

CREATE TABLE lieferung(
    zulnr INT,
    baunr INT,
    PRIMARY KEY (zulnr, baunr),
    CONSTRAINT fk_zulnr
        FOREIGN KEY (zulnr) REFERENCES zulieferfirma(zulieferer_nr)
        ON UPDATE CASCADE ON DELETE RESTRICT,
    CONSTRAINT fk_baunr
        FOREIGN KEY (baunr) REFERENCES bauteil(bauteil_nr)
        ON UPDATE CASCADE ON DELETE RESTRICT
);

-- Kunden
INSERT INTO kunde (kunden_nr, name, strasse, plz, ort, email, fax, tel) VALUES
(1, 'Müller GmbH',       'Hauptstrasse 12',   '1010', 'Wien',      'office@mueller.at',   '+43 1 5551230', '+43 1 5551234'),
(2, 'Huber & Söhne',     'Ringstrasse 5',     '4020', 'Linz',      'info@huber-soehne.at', NULL,           '+43 732 667788'),
(3, 'Autohaus Bauer',    'Bahnhofplatz 3',    '8010', 'Graz',      'kontakt@bauer-auto.at','+43 316 112233','+43 316 445566'),
(4, 'Schneider KG',      'Gartenweg 21',      '5020', 'Salzburg',  'sales@schneider.at',   '+43 662 998877','+43 662 998800'),
(5, 'Wagner Fahrzeuge',  'Industriestrasse 8','6020', 'Innsbruck', 'wagner@fahrzeuge.at',  NULL,           '+43 512 334455');

-- Modelle
INSERT INTO modell (modell_nr, modell_bez, baujahr, modell_preis) VALUES
(101, 'Stadtflitzer S1',  2023, 14990.00),
(102, 'Familienkombi K2', 2024, 27500.00),
(103, 'Sport Coupé C3',   2024, 38900.00),
(104, 'Geländewagen G4',  2022, 45200.00),
(105, 'Elektro E5',       2025, 33800.00);

-- Aufträge
INSERT INTO auftrag (auftrags_nr, kunden_nr, auftragsdatum, rechnungsdatum, zahlungseingang) VALUES
(1001, 1, '2025-01-10', '2025-01-15', '2025-01-30'),
(1002, 2, '2025-02-03', '2025-02-08', '2025-02-25'),
(1003, 3, '2025-03-12', '2025-03-18', NULL),
(1004, 1, '2025-04-01', '2025-04-05', '2025-04-20'),
(1005, 4, '2025-05-14', '2025-05-20', NULL),
(1006, 5, '2025-06-02', NULL,         NULL);

-- Auftragspositionen
INSERT INTO auftragsposition (auftrags_nr, pos_nr, modell_nr, bestellmenge, liefertermin) VALUES
(1001, 1, 101, 5,  '2025-02-10'),
(1001, 2, 102, 2,  '2025-02-20'),
(1002, 1, 103, 1,  '2025-03-15'),
(1003, 1, 104, 3,  '2025-04-30'),
(1003, 2, 105, 2,  '2025-05-10'),
(1004, 1, 102, 4,  '2025-05-25'),
(1005, 1, 105, 6,  '2025-07-01'),
(1006, 1, 101, 10, '2025-08-15'),
(1006, 2, 103, 2,  '2025-08-30');

-- Zulieferfirmen
INSERT INTO zulieferfirma (zulieferer_nr, name, strasse, plz, ort, email, fax, tel, internetadresse) VALUES
(1, 'MotorTech AG',      'Werkstrasse 1',    '4600', 'Wels',     'info@motortech.at',  '+43 7242 1110', '+43 7242 1111', 'www.motortech.at'),
(2, 'Reifen Express',    'Gummiweg 7',       '3100', 'St. Pölten','sales@reifen-express.at', NULL,   '+43 2742 2222', 'www.reifen-express.at'),
(3, 'ElektroParts GmbH', 'Technikerstrasse 9','1210','Wien',     'office@elektroparts.at','+43 1 3330', '+43 1 3331',   'www.elektroparts.at'),
(4, 'Karosserie Plus',   'Blechgasse 4',     '8700', 'Leoben',   'kontakt@karosserie-plus.at', NULL, '+43 3842 4444', 'www.karosserie-plus.at'),
(5, 'GlasWerk Tirol',    'Glasstrasse 15',   '6300', 'Wörgl',    'info@glaswerk.at',   NULL,           '+43 5332 5555', 'www.glaswerk.at');

-- Bauteile (jedes gehört zu genau einem Modell)
INSERT INTO bauteil (bauteil_nr, model_nr, stueckzahl) VALUES
(201, 101, 4),   -- Reifen
(202, 101, 1),   -- Motor
(203, 102, 1),   -- Motor
(204, 102, 5),   -- Sitze
(205, 103, 1),   -- Sportmotor
(206, 103, 2),   -- Spoiler
(207, 104, 4),   -- Offroad-Reifen
(208, 104, 1),   -- Karosserie
(209, 105, 1),   -- Batterie
(210, 105, 1);   -- Elektromotor

-- Lieferung (n:m Zulieferer <-> Bauteil)
INSERT INTO lieferung (zulnr, baunr) VALUES
(1, 202), (1, 203), (1, 205),
(2, 201), (2, 207),
(3, 209), (3, 210), (3, 205),
(4, 208), (4, 206), (4, 204),
(5, 204), (5, 208),
(1, 210);

SELECT * FROM kunde;
SELECT * FROM auftrag;
SELECT * FROM modell;
SELECT * FROM auftragsposition;
SELECT * FROM zulieferfirma;
SELECT * FROM bauteil;
SELECT * FROM lieferung;
```



## Quellen
* "Microsoft Office Lens";  [Android](https://play.google.com/store/apps/details?id=com.microsoft.office.officelens&hl=de_AT&gl=US), [iPhone](https://apps.apple.com/at/app/microsoft-office-lens-pdf-scan/id975925059)
* "Online PDF Editor"; zuletzt besucht 2021-08-06; [pdffiller](https://www.pdffiller.com/de/)
* "flightdatabase"; tgm Projekteserver; [flightdatabase](https://projekte.tgm.ac.at/phpmyadmin/index.php) (user: *flightdata* pw: *IbelieveIcanfly*)
* "SQL Tutorial"; w3cschools; zuletzt besucht 2022-08-01; [w3cschools.com](https://www.w3schools.com/sql/)
* "Datenmodellierung 3 - RM"; GitHub; Erhard List; zuletzt besucht 2024-08-12; [online](https://github.com/TGM-HIT/insy-exercises/blob/main/docs/sem05/54_Logische_Modellierung/Datenmodellierung%203%20-%20RM.pdf)
* "Data definition language"; GitHub; Dominik Höbert; zuletzt besucht 2024-08-12; [online](https://github.com/TGM-HIT/insy-exercises/blob/main/docs/sem05/54_Logische_Modellierung/Data%20definition%20language.pdf)
* "SQL UPDATE Statement"; w3cschools; zuletzt besucht 2022-08-04; [online](https://www.w3schools.com/sql/sql_update.asp)
* "SQL DELETE Statement"; w3cschools; zuletzt besucht 2022-08-04; [online](https://www.w3schools.com/sql/sql_delete.asp)
* "FOREIGN KEY Constraints"; MySQL 8.0 Reference Manual; zuletzt besucht 2022-11-08; [online](https://dev.mysql.com/doc/refman/8.0/en/create-table-foreign-keys.html)