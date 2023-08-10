# Willkommen - don't panic

ich wenn ich den Code in englischer Sprache verfasse, möchte die die Doku und das WIKI in deutsch verfassen. 

Es gibt heute eine Menge Möglichkeiten ganze Webseiten bei Google Translator in Echtzeit zu übersetzen.

Insofern kann jeder diese Seite bei [Google-Übersetzer](https://github-com.translate.goog/Chartwalker/Volarodeo?_x_tr_sl=de&_x_tr_tl=en&_x_tr_hl=de&_x_tr_pto=wapp)
in deutsch oder auch jeder anderen Sprache ansehen.

## Quick-Log

* Volarodeo ist gerade im Aufbau, also bitte ich noch um etwas Geduld bis wenigstes 10% der endgültigen Funktionalität für die Version 0.2 realisiert sind und dann gibt es eine entsprechende MINOR-Version.

* Kompiliert wird die Software mit `./configure.sh` und dann `make`. `source ./configure.sh`. Autoconf und anderer Krampf, der einem schnell über den Kopf wächst, wird hier nicht eingebaut. Das Script `./configure.sh` liest Systemvariablen und vordefinierte Anfangzustände aus und erzeugt günstige Startwert, optimale Parameter und default Werte, da dann die Anwendung überschreiben kann, aber erstmal wohldefiniert startet.

Die Bezeichner sind von links (abstrakt und allgemein) nach rechts (konkret und detailiert) geordnet und kommentiert. Aus diese Weise ergibt sich bei alphabetischer Soriterung auch eine sachliche Ordnung. 

Die `./configure.sh` baut auch zwei Files ein `./src/config.mk` welches in alle Makefiles und ein `./src/config.h` was in alle Toplevel-Headerfiles eingebunden wird und die Plattformabhängigkeiten behandelt, die die glib nicht klären kann, also falls überhaupt mal Probleme auftreten sollten. Die Header-Files werden durch das Makefile in das spätere include-Verzeichnis kopiert.

Außerdem wird nebenbei das spec-File für die yast/rpm-Welt und das `snapcraft.yaml` für die snap/deb-Welt erzeugt. 

Sollte es notwendig werden irgend etwas plattformabhäniges anzupassen, dann nur in der `./configure.sh` und dies bewirkt die Änderungen an allen Stellem im Quelltextbaum und wenn nicht ist es meine Aufgabe die Quellen so anzupassen, daß die `./configure.sh` diese Unterschiede genau nur dort behandelt wo es notwendig ist und nicht global. Die fertige Anwendung steht dann im `./install` Ordner und kann dann mit tar und gzip gepackt werden.

* Am 11.08.23 habe ich das `./configure.sh` erheblich erweitert und werde dies in die anderen Projekte später ebenso einbauen, aber erstmal hat dieses Projekt hier Vorrang und alle Neuigkeiten werden auch hier erstmal eingebaut und getestet.

* Bis es eine vorzeigbare, getestete GUI gibt können schon durchaus noch 4 Wochen ins Land gehen, da ich wegen den nervigen "Tokens" mir Lust gründlich vergangen war überhaupt irgendwas in der opensource-Welt zu machen. Inzwischen ist der Wutanfall abgeklungen, aber gut 2 Jahre Stillstand hat es verursacht - nicht mein Problem.

* Das erste was gebaut wird ist ein Positionsgrößenrechner und ein Reportkonverter. Ersteres ist klar - es berechent aus Vola und Kassenstand eine optimale Positionsgröße, später auch mit Auswertung von Charts und Echtzeitdaten. Der Reportkonverter erzeugt einen MT4-ähnlichen Report aus einer CSV-Datei und wandelt sie um in html oder pdf.

*  Bei Anregungen und Wünschen sich einfach melden.

