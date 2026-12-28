# RF Bilkontroll 3 – testprototype

- Bilmerke fra 20-valgslisten eller Annet, separat modellfelt.
- Slett bil fra Åpne/rediger, med bekreftelse. Eksisterende rapporter er historiske øyeblikksbilder og endres ikke.
- To rapportvalg: kontrollrapport uten bilder (standard) og komplett rapport med bilder.
- Rettet `article.images is not iterable` i PDF-generering.
- Rapport uten bilder opprettes uten bildedata i rapportarkivet. Bilder i bilregistreringene beholdes.

**Begrensninger:** Komplett PDF bygges fortsatt i ett steg og kan feile med mange bilder. Separate bildeeksporter og PDF i mindre grupper er ikke implementert. Test bare med fiktive opplysninger. Ta sikkerhetskopi før oppdatering. Ikke slett nettleserdata. PDF-motor krever internett ved første innlasting.
