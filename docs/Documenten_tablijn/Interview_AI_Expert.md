[← Methodologie](../methodologie.md) · [Discovery](../discovery.md#16-ai-onderzoek)
> 🟩⬜⬜⬜ **AI-gebruik · niveau 1 – Nagelezen** · Tools: Microsoft Copilot · [Uitleg](ai.md)
# Interview - Orphée De Clercq
 
## Context
 
Orphée De Clercq is associate professor aan UGent (LT3). Ze onderzoekt onder meer taaltechnologie, AI in onderwijs, automatische schrijfevaluatie, taalverwerving en human-centered AI.
 
## Doel van het interview
 
Feedback verzamelen over:
 
- het gebruik van AI voor taalverwerving;
- de haalbaarheid van een lokaal AI-systeem;
- de integratie van AI binnen onderwijs- en leeromgevingen;
- mogelijke valkuilen en risico's;
- architecturale keuzes voor mijn project;
- de rol van AI als taalcoach en leerondersteuner.
 
## Kernpunten uit de antwoorden
 
- AI is vandaag zeer vloeiend in gesproken taal, in het gebruik van de juiste termen en in het verwerken van dialecten. Daarom wordt het vaak gebruikt om sneller een taal te leren.
- Ook lichtere modellen kunnen dit waarschijnlijk. Kleine modellen moeten wel getraind worden op de vakterminologie, terwijl de grote online modellen die al kennen.
- Kleine modellen hallucineren nog vaak, omdat ze met één model zonder controle werken. Bij een standalone toestel kan dat een probleem worden.
- Nieuwere modellen laten meerdere agents elkaar controleren, waardoor hallucinaties sterk dalen. Op taalvlak komen ze minder voor dan bij complexe taken zoals besturing of wiskunde.
- Lokale AI is momenteel sterk genoeg voor taalondersteuning.
 
---
 
## Vraag 1
 
**<font color="#ecbb77">AI wordt nu heel vaak door mensen gebruikt om taal te leren door ertegen te spreken en een nepgesprek te voeren met AI. Hoe effectief is dit volgens u als taalkundige om een taal aan te leren of specifieke terminologieën?</font>**
 
> AI is tegenwoordig heel vloeiend in gesproken taal, in het gebruik van de juiste termen en ook in het herkennen en verwerken van dialecten. Daarom wordt het vaak gebruikt als hulpmiddel om sneller een taal te leren.
>
> Minder zware modellen kunnen dit waarschijnlijk ook. Rond de 5 miljoen parameters zou al goed kunnen zijn om de juiste taal aan te leren. *(Te controleren: een model van 5 miljoen parameters is erg klein; mogelijk is 5 miljard bedoeld.)*
>
> De grootste modellen op het internet kennen sowieso de meeste vaktermen. Kleinere modellen moet je misschien zelf trainen met de juiste termen van het vak, zodat ze die kunnen gebruiken en er correct op kunnen antwoorden.
 
### Doorvragen
 
- Welke toepassingen blijken het meest effectief?
- Welke rol spelen LLM's zoals ChatGPT?
- Wat zijn de grootste kansen voor de komende jaren?
- Leidt AI volgens het huidige onderzoek effectief tot betere leerresultaten?
 
### Projectlink
 
- Welke functionaliteit zou zeker aanwezig moeten zijn in een AI-taalcoach?
 
---
 
## Vraag 2
 
**<font color="#ecbb77">Waar maakt AI vandaag de grootste fouten? Zijn er nog grote problemen met hallucinaties, ook bij niet-complexe taken?</font>**
 
> Bij kleine modellen zijn er nog veel hallucinaties, ook omdat ze met maar één agent werken: één model zonder controlemodellen. Als je met een standalone toestel wilt werken, kun je daar dus problemen mee krijgen.
>
> De nieuwere modellen van nu gebruiken meerdere agents die samenwerken en elkaar controleren. Daardoor zijn er veel minder hallucinaties, al bestaan ze nog. Bij complexere dingen zoals besturing of wiskunde komen er meer hallucinaties voor; taalkundig komen ze minder voor.
>
> Er kan wel een "hallucinatie" in zitten van verkeerd taalgebruik dat andere mensen ook constant gebruiken. *(De laatste zin van het transcript is onduidelijk: "Dus op zich is dat misschien zoals je een verkeerde taal gebruikt voor sommige doelen einde." Niet verder geïnterpreteerd.)*
 
### Doorvragen
 
- Hoe vaak komen zulke fouten voor?
- Hoe kan een gebruiker feedback controleren?
- Welke vorm van kwaliteitscontrole zou u aanbevelen?
 
---
 
## Vraag 3
 
**<font color="#ecbb77">Is local AI momenteel sterk genoeg voor taalondersteuning?</font>**

> Ja, voor basisfunctionaliteiten wel. Lokale AI kan bijvoorbeeld taalvoorspellingen doen en eenvoudige taalondersteuning bieden. Zodra je echter extra functies wilt toevoegen, zoals het opzoeken van woorden, het verwerken van specifieke terminologie of het raadplegen van uitgebreide kennisbronnen, schiet lokale AI vaak tekort. In die gevallen is een verbinding met het internet of toegang tot krachtige servers meestal nog noodzakelijk.
>
> Ook voor meer geavanceerde toepassingen, zoals videoverwerking of beeldherkenning, is lokale AI doorgaans niet krachtig genoeg. Wanneer foto's of videobeelden geanalyseerd moeten worden, zijn extra rekenkracht en gespecialiseerde modellen vaak vereist om betrouwbare resultaten te behalen. 
Dus voor uw project raad ik wel aan om Cloud AI te gebruiken. Je kan het makkelijk met je GSM verbinden en het zo doen. 
 

 
### Doorvragen
 
- Hoe ver staan lokale modellen tegenover cloudmodellen?
- Wanneer zou u local AI aanraden?
- Welke beperkingen ziet u vandaag nog?
- Hoe economisch haalbaar is het om een lokaal model te maken met de benodigde hardware?
 
### Projectlink
 
- Welke onderdelen van mijn systeem kunnen lokaal draaien en zijn economisch haalbaar?
 
---
 
## Projectspecifieke vragen
  
**Vraag 1.** Welke functie zou u onmiddellijk toevoegen?
Ik zou, zoals u hebt voorgesteld in uw project, zeker met AI werken, want dat gaat de moeilijkheidsthrampel zeker verlagen voor gebruikers. 
 
**Vraag 2.** Wat zou uw belangrijkste advies zijn voor de verdere ontwikkeling van dit project?
Zorg ervoor dat je een goede basis hebt voor het product waar je je AI in gaat steken. 
---
 
## Extra na interview
 

 
---
 
## Bronnen
 
- [Orphée De Clercq, LT3 (UGent)](https://www.lt3.ugent.be/people/orphee-de-clercq/)
- [Orphée De Clercq, Vaia expert](https://www.vaia.be/nl/experts/orphee-de-clercq)
- [MaTIAS: Machine Translation to Inform Asylum Seekers](https://research.flw.ugent.be/en/projects/matias-machine-translation-inform-asylum-seekers)
- [FLEMBENCH leaderboard (LT3)](https://flembench.lt3.ugent.be/leaderboard/)
 


[← Persona's](Persona's.md) · [Prototyping Wave 1 →](Prototyping_Wave_1.md)
