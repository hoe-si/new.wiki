Es gibt nur zwei Tabellen in der Datenbank: _konto_ und _transaktion_:  
folgende Spalten sind vorgesehen:

## konto:
* _kto_: Die Kontonummer, typ int, Primärschlüssel der Tabelle, bei normalen Konten beginnend mit 10000
* _pin_: Die zum Konto gehörende Pin , int, vierstellig, zwischen 1000 und 9999.

Anmerkungen: Die Kontonummern sind damit fünfstellig, die Pin immer vierstellig. Das soll verwechslungen vorbeugen.

## transaktion:
* _tid_: Transaktions-ID, typ int, 10 Stellen, zufallsgeneriert aber primärschlüssel der Tabelle
* _vonkto_ : durch diese Transaktion zu belastendes Konto (kto aus konto)
* _ankto_ : durch diese Transaktion begünstigtes Konto (kto aus konto)
* _betrag_ : Überweisungsbetrag, typ: int (in Centi-Dollar)
* _erledigt_ : boolean, true genau dann, wenn die transaktion durch den zu belastenden bestätigt wurde.
* _zeit_ : timestamp der **Bestätigung**, falls die transaktion bestätigt wurde, sonst der timestamp der Erstellung der noch unbestätigten Transaktion

## logfile:
* _zeit_: Zeitpunkt der gelogten Aktion
* _kto_: Kontonummer, für die der Login durchgeführt wurde
* _erledigt_: boolean- Wert, der darstellt, ob der Login gelungen ist, oder nicht

## gruppen:
* _skto_: Schülerkonto, Primärschlüssel und int
* _gkto_: Gruppen-Konto, int