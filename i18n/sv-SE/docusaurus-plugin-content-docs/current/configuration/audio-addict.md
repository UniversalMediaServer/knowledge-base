# Radio från Audio Addict Network

I **Audio Addict Network** ingår flera internetradiostationer för betalande lyssnare, bland annat:

Classical Radio, Radio Tunes, Rock Radio, Jazz Radio, Zen Radio och DI.fm.

Ett betalt **premiumkonto** krävs för att få tillgång till dessa radiostationer. Du behöver bara registrera dig på en av sajterna, eftersom samma användarnamn och lösenord ger tillgång till dem alla.

UMS läser automatiskt in alla tillgängliga radiosajter i AudioAddict-nätverket med tillhörande kanaler och filter. Kanalen **Favoriter** stöds också.

## Konfiguration

Lägg till följande rader i `UMS.conf` för att aktivera stödet för AudioAddict:

```
# TRUE = använd helst en europeisk strömningsserver
audio_addict_europe = TRUE or FALSE

# Ditt användarnamn
audio_addict_user = USERNAME

# Ditt lösenord
audio_addict_pass = PASSWORD
```

## Plats

Mappen **Audio Addict Radio Network** finns i ditt mediebibliotek. Där kan du bläddra bland alla tillgängliga stationer och lyssna på dem direkt.

## Program och avsnitt

Utöver de direktsända stationerna har DI.fm-nätverket en mapp som heter **Events**. Där listas kommande program.
För program som redan har sänts finns även en inspelning
som du kan lyssna på i efterhand.

Program med äldre avsnitt får en egen mapp där avsnitten samlas. Vissa program har hundratals avsnitt.
Då delas mappen in i mindre grupper, märkta med avsnittsnummer
och datum för avsnitten i varje grupp.

```
# Hur många avsnitt en grupp har innan den delas. Standard 20, minst 1.
audio_addict_episodes_per_container = 20
```

För att skapa listan hämtar UMS uppgifter om kommande sändningar och varje programs avsnitt från tjänsten.
Det kan ta en stund. UMS sparar svaret så att uppgifterna inte behöver hämtas på nytt
varje gång du bläddrar eller startar uppspelningen:

```
# Hur länge program- och avsnittslistorna återanvänds, i minuter.
# Standard 60. Ställ in på 0 för att fråga tjänsten varje gång.
audio_addict_tree_cache_ttl_minutes = 60
```

Med en längre tid går det snabbare att bläddra. Med en kortare tid visas nya avsnitt tidigare. Adresserna som UMS får är giltiga betydligt längre
än standardvärdet på en timme. Du behöver därför inte
välja en kort tid.

## Spårtitlar i realtid

Audio Addicts stationer skickar inte titeln på det aktuella spåret i själva ljudströmmen. UMS hämtar i stället uppgiften från tjänsten och skickar den vidare till spelaren,
så att du ändå kan se vad som spelas. Mer om detta finns i
[Internetradio och spårtitlar i realtid](./internet-radio).

```
# Skicka aktuella spårtitlar för Audio Addict-stationer. Aktiverat som standard.
audio_addict_icy_metadata = TRUE
```

## Utvalda spellistor

Utvalda spellistor spelar upp det ena spåret efter det andra från ditt konto. När en spellista är slut
kan UMS börja om från början:

```
# Spela upp en utvald spellista från början när den är slut. Avstängt som standard.
audio_addict_playlist_loop = FALSE
```

## Översikt över inställningarna

| Inställning                                                                                                                                | Standard                  | Ändamål                                             |
| ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------- | --------------------------------------------------- |
| "audio_addict_user".                                                             | —                         | Ditt kontonamn                                      |
| `audio_addict_pass`                                                                                                                        | —                         | Ditt lösenord                                       |
| `audio_addict_europe`                                                                                                                      | "SANT".   | Använd helst den europeiska strömningsservern       |
| "audio_addict_icy_metadata".                                | "SANT".   | Skicka den aktuella spårtiteln till spelaren        |
| "audio_addict_episodes_per_container". | `20`                      | Antal avsnitt per grupp                             |
| `audio_addict_tree_cache_ttl_minutes`                                                                                                      | "60".     | Hur länge program- och avsnittslistorna återanvänds |
| "audio_addict_playlist_loop".                               | "FALSKT". | Spela upp en utvald spellista igen när den är slut  |
