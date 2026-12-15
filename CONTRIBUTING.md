# Handleiding voor bouwers

Fijn dat je iets bouwt voor Mozaiek. Deze afspraken zorgen dat je tool blijft werken, ook als jij er niet meer bent. Het zijn er bewust weinig.

## De afspraken

1. **De code staat in de MozaiekNL-org.** Vanaf de eerste dag, niet pas als het af is. Staat het al op je eigen account? Draag de repo over (Settings → Transfer ownership). Niet kopiëren, dan raak je de geschiedenis kwijt.
2. **Je README begint met het blok "Over deze tool".** Kopieer het uit [het template](docs/tool-readme-template.md) en vul het in. Zo weet iedereen wie het gebouwd heeft, wie het gebruikt en waar het draait.
3. **Minstens twee mensen hebben schrijftoegang.** Jij en nog iemand. Dat mag een andere bouwer zijn of iemand van IT.
4. **Geen wachtwoorden of API-keys in de code.** Schrijf in de README *waar* ze staan (bijvoorbeeld "Cloudflare-instellingen"), nooit de waarde zelf.
5. **Persoonsgegevens? Eerst overleggen.** Verzamelt of toont je tool namen, e-mailadressen, gebedsverzoeken of andere gegevens van mensen, overleg dan met IT voordat het live gaat. De kerk is daarvoor verantwoordelijk, niet jij.
6. **Stop je? Meld het.** Laat het weten in het issue van je tool en zet in de README wie het overneemt, of dat niemand het overneemt.

## Een nieuwe tool starten

1. Open een issue [Nieuwe tool aanmelden](https://github.com/MozaiekNL/.github/issues/new/choose). Dat kost twee minuten.
2. Een org-eigenaar maakt de repo aan, of accepteert je overdracht, en geeft je toegang.
3. Zet het blok "Over deze tool" in je README.
4. Voeg je tool toe aan de tabel in [profile/README.md](profile/README.md).

## Account

Gebruik bij voorkeur je Mozaiek-e-mailadres voor GitHub, of voeg het toe aan je bestaande account. Zet tweestapsverificatie aan.

## Hosting

Daar is nog geen centrale afspraak over (zie [het plan](docs/plan.md)). Host je tool voorlopig waar het voor jou werkt, maar schrijf in de README waar het draait en onder wiens account. Dat is het belangrijkste.

Maak je een website? Zet hem dan bij voorkeur op Cloudflare, gekoppeld aan je repo. Dan gaat elke wijziging op `main` vanzelf live. Hoe dat werkt, staat in [Je tool live zetten met Cloudflare](docs/cloudflare-hosting.md).

## Vragen

Open een issue in deze repo of vraag het aan een org-eigenaar.
