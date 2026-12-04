# Audio Addict Network Radio

**Audio Addict Network** är en samling av premium internetradiostationer, inklusive:

Klassisk radio, radiolåtar, rockradio, jazzradio, zenradio och DI.fm.

Ett betalt **premiumkonto** krävs för att få tillgång till dessa radiostationer. Du behöver bara registrera dig på en av sajterna, eftersom samma användarnamn och lösenord ger tillgång till dem alla.

UMS läser automatiskt alla tillgängliga AudioAddict-radiosajter, deras kanaler och filter. Kanalen **Favoriter** stöds också.

## Konfiguration

För att aktivera AudioAddict-stöd, lägg till följande rader i din `UMS.conf`-fil:

```
# TRUE = föredrar europeisk streamingserver
audio_addict_europe = TRUE eller FALSE

# Ditt användarnamn
audio_addict_user = ANVÄNDARNAMN

# Ditt lösenord
audio_addict_pass = LÖSENORD
```

## Plats

Mappen **Audio Addict Radio Network** finns i ditt mediebibliotek. Därifrån kan du bläddra och komma åt alla tillgängliga stationer direkt.

## Shower och avsnitt

Förutom livestationerna erbjuder DI.fm-nätverket en **Event**-mapp. Den listar de kommande showerna och
för ett program som redan har sänts erbjuder den också inspelningen, så att du kan lyssna på den
efteråt.

Program med en bakkatalog får en egen mapp med de äldre avsnitten. Vissa shower har
hundratals av dem, så mappen är uppdelad i mindre grupper, var och en märkt med avsnittsnumren
och datum den innehåller.

```
# Hur många avsnitt en grupp har innan den delas. Standard 20, minst 1.
audio_addict_episodes_per_container = 20
```

Att bygga den här listan innebär att be tjänsten för händelserna och för varje programs avsnitt, vilket tar
ett ögonblick. UMS kommer ihåg svaret så att surfning och start av uppspelning inte betalar för det
igen:

```
# Hur länge program- och avsnittslistorna återanvänds, i minuter.
# Standard 60. Ställ in på 0 för att fråga tjänsten varje gång.
audio_addict_tree_cache_ttl_minutes = 60
```

En längre tid gör surfandet snabbare, en kortare tar upp nypublicerade avsnitt tidigare. Den
adresser som UMS tar emot är giltiga mycket längre än standardtimmen, så det finns inget behov av att behålla detta
värde litet.

## Livetitlar

Audio Addict-stationer meddelar inte det aktuella spåret i ljudströmmen. UMS frågar
tjänst istället och levererar resultatet till din spelare, så att du fortfarande ser vad som spelas. Detta är
beskrivs i [Internetradio och livetitlar](./internet-radio).

```
# Skicka livetitlar för Audio Addict-stationer. På som standard.
audio_addict_icy_metadata = TRUE
```

## Utvalda spellistor

Utvalda spellistor spelar upp det ena spåret efter det andra från ditt konto. När spellistan når sitt slut,
UMS kan börja om istället för att sluta:

```
# Starta en kurerad spellista igen när den slutar. Av som standard.
audio_addict_playlist_loop = FALSK
```

## Alla inställningar på ett ögonblick

| Miljö                                                                                                                                      | Standard                  | Ändamål                                           |
| ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------- | ------------------------------------------------- |
| "audio_addict_user".                                                             | —                         | Ditt kontonamn                                    |
| `audio_addict_pass`                                                                                                                        | —                         | Ditt lösenord                                     |
| `audio_addict_europe`                                                                                                                      | "SANT".   | Föredrar den europeiska streamingservern          |
| "audio_addict_icy_metadata".                                | "SANT".   | Skicka livetitlar till spelaren                   |
| "audio_addict_episodes_per_container". | `20`                      | Avsnitt per grupp före delning                    |
| `audio_addict_tree_cache_ttl_minutes`                                                                                                      | "60".     | Hur långa program- och avsnittslistor återanvänds |
| "audio_addict_playlist_loop".                               | "FALSKT". | Upprepa en kurerad spellista när den är slut      |
