## Eine saubere KNX-Gruppenadressstruktur

Eine Gruppenadresse lässt sich leichter pflegen, wenn ihre Struktur drei Fragen beantwortet:

1. **Wo?** — Etage oder Bereich
2. **Welche Funktion?** — Beleuchtung, Beschattung, Heizung, Status
3. **Welches Objekt?** — die konkrete Leuchte, der konkrete Behang oder Raum

Beispiel mit einer dreistufigen Struktur:

- `1/1/1` — Erdgeschoss / Beleuchtung / Deckenleuchte Wohnzimmer, Schalten
- `1/1/2` — Erdgeschoss / Beleuchtung / Deckenleuchte Wohnzimmer, Status
- `1/2/1` — Erdgeschoss / Beschattung / Behang Wohnzimmer, Auf/Ab
- `1/2/2` — Erdgeschoss / Beschattung / Behang Wohnzimmer, Stopp/Schritt

Befehls- und Statusadressen nebeneinander zu halten, macht ETS-Projekte leichter lesbar, einfacher zu diagnostizieren und besser übergabefähig. Das genaue Schema ist weniger wichtig, als es konsequent zu verwenden und im Projekt zu dokumentieren.
