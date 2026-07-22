# Supparent

**Der ehrliche Grundpreis für Nahrungsergänzung** — Preisvergleich normalisiert auf den tatsächlichen Wirkstoffgehalt, nicht auf die Packung.

> ⚠️ **Status: Pre-Launch.** Alle Produktdaten sind derzeit **Demonstrationsdaten** — Preise, EANs und Händlerangaben sind nicht real. Die Wirkstoff-Formen, Qualitäts-Einordnungen und Elementaranteile sind recherchiert und belastbar.

## Was Supparent anders macht

„400 mg Magnesiumcitrat" enthalten nur ~16 % elementares Magnesium. Ein Packungspreis-Vergleich belohnt deshalb systematisch die falschen Produkte. Supparent rechnet jeden Preis auf **€ pro Einheit echten Wirkstoffs** um (mg elementar, g EPA+DHA, KBE …) und macht so vergleichbar, was Hersteller-Deklarationen verschleiern.

- **Tier-System (A/B/C)** je chemischer Form — Bioverfügbarkeits-Qualität, getrennt vom Preis. Ein billiges Oxid gewinnt bei uns kein Ranking gegen ein Bisglycinat, ohne dass man den Unterschied sieht.
- **Bewusste Ausschlüsse:** Wirkstoffe, bei denen ein mg-Vergleich irreführend wäre (Ashwagandha: Withanolid-Standardisierung 1,5–35 %; Kelp: extrem schwankender Jodgehalt), fehlen absichtlich — mit offener Begründung im Tool.
- **Keine Sterne, keine „beste Wahl"-Siegel, keine Einnahme-Empfehlungen.** Die Sortierung nach Grundpreis ist das einzige Urteil.

## Wie wir ranken — und wie wir verdienen (werden)

**Ranking:** ausschließlich nach Grundpreis innerhalb der gewählten Filter. Keine bezahlten Platzierungen, keine gesponserten Produkte, kein Einfluss von Provisionen auf die Reihenfolge — technisch nicht vorgesehen, nicht nur versprochen.

**Monetarisierung (geplant):** Affiliate-Links zu Händlern, klar als Werbung gekennzeichnet. Die Provisionshöhe hat **keinen** Einfluss auf Ranking oder Auswahl; Händler ohne Partnerprogramm werden trotzdem gelistet. Affiliate-Produktfeeds sind zugleich unsere Datenquelle — sie liefern tagesaktuelle Preise mit Zeitstempel, was einen ehrlichen Preisvergleich überhaupt erst wartbar macht.

**Kein Tracking:** keine Cookies, keine Analytics, kein localStorage. Die Seite ist statisch.

## Technik

Eine einzelne HTML/CSS/JS-Datei ohne Framework, ohne Laufzeit-Abhängigkeiten. Geplant: ein minimaler Build-Step (Node-Skript), der aus der Wirkstoff-Datenbank statische Seiten pro Wirkstoff generiert (SEO), sowie Feed-Synchronisation per GitHub Actions.

## Beitragen

Produkte zu bestehenden Wirkstoffen können direkt im Tool erfasst werden („Beitragen") — der Modus erzeugt schema-korrektes JSON inkl. EAN-Prüfziffern-Validierung für einen Pull Request. Neue Wirkstoffe laufen bewusst über die Maintainer, weil jede Aufnahme eine Vergleichbarkeits-Prüfung braucht.

## Lizenz

MIT — siehe [LICENSE](LICENSE).
