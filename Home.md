# RSL Momentum Screener – Benutzerhandbuch

**Relative Stärke nach Levy (RSL)** · Version 1.0

Dokumentation: <https://github.com/contensys/trading-tools-rsl-docs/tree/release/1.0.0>

> **Haftungsausschluss:** Dieses Tool dient ausschließlich Bildungs- und Forschungszwecken.
> Es stellt **keine Anlageberatung** dar, und es werden keine Anlageempfehlungen gegeben.
> Die Entwickler sind keine Finanzberater und übernehmen keine Verantwortung für finanzielle
> Entscheidungen oder Verluste, die aus der Nutzung dieses Tools resultieren. Konsultieren Sie
> immer einen professionellen Finanzberater, bevor Sie Anlageentscheidungen treffen.

## 1. Überblick und Zweck

Der **RSL Momentum Screener** ist ein Desktop-Programm, mit dem Sie US-Aktien mit besonders
starker oder besonders schwacher **relativer Stärke** im Vergleich zu ihrem gleitenden
Durchschnitt (SMA) auffinden können. Grundlage ist die **Relative Stärke nach Levy (RSL)**.

Das Tool durchsucht die Aktien der großen US-Indizes **S&P-500**, **NASDAQ-100** und
**Dow Jones**, berechnet für jede Aktie das Verhältnis von Kurs zu gleitendem Durchschnitt und
zeigt die stärksten (bzw. schwächsten) Werte als Rangliste an:

- **Top 10** – die zehn Basiswerte mit der höchsten relativen Stärke
- **Positionen 11–20** – die nächsten zehn Werte der Rangliste

**Filter Kriterien**  

- Der letzte **Schlußkurs** muss höher als der konfigurierte SMA sein. (Bei Abwärtstrend, niedriger) 
- Die **Marktkapitalisierung** ist gerößer als 50 Mrd US$
- Der Basiswert muss in den oben genannte **Indexes primär gelistet** sein
- Der RSL-Wert des Basiswertes muss in den **Top 50 des Indexes** liegen (oder dessen konfigurierter Wert). Mehr Details hierzu finden sie im Kapitel "Strategie richtig anwenden".


Diese Seite ist gerade am entstehen.  
Die Dokumentation finden sie zwischenzeitlich im
[README](/contensys/trading-tools-rsl-docs/).

