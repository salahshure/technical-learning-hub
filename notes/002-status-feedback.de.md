## KNX-Statusmeldungen von Befehlen trennen

Ein häufiger KNX-Fehler ist, dieselbe Gruppenadresse sowohl für einen Befehl als auch für dessen Statusmeldung zu verwenden. In einem kleinen Test mag das funktionieren, aber Visualisierung, Logik und Fehlersuche werden dadurch schnell schwieriger.

Sauberer ist es, sie zu trennen:

- `1/1/1` — Deckenleuchte Wohnzimmer, Schaltbefehl
- `1/1/2` — Deckenleuchte Wohnzimmer, Statusmeldung

Der Wandschalter oder die Visualisierung sendet den Befehl an `1/1/1`. Der Aktor meldet den tatsächlichen Ausgangszustand auf `1/1/2`.

Diese Trennung ist wichtig, wenn mehr als ein Gerät dieselbe Leuchte steuern kann. Die Statusadresse sollte zeigen, was der Aktor wirklich tut, statt nur den letzten Tastendruck zu wiederholen. Außerdem wird die Diagnose in der ETS klarer: Man erkennt, ob das Problem beim Befehl, beim Aktor oder auf dem Rückmeldeweg liegt.
