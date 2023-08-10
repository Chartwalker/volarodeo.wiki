# Willkommen - dont panic

ich wenn ich den Code in englischer Sprache verfasse, möchte die die Doku und das WIKI in deutsch verfassen. Es gibt heute eine Menge Möglichkeiten ganze Webseiten bei Google Translator in Echtzeit zu übersetzen.

Insofern kann jeder die Seite bei https://github-com.translate.goog/Chartwalker/Volarodeo?_x_tr_sl=de&_x_tr_tl=en&_x_tr_hl=de&_x_tr_pto=wapp
in deutsch oder jeder anderen Sprache ansehen.

## Quick-Log

* Volarodeo ist gerade im Aufbau

* Kompiliert wird die Software mit `./configure.sh` und dann `make`. `source ./configure.sh` baut zwei Files ein `config.mk` welches in alle Makefile und ein `config.h` was in alle Quelltexte eingebunden wird und die Plaformabhängigkeiten behandelt, falls welche auftreten sollten. Außerdem wird das spec-File für dir rpm-Welt und das snapyaml für die deb-Welt erzeugt. Sollte es notwendig werden irgend plattformabhäniges anzupassen, dann nur in der `./configure.sh` und dies bewirkt die Änderungen an allen Stellem im Quelltestbaum und wenn nicht ist es meine Aufgabe die Quellen so anzupassen, daß die `./configure.sh` diese Unterschiede genau nur dort behandelt wo es notwendig ist und nicht global.

* Am 11.08.23 habe ich das `./configure.sh` erheblich erweiter und werde die in die anderen Projekte ebenso einbauen, aber erstmal hat dieses Projekt hier Vorrang und alle Neuigkeiten werden auch hier erstmal eingebaut.

* Bis es eine vorzeigbare, getestete GUI gibt können schon durchaus 4 Wochen ins Land gehen.

* Das erste was gebaut wird ist ein Positionsgrößenrechner und ein Reportkonverter. Ersteres ist klar - es berechent aus Vola und Kassenstand eine optimale Positionsgröße, später auch mit Auswertung von Charts. Der Reportkonverter erzeugt einen MT4-ähnlichen Report aus einer CSV-Datei und wandelt sie um in html oder pdf.

*  Bei Anregungen und Wünschen sich einfach melden.

