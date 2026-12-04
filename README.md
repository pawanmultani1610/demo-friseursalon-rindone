# Friseursalon Carmela Rindone – Demo-Website

Unverbindlicher **Demo-Entwurf** einer einseitigen Website für Friseursalon Carmela Rindone (Friseursalon) in Neulußheim. **Keine** offizielle Website des Betriebs.

**Live-Vorschau:** https://pawanmultani1610.github.io/demo-friseursalon-rindone/

## Design
Luxe Editorial in Schwarz und Champagner-Gold: Cormorant Garamond (Serif, kursiv) + Manrope, warm gegradete Bilder.

- Cinematic Hero mit Ken-Burns-Zoom, Letterbox-Intro, Filmkorn und Vignette
- Preloader, Split-Text-Headlines, Scroll-Reveals und Parallax (GSAP + ScrollTrigger), Smooth Scroll (Lenis)
- Animierter Bewertungszähler, Marquee-Band
- Wochenplan mit Hervorhebung des heutigen Tages und Live-Status (Europe/Berlin)
- Mobile Anruf-Leiste; `prefers-reduced-motion` wird respektiert (keine Animationen, alle Inhalte sichtbar)
- Sprachumschalter DE / EN / IT / TR (clientseitig, ohne Übersetzungs-API)
- Preisliste aus `SITE_CONFIG` („Preis auf Anfrage“ als Platzhalter)
- Google-Bewertungen: echte Note + Anzahl, „Bewertung schreiben“ & „Alle Bewertungen auf Google“
- Schwebender WhatsApp-Button – **Platzhalter**, da nur Festnetznummer bekannt
- Termin-Demo in 3 Schritten (Leistung → Tag → Uhrzeit) mit Übergabe an WhatsApp/Telefon, Platz für Calendly/Planity-Widget
- Gutschein-Bereich (Platzhalter)
- Foto-Slots für echte Bilder des Betriebs

## Fakten (öffentlich recherchiert)
- Adresse: Sankt-Leoner-Straße 40, 68809 Neulußheim
- Telefon: 06205 2568771
- Google-Bewertung: 5,0 (10 Bewertungen, Stand Dezember 2026)
- Öffnungszeiten: laut Google-Profil
- Quellen: Google-Maps-Eintrag, Stadtschlau

Keine erfundenen Preise, Bewertungen oder Teamnamen. Mit „Platzhalter“ markierte Inhalte (Impressum, Datenschutz, ggf. Leistungen/Preise) müssen vom Inhaber ergänzt werden.

## Bildnachweise (IMAGE-LICENSES)
Alle Fotos sind **gemeinfreie Symbolbilder** unter [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/deed.de) – gefunden über [Openverse](https://openverse.org) (Filter: CC0 / Public Domain) bzw. [Wikimedia Commons](https://commons.wikimedia.org). Sie liegen lokal in `assets/` (kein Hotlinking). Es sind **keine Aufnahmen des Betriebs**; die Quellbilder sind teils nur ~1000 px breit und wurden für den Hero hochskaliert.

| Datei | Titel | Urheber | Lizenz | Quelle |
|---|---|---|---|---|
| `assets/hero.jpg` | Hairdresser fixing bride's hair | unbekannt (rawpixel, gemeinfrei) | CC0 1.0 (Public Domain Dedication) | https://www.rawpixel.com/image/5922241/photo-image-public-domain-hand-wedding |
| `assets/g1.jpg` | Free woman getting haircut photo | unbekannt (rawpixel, gemeinfrei) | CC0 1.0 (Public Domain Dedication) | https://www.rawpixel.com/image/5924894/photo-image-public-domain-person-woman |
| `assets/g2.jpg` | Hair salon | unbekannt (rawpixel, gemeinfrei) | CC0 1.0 (Public Domain Dedication) | https://www.rawpixel.com/image/5919224/hair-salon-free-public-domain-cc0-photo |

## Anpassen
Am Anfang der `index.html` steht ein `SITE_CONFIG`-Block (WhatsApp-Nummer, E-Mail, Google-Place-ID, Buchungs-Widget, Instagram-Posts, Fotos, Preisliste). Übersetzungen (EN/IT/TR) liegen in `assets/i18n.js`.

## SEO & Recht
- `noindex,nofollow` auf allen Seiten und `robots.txt` mit `Disallow: /` – solange es ein Demo ist (Anleitung zum Freischalten in `robots.txt`).
- Title/Description, Open Graph, `LocalBusiness`-JSON-LD (Name, Adresse, Telefon, Koordinaten, Öffnungszeiten), `sitemap.xml`.
- `impressum.html` und `datenschutz.html` sind **Vorlagen, keine Rechtsberatung** – Felder in [eckigen Klammern] ausfüllen und prüfen lassen.

## Technik
Statisches HTML/CSS/JS, keine Build-Schritte. Externe Ressourcen: Google Fonts, GSAP 3.12.5 + ScrollTrigger und Lenis über jsDelivr, OpenStreetMap-Karte.
