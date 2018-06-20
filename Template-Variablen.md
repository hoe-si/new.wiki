Die Template-Variablen sind Stellen in den HTML-Seiten, die durch das Python-Script individuell ersetzt werden können und so unterschiedliche Werte repräsentieren. Sie sind durch "[$" am Anfang und "$]" am Ende gekennzeichnet.

## Template-Variablen:
* _knf_: Kontonummer von (der die Überweisung ausgeht)
* _knt_: Kontonummer zu (der das Geld überwiesen wird)
* _mnt_: Betrag, der überwiesen wird
* _stt_: Status der Überweisung

## Beispiel:
`von KontoNr.:[$knf$]`  
Sieht dann bei der Kontonummer 44569 so aus:  
von KontoNr.:   44569