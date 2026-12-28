# RF Bilkontroll 2

Endring fra 1.0: Bilmerke er nå en nedtrekksliste med 20 merker fra FINNs korte filterliste, samt «Annet bilmerke» med fritekst. Modell er eget fritekstfelt. Begge er valgfrie og lagres i samme lokale IndexedDB som tidligere versjon. PDF viser merke og modell samlet.

**Publisering:** Ta sikkerhetskopi i eksisterende app. Last opp alle fem filene i det eksisterende GitHub-prosjektet `rf-bilkontroll`, i roten av `main`, og velg Commit changes. Ikke slett nettleserdata.

**Begrensninger:** Testprototype. Lokal lagring på én enhet uten synkronisering; PDF-motor lastes fra CDN ved første gangs bruk; e-post sendes via telefonens delemeny, ikke automatisk. Bruk fiktive data under testing. Eldre bilposter beholder fritekst-modellen, og kan få valgt bilmerke ved redigering.
