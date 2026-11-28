# Plan: vrijwilligerstools bij Mozaiek

## Het probleem

Vrijwilligers bouwen steeds vaker kleine tools voor de kerk. Die staan op hun eigen accounts en draaien bij hun eigen hosting. Stopt iemand, dan weten we niet wat er bestaat, waar het staat of hoe het werkt. Soms gaat een tool dan plat, soms blijft hij jarenlang onbeheerd online.

We hebben weinig mensen. De oplossing moet dus bijna geen onderhoud vragen.

## Uitgangspunt

**De code is van de kerk, het werk doen vrijwilligers.** We beginnen bij de code, omdat dat het makkelijkst te regelen is en de rest zichtbaar maakt. Centrale hosting en accounts komen later, samen met IT.

## Fase 1: de org inrichten (nu)

- Deze `.github`-repo met een overzicht van tools, de handleiding, het README-template en een aanmeldformulier.
- Grow als eerste voorbeeld: blok "Over deze tool" in de README, twee mensen met toegang.
- Twee org-eigenaren aanwijzen (zie hieronder).
- Bekende tools opsporen en vragen of de bouwers ze aanmelden.

Klaar als: elke bekende tool in de org staat, met een ingevuld blok.

## Fase 2: met IT (na overleg met Ewout)

- GitHub-accounts koppelen aan Mozaiek-e-mail (M365), eventueel later inloggen via M365.
- Afspraak over hosting: blijven we bij eigen accounts, of komt er een Cloudflare-account van de kerk?
- Subdomeinen (`<tool>.mozaiek.nl`) via IT, zodat links blijven werken als hosting wisselt.
- Een plek voor gedeelde wachtwoorden en keys.
- Wie beoordeelt tools die persoonsgegevens verwerken?

Zie [vragen voor IT](vragen-voor-it.md).

## Fase 3: bijhouden (één keer per jaar)

Een org-eigenaar loopt de lijst met tools langs (ongeveer een uur):

- Wordt het nog gebruikt? Zo niet: repo archiveren en de site offline halen.
- Kloppen de onderhouders nog? Mensen die gestopt zijn, haal je uit de org.
- Staan er beveiligingsmeldingen open?

## Rollen

| Rol | Wie | Wat |
|-----|-----|-----|
| **Org-eigenaar** | Twee mensen, liefst iemand van IT of staf erbij | Mensen toevoegen en verwijderen, repo's aanmaken of overdragen, jaarlijkse check. Een paar uur per jaar. |
| **Bouwer** | Vrijwilliger | Bouwt en onderhoudt een tool, houdt de README bij. |
| **Contactpersoon** | Iemand uit het team dat de tool gebruikt | Weet dat de tool bestaat. Aanspreekpunt als de bouwer stopt. |

## Bewust niet (nu)

- Geen apart register of spreadsheet: de README's en de tabel op de org-pagina zijn het overzicht.
- Geen eigen servers of centrale hosting.
- Geen verplichte tests, code reviews of releaseprocessen.
