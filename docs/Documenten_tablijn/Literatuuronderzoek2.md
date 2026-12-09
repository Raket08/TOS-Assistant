[← Methodologie](../methodologie.md) · [Discovery](../discovery.md#deel-3--discovery-fase-2-na-de-pivot-nog-grotendeels-uit-te-voeren)
> 🟩⬜⬜⬜ **AI-gebruik · niveau 1 – Nagelezen** · Tools: Microsoft Copilot · [Uitleg](ai.md)
# Literatuuronderzoek (fase 2)


## 1. Dit thematiekonderzoek is al gedaan

Het onderzoek naar hoe werknemers op de werkvloer taal leren en welke rol technologie daarbij speelt, staat in [Literatuuronderzoek (fase 1)](Literatuuronderzoek.md), samengevat in [Discovery 1.2](../discovery.md#12-literatuuronderzoek). Het is niet bouwspecifiek en blijft dus geldig. Hieronder staat enkel wat nieuw is voor de poetssector: Jobtracker 2.0 en de wetgeving.

## 2. Jobtracker 2.0

Jobtracker 2.0 is de app van Pluxee (Sodexo), de uitgever van de dienstencheques. Huishoudhulpen geven er hun gepresteerde uren mee door. Telefonisch doorgeven kan sinds 1 januari 2025 niet meer: het kan alleen via de app of via het kantoor van de werkgever ([Dienstencheques Vlaanderen](https://dienstencheques.vlaanderen.be/getattachment/c6d6cfc3-65cf-4eb7-bfa2-9a5c19343af4/communicatie-huishoudhulpen.pdf)).

**Wat doet de app?** ([brochure](https://dienstencheques.vlaanderen.be/getattachment/51be9062-a493-49cc-98c5-6c34694a99ea/brochure-app-mobile-job-tracker-2-0-nl.pdf))
- Prestaties invoeren in enkele stappen, ook offline. Pluxee en de werkgever worden automatisch verwittigd.
- Klanten bewaren met naam, telefoonnummer en opmerkingen.
- Papieren cheques scannen om de geldigheid te controleren.
- Prestaties bevestigen of betwisten, en werken voor meerdere bureaus.

**Wat doet ze niet?** In de bronnen staat geen vertaalfunctie en geen manier om met de klant te praten. De app is er in het Engels, Nederlands, Frans en Duits ([App Store](https://apps.apple.com/app/id1501731506)), maar de officiële uitleg voor huishoudhulpen is in het Nederlands.

**Wat betekent dit voor ons?** Poetshulpen moeten dus al een app op hun smartphone gebruiken. Dat staat op gespannen voet met het gsm-verbod tijdens werkuren dat Leen noemde, en dat moeten we nog navragen.

## 3. Wetgeving

*Dit is een overzicht van bronnen,*

### Wetten die niet voor ons gelden (wel voor bureaus en werkgevers)

| Wet | Wat ze regelt | Waarom het ons raakt |
|---|---|---|
| Wet van 20 juli 2001 en KB van 12 december 2001 over dienstencheques ([Vlaanderen.be](https://www.vlaanderen.be/consumentenzaken/vlaamse-dienstencheques/gebruikerszone-in-mijn-burgerprofiel/wettelijke-voorwaarden)) | Erkende ondernemingen, toegelaten taken, arbeidsovereenkomst en uurrooster ([taken](https://www.vlaanderen.be/consumentenzaken/vlaamse-dienstencheques/een-dienstencheque-onderneming-opstarten-en-beheren/vlaamse-dienstencheques-welke-taken-mogen-de-werknemers-uitvoeren), [arbeidsovereenkomst](https://www.vlaanderen.be/consumentenzaken/vlaamse-dienstencheques/een-dienstencheque-onderneming-opstarten-en-beheren/vlaamse-dienstencheques-arbeidsovereenkomst-dienstencheques)) | Bepaalt welke taken en woorden de tool moet dekken. Er is **geen taalvereiste** om aan te werven ([bron](https://www.vlaanderen.be/consumentenzaken/vlaamse-dienstencheques/een-dienstencheque-onderneming-opstarten-en-beheren/vlaamse-dienstencheques-welke-werknemers-mag-u-aanwerven)), dus anderstalige poetshulpen zijn gewoon toegelaten |
| Decreet van 19 juli 1973 over taalgebruik in sociale betrekkingen ([FOD Werkgelegenheid](https://werk.belgie.be/nl/themas/arbeidsovereenkomsten/sluiten-van-de-arbeidsovereenkomst/hoe-een-geldige-3)) | In Vlaanderen moeten arbeidsovereenkomst en verplichte werkdocumenten in het Nederlands | Contract en planning zijn dus in het Nederlands, ook voor wie geen Nederlands kent (onze interpretatie) |

### Wetten die wel voor ons gelden

| Wet | Wat ze zegt | Wat het betekent voor ons |
|---|---|---|
| **AVG / GDPR**, richtsnoeren over spraakassistenten ([EDPB 02/2021](https://www.edpb.europa.eu/system/files/2022-02/edpb_guidelines_202102_on_vva_v2.0_adopted_nl.pdf)) | Spraakgegevens zijn volgens het EDPB inherent biometrisch. Opnames mogen niet langer bewaard worden dan nodig en moeten na de opdracht gewist worden. Gebruikers moeten weten wanneer het toestel luistert | Zo weinig mogelijk opnemen en opslaan. Lokale verwerking helpt. Ook de klant thuis wordt opgenomen, zonder dat die iets getekend heeft |
| **AI Act, artikel 50**, geldt sinds 2 augustus 2026 ([Vlaanderen.be](https://www.vlaanderen.be/digitaal-vlaanderen/nieuws/europese-ai-act-nieuwe-transparantieregels-voor-ai-vanaf-2-augustus-2026)) | Wie met een AI praat, moet dat weten. Een vertaalsysteem valt volgens [Stibbe](https://www.stibbe.com/publications-and-insights/disclosure-obligations-for-interactive-ai) hier niet onder, een gesprekspartner zoals een taalcoach wel | Een AI-taalcoach moet duidelijk zeggen dat het AI is, voor oudere of kwetsbare gebruikers ook via audio |
| **CE-markering**: radioapparatuur (RED), EMC, laagspanning ([Ondernemersplein](https://ondernemersplein.overheid.nl/elektrische-apparaten-toetsen/)) | Een toestel met Bluetooth of wifi heeft CE-markering en een conformiteitsverklaring nodig voor het op de markt komt. Voor slimme toestellen geldt ook cyberbeveiliging, onder de Cyber Resilience Act vanaf 11 december 2027 | Pas relevant bij verkoop. Wel meenemen in de BOM en de kost |

### Het zwaarst voor ons

1. **Stemgegevens (AVG):** het strengste punt, want we nemen stemmen op in andermans woning. We moeten kiezen wat er opgeslagen wordt, hoelang en wie toestemming geeft.
2. **AI-melding:** eenvoudig te regelen als we dat vroeg in het ontwerp meenemen.
3. **CE-markering:** later, maar het bepaalt wat de technische keuzes mogen kosten.

### Nog te controleren

- Of een papieren planning verplicht is (Dienstencheques Vlaanderen, nummer 1700).
- Hoe de klant een prestatie in de app bevestigt.
- Of ons concept onder de vertaalregeling of onder de gesprekspartner-regeling van artikel 50 valt.
- Wat de regels zijn voor het gebruik van een eigen toestel op de werkvloer (arbeidsreglement).

## Bronnen

- Dienstencheques Vlaanderen: [brochure Job Tracker 2.0](https://dienstencheques.vlaanderen.be/getattachment/51be9062-a493-49cc-98c5-6c34694a99ea/brochure-app-mobile-job-tracker-2-0-nl.pdf), [communicatie huishoudhulpen](https://dienstencheques.vlaanderen.be/getattachment/c6d6cfc3-65cf-4eb7-bfa2-9a5c19343af4/communicatie-huishoudhulpen.pdf)
- [Job Tracker 2.0, App Store](https://apps.apple.com/app/id1501731506)
- Vlaanderen.be: [wettelijke voorwaarden](https://www.vlaanderen.be/consumentenzaken/vlaamse-dienstencheques/gebruikerszone-in-mijn-burgerprofiel/wettelijke-voorwaarden), [toegelaten taken](https://www.vlaanderen.be/consumentenzaken/vlaamse-dienstencheques/een-dienstencheque-onderneming-opstarten-en-beheren/vlaamse-dienstencheques-welke-taken-mogen-de-werknemers-uitvoeren), [arbeidsovereenkomst](https://www.vlaanderen.be/consumentenzaken/vlaamse-dienstencheques/een-dienstencheque-onderneming-opstarten-en-beheren/vlaamse-dienstencheques-arbeidsovereenkomst-dienstencheques), [werknemers aanwerven](https://www.vlaanderen.be/consumentenzaken/vlaamse-dienstencheques/een-dienstencheque-onderneming-opstarten-en-beheren/vlaamse-dienstencheques-welke-werknemers-mag-u-aanwerven), [AI Act transparantie](https://www.vlaanderen.be/digitaal-vlaanderen/nieuws/europese-ai-act-nieuwe-transparantieregels-voor-ai-vanaf-2-augustus-2026)
- [FOD Werkgelegenheid, taalgebruik in sociale betrekkingen](https://werk.belgie.be/nl/themas/arbeidsovereenkomsten/sluiten-van-de-arbeidsovereenkomst/hoe-een-geldige-3)
- [EDPB, richtsnoeren 02/2021 over virtuele spraakassistenten](https://www.edpb.europa.eu/system/files/2022-02/edpb_guidelines_202102_on_vva_v2.0_adopted_nl.pdf)
- [Stibbe, disclosure obligations for interactive AI](https://www.stibbe.com/publications-and-insights/disclosure-obligations-for-interactive-ai)
- [Ondernemersplein, veiligheidseisen elektrische apparaten](https://ondernemersplein.overheid.nl/elektrische-apparaten-toetsen/)

[← Redefining the Problem](Redefining_the_Problem.md) · [Benchmarkonderzoek (fase 2) →](Benchmarkonderzoek2.md)
 