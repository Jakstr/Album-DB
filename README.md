# Album DB

Ranger album fra 1 til 10, bygg din egen tiervegg, få forslag til lignende album og se statistikk over hva du har hørt på.

Alt du legger inn, blir liggende i nettleseren din. Ingenting sendes til noen server, bortsett fra oppslag mot Last.fm hvis du kobler det til.

## Kom i gang

1. Åpne siden. Den kjører rett fra GitHub Pages, så du trenger ingen installasjon.
2. Søk opp et album og gi det en karakter.
3. Ta backup jevnlig under ⚙︎ Innstillinger. Data i nettleseren kan forsvinne hvis du tømmer nettleserdata.

## Lyttehistorikk fra Spotify

1. Gå til spotify.com/account, velg Personvern og be om **Utvidet strømmehistorikk**. Det kan ta noen dager før e-posten kommer.
2. Åpne ⚙︎ Innstillinger i appen og velg zip-filen du fikk. Du trenger ikke pakke den ut.

Den vanlige «Kontodata»-nedlastingen fungerer også, men den dekker bare siste år og mangler albumnavn.

## Nye avspillinger fra Last.fm

Spotify-filen er et øyeblikksbilde. Vil du at nye avspillinger skal komme inn av seg selv:

1. Koble Spotify til Last.fm (scrobbling) på last.fm/settings/applications.
2. Lag en gratis API-nøkkel på last.fm/api/account/create.
3. Legg inn brukernavn og nøkkel under ⚙︎ Innstillinger. Appen henter nye avspillinger hver gang du åpner den.

Nøkkelen lagres bare i din egen nettleser.

## Bruke din egen kopi

Fork repoet, gå til Settings → Pages og velg `main` som kilde. Etter et minutt eller to ligger appen på `https://<brukernavn>.github.io/<repo>/`.

## Data

- `catalog.json`: albumkatalogen med data fra Deezer
- `tracks.json`: sporlister og spillelengder per album
- `related.json`: hvilke artister som ligner på hverandre
- Omslagene hentes direkte fra Deezer

Endrer du appen, oppdater tallet i `version.json` og `BUILD` i `index.html` til samme verdi. Da får de som har siden åpen, beskjed om ny versjon.
