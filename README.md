# Koffie Register

Eenvoudige koffie-app als PWA: registreer zakken bonen, koppel er brouwsels aan en houd je voorraad en smaakbeoordelingen bij.

## Gebruik

Open de app in je browser. Gegevens worden lokaal in de browser opgeslagen (localStorage).

**Als app installeren (aanbevolen):**

- **Android (Chrome)**: open de app-URL → menu ⋮ → *Toevoegen aan beginscherm* → *Installeren*. De app verschijnt als icoon en werkt ook offline.
- **iPhone (Safari)**: open de app-URL → deelknop → *Zet op beginscherm*.
- **Computer (Chrome/Edge)**: installatie-icoontje in de adresbalk.

Offline werken en het app-icoon worden mogelijk gemaakt door `manifest.webmanifest` en de service worker (`sw.js`).

- **Bonen / Zakken**: zak registreren met inhoud in gram, branddatum, herkomst, enz.
- **Brouwsels**: kies geregistreerde bonen, noteer methode, dosering, water, ratio en beoordeling.
- **Statistieken**: verbruik per zak en gemiddelde beoordeling per boon.
