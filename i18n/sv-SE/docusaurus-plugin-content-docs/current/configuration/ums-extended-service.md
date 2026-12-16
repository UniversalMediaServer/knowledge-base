# UPnP-tjänsten i UMS

UMS har en utökad UPnP-tjänst som ger externa kontrollpunkter tillgång till fler funktioner i systemet.

## Användning

Tjänsten finns i namnrymden `schemas-upnp-org` och har tjänstetypen `UmsExtendedServices`.

Om du använder JUPnP i en kontrollpunkt skriven i Java anropar du `findService` på UMS-objektet `RemoteDevice`:

```java
RemoteService umsServicesService = remoteDevice.findService(
    new ServiceType("schemas-upnp-org", "UmsExtendedServices"));
```

Följande åtgärder är tillgängliga via detta tjänstegränssnitt.

## Åtgärder för MyMusic

Du kan bläddra bland gillade album genom att använda objekt-ID:t `MYMUSIC$` som djuplänk eller öppna `Mina album` i rotmappen.

Favoriter är särskilt användbara när du har många album och det tar tid att bläddra igenom hela biblioteket. Med en lista över gillade album hittar du snabbt tillbaka till det du vill spela, utan att söka på nytt eller bläddra genom många mappnivåer.

I praktiken ger favoriter följande fördelar:

- Snabbare åtkomst till ofta spelade album, även i mycket stora bibliotek.
- Det blir lättare att hitta i vardagen när du kan bläddra bland dina favoriter separat från den fullständiga katalogen.
- Klienter och automatiserade uppgifter som behöver ett fast urval av album kan spela upp dem på ett mer enhetligt sätt.

### Indataparametrar

Alla åtgärder i detta avsnitt kräver en indataparameter. Albumet måste identifieras med ett MusicBrainz-ID eller ett utgåve-ID från Discogs. Minst ett ID krävs för att åtgärden ska utföras.

Exempel med Madonnas album `Like a Virgin`:

| Attribut      |            Typ           |             Exempelvärde             |
| :------------ | :----------------------: | :----------------------------------: |
| MusicBrainzId |          Sträng          | b69580b9-7050-3994-b544-4407a22c097a |
| DiscogsId     | UnsignedIntegerFourBytes |                1069538               |

:::caution
Om du angav både `MusicBrainzId` och `DiscogsId` när du gillade ett album måste du ange båda igen för att ta bort gillamarkeringen.
:::

### LikeAlbum

Markerar ett musikalbum som gillat.

### DislikeAlbum

Tar bort gillamarkeringen från ett musikalbum.

### IsAlbumLikedInput

Kontrollerar om ett album för närvarande är markerat som gillat. Om du anger både MusicBrainz-ID och Discogs-ID returnerar metoden `true` om albumet är markerat som gillat för minst ett av dessa ID:n.

## Säkerhetskopiering och återställning

Tjänsten tillhandahåller åtgärder för säkerhetskopiering och återställning.

:::info
En säkerhetskopia måste skapas innan en återställning kan utföras.
:::

### BackupAudioLikes

Säkerhetskopierar tabellen `liked` med musikalbum som identifieras med MusicBrainz- eller Discogs-ID:n.

### RestoreAudioLikes

Återställer tabellen med gillade album. Anropa `BackupAudioLikes` innan du kör den här åtgärden.

### BackupRatings

Skriver betyg för ljudfiler till en säkerhetskopia som innehåller varje fils hashvärde och betyg.

### RestoreRatings

Återställer betygsinformation från en säkerhetskopia skapad med `BackupRatings`.

## Biblioteksåtgärder

### RescanMediaStore

Skannar om hela musikbiblioteket.

### RescanMediaStoreFolder

Söker igenom en viss mapp på nytt utan att gå igenom undermapparna. Indataparametern måste vara mappens `ObjectID`.

