# RF Bilkontroll 4 – testprototype

- Bilmerke fra 20-valgslisten eller Annet, separat modellfelt.
- Slett bil fra Åpne/rediger, med bekreftelse. Eksisterende rapporter er historiske øyeblikksbilder og endres ikke.
- To rapportvalg: kontrollrapport uten bilder (standard) og komplett rapport med bilder.
- Rettet `article.images is not iterable` i PDF-generering.
- Rapport uten bilder opprettes uten bildedata i rapportarkivet. Bilder i bilregistreringene beholdes.

**Begrensninger:** Komplett PDF bygges fortsatt i ett steg og kan feile med mange bilder. Separate bildeeksporter og PDF i mindre grupper er ikke implementert. Test bare med fiktive opplysninger. Ta sikkerhetskopi før oppdatering. Ikke slett nettleserdata. PDF-motor krever internett ved første innlasting.

## Endringer i 4
- Registreringsnummer, VIN, bilmerke og modell gjøres om til store bokstaver ved registrering og lagring.
- PDF får nederst en linje med dato og klokkeslett for faktisk PDF-produksjon. Denne vises nederst etter rapportinnholdet, ikke nødvendigvis som bunntekst på hver side.
