[← Terug naar hoofdpagina](../Main.md)

# Noot inzake het gebruik van AI
[← Terug naar hoofdpagina](../Main.md)

> 🟧🟧🟧⬜ **AI-gebruik · niveau 3 – Gedeeltelijk AI-geschreven** · Tools: Claude · Microsoft Copilot · [Uitleg](ai.md)

# Noot inzake het gebruik van AI

Dit project onderzoekt zelf een AI-taalassistent. We gebruiken AI ook als hulpmiddel bij het werk, en leggen hier open uit hoe. De ontwerpers  blijven verantwoordelijk voor alle keuzes, bevindingen en conclusies.

## Gebruikte tools

| Tool | Waarvoor | Waarvoor niet |
|:---|:---|:---|
| [Claude](https://claude.ai) (Anthropic) | Schrijfondersteuning, structureren van documenten, code en documentatie (o.a. de tijdlijn, de opmaak van de repository en conceptteksten) | Zelf onderzoek uitvoeren of conclusies trekken zonder controle |
| [Microsoft Copilot](https://copilot.microsoft.com) | Nalezen, taalverbetering en kwaliteitscontrole van teksten | Inhoud toevoegen |
| [Wispr Flow](https://wisprflow.ai) | Transcriptie van interviews (spraak naar tekst) | Analyse van de interviews |
| [Figma AI](https://www.figma.com/ai/) | Ondersteuning tijdens het designproces (visuele uitwerking en ideeën) | Ontwerpbeslissingen nemen |

## Rol van de ontwerper

- **Wij** voeren het onderzoek uit: interviews afnemen, prototypes bouwen, testen en keuzes maken.
- **AI** helpt bij formuleren, structureren en controleren. We gebruiken AI-output als eerste versie en niet als bron.
- **Elke tekst wordt door ons nagelezen en aangepast** voor ze in de repository komt. Cijfers en bronnen controleren we zelf.

## Kritische reflectie

AI bespaart tijd bij schrijven en opmaak, maar vraagt voortdurend controle. Een concreet voorbeeld uit dit project: bij een controle van de benchmark bleken enkele totaalscores niet overeen te komen met de deelscores. We hebben ze herberekend en de correctie in de documenten vermeld. AI-tekst kan overtuigend klinken zonder te kloppen, en kan de eigen stem van het team uitwissen. Daarom blijven interviews, observaties en keuzes mensenwerk, en geven we per document aan hoeveel AI erbij betrokken was.

## AI-indicator per document

Bovenaan elk Markdown-bestand staat één regel die het AI-gebruik in dat bestand aangeeft. Het niveau gaat over het **opstellen van de tekst**. Het gebruik van AI als onderzoeksobject (bv. de AI-expert) valt hier niet onder.

| Niveau | Naam | Wat betekent het? | Aandeel AI-tekst |
|:---:|:---|:---|:---:|
| 0 | ⬜ Geen AI | Volledig door ons geschreven | 0% |
| 1 | 🟩 Nagelezen | Wij schreven alles. AI controleerde enkel taal, spelling of consistentie | < 10% |
| 2 | 🟨 AI-ondersteund | AI hielp bij structuur, herformuleren of samenvatten van onze eigen tekst | 10–40% |
| 3 | 🟧 Gedeeltelijk AI-geschreven | AI schreef delen op basis van onze input, bronnen of notities. Wij controleerden en pasten aan | 40–75% |
| 4 | 🟥 Grotendeels AI-geschreven | AI schreef het grootste deel op basis van onze input. Wij controleerden en keurden goed | > 75% |

Volledig AI-gegenereerde tekst zonder menselijke controle komt in dit project niet voor. De percentages zijn een inschatting en geen meting.

### Code om te kopiëren

Plak één regel onder de navigatielink bovenaan het bestand. Pas de tools en het pad naar `ai.md` aan (zie hieronder).

```markdown
> ⬜⬜⬜⬜ **AI-gebruik · niveau 0 – Geen AI** · [Uitleg](ai.md)
> 🟩⬜⬜⬜ **AI-gebruik · niveau 1 – Nagelezen** · Tools: Microsoft Copilot · [Uitleg](ai.md)
> 🟨🟨⬜⬜ **AI-gebruik · niveau 2 – AI-ondersteund** · Tools: Claude · [Uitleg](ai.md)
> 🟧🟧🟧⬜ **AI-gebruik · niveau 3 – Gedeeltelijk AI-geschreven** · Tools: Claude · [Uitleg](ai.md)
> 🟥🟥🟥🟥 **AI-gebruik · niveau 4 – Grotendeels AI-geschreven** · Tools: Claude · [Uitleg](ai.md)
```

Pad naar deze pagina, afhankelijk van waar het bestand staat:


[← Kritische Reflectie](reflectie.md) · [Bijlagen →](bijlagen.md) 
