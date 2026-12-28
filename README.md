# RF Bilkontroll 1.0
Separat PWA for revisors fysiske kontroll av bruktbillager. Lagre kontroll, registrer biler uten antall, og knytt bilder av salgsplakat, bil og ekstra bilder til hver bil. Registreringsnummer og VIN er valgfrie. Pris er valgfri. Kontrollretning beholdes.

## Publisering
Opprett et **eget** GitHub-repository, eksempelvis `rf-bilkontroll`, og last opp de fem filene i roten. Aktiver GitHub Pages fra `main` / `(root)`. Ikke last dem opp i `rf-varetelling`, som er en annen app.

## Viktig
- Testprototype. Ikke bruk reelle kundeopplysninger før sikkerhet og lagring er vurdert.
- Kontroller og bilder lagres lokalt i IndexedDB på enheten, uten synkronisering. Ta sikkerhetskopi jevnlig. Nettleserdata kan slettes av operativsystem eller bruker.
- PDF-generering bruker html2pdf.js lastet fra CDN ved første bruk og krever da internett. Offline PDF er ikke garantert. Deling bruker telefonens Web Share API; Outlook velges manuelt. Appen sender ikke selv og bekrefter ikke levering.
- Rapporter lagres som HTML i lokalt rapportarkiv og gjøres om til PDF ved deling/nedlasting. Test PDF-innhold og sidebrudd ved mange biler/bilder.
- Bilder skaleres ned for å spare plass; originale bilder bevares ikke i appen.
- OCR og strekkoder er fjernet.
