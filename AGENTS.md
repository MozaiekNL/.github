# MozaiekNL/.github — instructies voor agents

Deze repo richt de GitHub-org MozaiekNL in: de org-pagina (`profile/README.md`), de handleiding voor bouwers (`CONTRIBUTING.md`), het README-template, het aanmeldformulier en het plan. Alle tekst is Nederlands, warm en kort.

## Achtergrond

Vrijwilligers bouwen tools voor kerk Mozaiek, maar die staan op privé-accounts. Als iemand stopt, weet niemand waar het staat. Het doel is overzicht en continuïteit met bijna geen onderhoud, want er zijn weinig mensen.

## Genomen besluiten

- **Eerst code en repo's, later accounts en hosting.** Centrale hosting betekent ook centraal toegangsbeheer, en dat is nu niet haalbaar. Bouwers mogen voorlopig hun eigen hosting gebruiken, mits de README zegt waar het draait en onder wiens account.
- **De README's zijn het register.** Elke repo begint met het blok "Over deze tool" (`docs/tool-readme-template.md`). Daarnaast is er een tabel in `profile/README.md`. Geen spreadsheet en geen portal.
- **Aanmelden gaat via een issue-formulier** (`.github/ISSUE_TEMPLATE/nieuwe-tool.yml`).
- **Twee org-eigenaren.** Wie dat worden, is nog open.
- Wat met IT moet worden afgestemd (M365-accounts, subdomeinen, Cloudflare-account van de kerk, wachtwoordkluis, AVG), staat in `docs/vragen-voor-it.md`. Ewout coördineert IT en heeft het DNS van mozaiek.nl in beheer. Dat lossen we nu niet op.

## Context

- De kerk gebruikt M365. Vrijwilligers krijgen vaak een Mozaiek-e-mailadres.
- **Grow** (`MozaiekNL/Grow`) is de eerste tool en het voorbeeld. Het is een statische Vite/React-site op Cloudflare, zonder persoonsgegevens. Ewout en Maikel/Mikael hebben toegang.
- Deze repo moet publiek zijn, anders toont GitHub de org-pagina en het formulier niet.

## Open punten

- In Grow's README staan nog velden op "onbekend": team en contactpersoon, URL, Cloudflare-account, kosten. De naam van de bouwer moet nog bevestigd worden.
- Twee org-eigenaren aanwijzen.
- Bekende andere tools opsporen en laten aanmelden.
- Fase 2 met IT (zie `docs/plan.md`).

## Regels

- Houd het minimaal. Voeg geen processen, CI of tools toe die onderhoud vragen, tenzij daarom gevraagd wordt.
- Commit niet tenzij de gebruiker het vraagt.
