# Je tool live zetten met Cloudflare

Zo zet je een tool online die vanzelf bijwerkt. Je koppelt een Cloudflare Worker aan je repo in de MozaiekNL-org. Elke keer dat er iets op `main` komt, bouwt Cloudflare je site opnieuw en zet hem live. Je hoeft zelf niets te uploaden.

Grow en DNA-video's werken al zo. Reken op een kwartier.

## Wat je nodig hebt

- Je repo staat in de MozaiekNL-org (zie de [handleiding](../CONTRIBUTING.md)).
- Je tool is een website die je kunt bouwen met een commando, bijvoorbeeld een Vite- of React-project met `npm run build`. Een map met alleen een `index.html` kan ook.
- Een Cloudflare-account. Het gratis plan is genoeg.

## 1. Kies een Cloudflare-account

Er is al een Cloudflare-account waar Grow en DNA-video's in staan, met het subdomein `mozaiek`. Daarom heten die tools `grow.mozaiek.workers.dev` en `dna-videos.mozaiek.workers.dev`.

- **Liefst: gebruik dat account.** Vraag een org-eigenaar om je als lid uit te nodigen. Je tool krijgt dan ook een adres op `mozaiek.workers.dev`, en anderen kunnen erbij als jij stopt.
- **Eigen account?** Dat mag (zie [het plan](plan.md)), maar je tool krijgt dan een adres op je eigen subdomein, bijvoorbeeld `mijntool.jouwnaam.workers.dev`. Lees ook de waarschuwing bij stap 2.

Schrijf in elk geval in je README onder wiens account het draait.

## 2. Geef Cloudflare toegang tot je repo

Cloudflare leest je repo via de GitHub-app **Cloudflare Workers & Pages**. Die is al op de MozaiekNL-org geïnstalleerd, want Grow en DNA-video's gebruiken hem.

1. Vraag een org-eigenaar om jouw repo toe te voegen. Dat doen zij op GitHub via **Settings** van de org, dan **GitHub Apps**, dan **Cloudflare Workers & Pages** → **Configure**. Staat **Repository access** op **Only select repositories** (dat raadt Cloudflare aan), kies daar dan je repo erbij en klik op **Save**. Staat het op **All repositories**, dan is deze stap al klaar.
2. De eerste keer dat je vanuit Cloudflare een repo koppelt, vraagt Cloudflare je om de app met je eigen GitHub-account te *autoriseren*. Dat is één klik, en het hoeft maar één keer.

> **Let op bij een eigen Cloudflare-account.** Cloudflare raadt aan dat één GitHub-account of -org aan maar één Cloudflare-account hangt. De MozaiekNL-org hangt al aan het gedeelde account. Wil je toch je eigen account gebruiken, overleg dan eerst met een org-eigenaar, zodat Grow en DNA-video's blijven werken.

## 3. Maak de Worker aan

1. Log in op [dash.cloudflare.com](https://dash.cloudflare.com) en ga naar **Workers & Pages**.
2. Klik op **Create application** en kies **From Git repository** (of **GitHub**).
3. Kies het GitHub-account **MozaiekNL** en daarna je repo. Zie je MozaiekNL of je repo niet? Dan is stap 2 nog niet klaar.
4. Geef je Worker een naam, in kleine letters met streepjes, bijvoorbeeld `dna-videos`. Die naam wordt het eerste deel van je adres: `<naam>.mozaiek.workers.dev`.
5. Vul de build-instellingen in (zie hieronder) en klik op **Save and Deploy**.

### Build-instellingen voor een statische site

| Instelling | Wat je invult |
|---|---|
| **Branch** | `main` |
| **Build command** | `npm run build` (laat leeg als je site geen bouwstap heeft) |
| **Deploy command** | `npx wrangler deploy` (staat er standaard) |
| **Root directory** | Leeg laten, tenzij je site in een submap van de repo staat |

Laat de rest staan. Een API-token maakt Cloudflare zelf aan. Wachtwoorden of keys hoeven niet in de repo.

## 4. Controleer of het werkt

- Na een paar minuten staat je site op `https://<naam>.mozaiek.workers.dev` (of je eigen subdomein).
- In Cloudflare zie je bij je Worker onder **Deployments** → **View build history** of het bouwen gelukt is, met de logs erbij.
- Op GitHub zie je bij elke commit een vinkje of kruisje van Cloudflare.
- Vanaf nu zet elke push of gemergede pull request op `main` de nieuwe versie live. Pushes naar andere branches geven een voorbeeldversie, met de link als reactie in je pull request.

Zet het adres in het blok "Over deze tool" in je README, bij **Live op** en **Hosting**.

## Geen Cloudflare-configuratie in de repo nodig

Grow heeft geen `wrangler.jsonc` of `wrangler.toml` in de repo, en dat werkt prima. Ontbreekt dat bestand, dan herkent Cloudflare zelf wat voor project het is (Vite, React, of gewoon een map met `index.html`) en zet het goed.

Cloudflare opent dan soms zelf een pull request in je repo met zo'n configuratiebestand. Mergen mag: het bouwen gaat daarna iets sneller en de instellingen staan dan in de repo. Laten liggen kan ook. Let er wel op dat de `name` in dat bestand gelijk blijft aan de naam van je Worker in Cloudflare, anders mislukt het bouwen.

## Kosten

Het gratis plan van Cloudflare is genoeg voor onze tools. Je krijgt 3000 bouwminuten per maand per account, en een statische site kost per keer bouwen maar een minuut of twee. Bezoekers van een statische site kosten niets. Vul bij **Kosten** in je README "Geen (gratis plan van Cloudflare)" in.

## Loopt er iets mis?

- **Je ziet de org of je repo niet in Cloudflare:** de GitHub-app heeft nog geen toegang tot je repo (stap 2).
- **Het bouwen mislukt:** open de build-logs in Cloudflare. Vaak werkt `npm run build` lokaal ook niet, of klopt de root directory niet.
- **"The name in your Wrangler configuration file must match":** de `name` in `wrangler.jsonc` wijkt af van de naam van je Worker. Maak ze gelijk.

Kom je er niet uit? Open een issue in [MozaiekNL/.github](https://github.com/MozaiekNL/.github/issues) of vraag het aan een org-eigenaar.

*Gecontroleerd met de Cloudflare-documentatie in december 2026. Zie [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/) en [GitHub-integratie](https://developers.cloudflare.com/workers/ci-cd/builds/git-integration/github-integration/) als het scherm er inmiddels anders uitziet.*
