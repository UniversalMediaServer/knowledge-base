# UMS UPnP-tjänst

UMS tillhandahåller en utökad UPnP-tjänst som gör det möjligt för externa kontrollpunkter att interagera med ytterligare systemfunktioner.

## Användande

Tjänsten är exponerad under namnutrymmet `schemas-upnp-org` med tjänstetypen `UmsExtendedServices`.

För Java-kontrollpunkter som använder JUPnP, ring `findService` på UMS `RemoteDevice`:

```java
RemoteService umsServicesService = remoteDevice.findService(
    new ServiceType("schemas-upnp-org", "UmsExtendedServices"));
```

Följande åtgärder är tillgängliga via detta tjänstegränssnitt.

## MyMusic-interaktioner

Gillade album kan bläddras med hjälp av objekt-ID `MYMUSIC$` som en djuplänk eller genom att navigera till `Mina album` i rotmappen.

Att underhålla favoriter är särskilt användbart i stora albumsamlingar, där det kan bli tidskrävande att manuellt bläddra i hela biblioteket. En kurerad lista över gillade album hjälper användare att snabbt återgå till relevant innehåll utan upprepade breda sökningar eller djup mappnavigering.

I praktiken ger favoriter följande fördelar:

- Snabbare åtkomst till ofta spelade album, även i mycket stora bibliotek.
- Bättre navigering från dag till dag genom att separera önskat innehåll från hela katalogen.
- Mer konsekventa uppspelningsarbetsflöden för klienter och automatiseringar som är beroende av stabila albumval.

### Inmatningsparametrar

Alla åtgärder i detta avsnitt kräver en indataparameter. Albumet måste identifieras med ett MusicBrainz ID eller ett Discogs release-ID. Minst ett ID krävs; annars utförs ingen åtgärd.

Exempel på Madonnas release "Like a Virgin":

| Attribut      |            Typ           |             Exempelvärde             |
| :------------ | :----------------------: | :----------------------------------: |
| MusicBrainzId |          Sträng          | b69580b9-7050-3994-b544-4407a22c097a |
| DiscogsId     | UnsignedIntegerFourBytes |                1069538               |

:::caution
Om båda parametrarna (`MusicBrainzId` och `DiscogsId`) angavs när man gillade ett album, måste båda också anges när man ogillar det albumet.
:::

### Gilla album

Markerar ett musikalbum som gillat.

### Gillar inte album

Tar bort gillade status från ett musikalbum.

### IsAlbumLikedInput

Kontrollerar om ett album för närvarande är markerat som gillat. Om både MusicBrainz och Discogs ID tillhandahålls returnerar metoden "true" om minst ett av ID:n är markerat som gillat.

## Säkerhetskopieringsåtgärder

Tjänsten tillhandahåller åtgärder för säkerhetskopiering och återställning.

:::info
En säkerhetskopia måste skapas innan en återställning kan utföras.
:::

### BackupAudioLikes

Skapar en säkerhetskopia av tabellen "gillade" ljudalbum som identifieras av MusicBrainz eller Discogs ID.

### RestoreAudioLikes

Återställer tabellen med gillade album. Ring `BackupAudioLikes` innan du kör den här åtgärden.

### BackupRatings

Skriver ljudklassificeringsdata till en säkerhetskopia som innehåller filens hash och klassificeringsvärde.

### RestoreRatings

Återställer betygsinformation från en säkerhetskopia skapad med `BackupRatings`.

## Biblioteksinteraktioner

### RescanMediaStore

Skannar om hela musikbiblioteket.

### RescanMediaStore Folder

Skannar om en specifik mapp utan rekursion. Indataparametern måste vara mappens "ObjectID".

