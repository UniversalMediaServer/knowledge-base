---
sidebar_position: 4
---

# Historik

## Översikt

UMS startade 2012 som en förgrening av PS3 Media Server, en av de mest populära och uppskattade medieservrarna på den tiden. Vår grundare SubJunk var även med och utvecklade PS3 Media Server. Då var UMS en renodlad DLNA-medieserver med ett enklare gränssnitt och färre funktioner.

Den skötte sin uppgift väl, och sedan dess har vi utvecklat UMS vidare i nya riktningar.

Se [Nyheter i version 16](./whats-new-in-v16) för en översikt över ändringarna i den senaste versionen.

## Tidigare versioner

### v15 (2025-08-23)

Version 15 hade två huvudmål. Det ena var att förenkla gränssnittet utifrån användarnas synpunkter och recensioner. Det andra var att göra det enklare att använda konton.

Några nyheter i versionen:

- En **användarväxlare** med stöd för **flera inloggade användare**
- En **lägesväxlare** för att växla mellan de två huvudområdena: **Spelare** och **Inställningar**
- Inloggning med **PIN-kod**
- Dynamiska **metadata för tv-säsonger**
- En knapp som visar **medieinformation** för en fil
- Vi skrev också om koden för aviseringar och realtidsuppdateringar, förbättrade minneshanteringen och gjorde det enklare att utföra många uppgifter med färre steg.

#### Växla användare

Nu kan flera konton vara inloggade samtidigt i samma webbläsare, och du kan växla mellan dem.

Du kan också aktivera en inställning för att visa tillgängliga användare på inloggningsskärmen. Av säkerhetsskäl måste du själv aktivera inställningen. Du kanske inte vill att alla ska kunna se vilka konton som finns. Det finns också ett mellanalternativ där webbläsaren bara sparar de konton som någon tidigare har loggat in på i just den webbläsaren.

![Exempel på användarbyte](@site/docs/img/whats-new-in-v15-user-switcher.png)

#### Lägesväxlare

Webbgränssnittet har delats upp i två områden: Spelare och Inställningar.

Det gör det lättare att hitta rätt och minskar antalet klick.

![Exempel på lägesväxlaren](@site/docs/img/whats-new-in-v15-mode-switcher.png)

#### Inloggning med PIN-kod

Nu kan du aktivera inloggning med PIN-kod i serverinställningarna.

![Exempel på inloggning med PIN-kod](@site/docs/img/whats-new-in-v15-pin-code.png)

#### Dynamiska metadata för säsonger

En säsong av en tv-serie kan ha en egen titel och omslagsbild. De visas nu på säsongens sida.

![Exempel på säsongsvy](@site/docs/img/whats-new-in-v15-season-metadata.png)

### v14 (2022-12-13)

De största ändringarna gällde hur du kan styra åtkomsten till ditt innehåll. Användarkonton fick bland annat profilbilder och egen uppspelningsstatus. Du kan också visa olika innehåll för olika enheter och mediespelare.

![Exempel på hur en uppspelningsenhet blockeras](@site/docs/img/whats-new-in-v14-block-renderer.png)

Det blev också möjligt att ange en API-nyckel för TMDB för att manuellt lägga till och redigera metadata för tv-serier och videor samt markera tv-serier och filmer som färdigspelade.

![Exempel på redigering av metadata](@site/docs/img/whats-new-in-v14-tmdb-edit-metadata.png)

[Se mer information på sidan Nyheter](https://support.universalmediaserver.com/14.x/whats-new-in-v14)

### v13 (2022-12-13)

Den här utgåvan fokuserade på 3D och virtuell verklighet. Bidragsgivaren threedguru ledde arbetet.

![Delat innehåll](@site/docs/img/history-v13.png)

[Läs mer i versionsmeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=15489)

### v12 (2022-11-29)

SurfaceS och js-kyle lade ner ett stort arbete på att skriva om hela vårt grafiska gränssnitt med moderna webbverktyg.

Med den här versionen kom också autentisering, användare och grupper.

![Autentisering](@site/docs/img/history-v12-1.png)

Lokalt innehåll och webbinnehåll, som tidigare låg på olika ställen, visas nu i en gemensam lista under Delat innehåll.

![Delat innehåll](@site/docs/img/history-v12-2.png)

[Läs mer i versionsmeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=15459)

### v11 (2022-05-27)

Vi lade bland annat till logotyper och bakgrundsbilder för tv-serier, filmer och avsnitt. Vi förbättrade identifieringen av enheter, upptäckten av nätverksproblem och återställningen efter dem, uppspelning och spolning av video samt matchningen av metadata från API:et. Alla enheter fick också stöd för HLS-omkodning.

![Översikt över webbgränssnittet](@site/docs/img/history-v11.gif)

Detta var den första versionen med vår nya utvecklare SurfaceS, som gjorde en stor insats för utgåvan.

[Läs mer i versionsmeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=15141)

### v10 (2021-01-12)

I den här versionen gjorde vi det lättare att dra nytta av all metadata.

Vi lade till nya mappar i Mediebiblioteket. Under ”Filtrera efter information” kan du bläddra bland videor efter skådespelare, genre, land, regissör, IMDb-betyg och utgivningsdatum.

I webbgränssnittet kan du klicka på exempelvis en skådespelare eller genre för att hitta fler videor med samma skådespelare, genre eller andra metadata. Startsidan i webbgränssnittet fick snabblänkar som ”Nyligen tillagda”, ”Pågår” och ”Mest spelade”.

Miniatyrbilden för en tv-serie visar nu ikonen för färdigspelat när alla avsnitt har spelats klart:

![En färdigspelad tv-serie](@site/docs/img/history-v10.png)

ik666 gick också med i utvecklingsteamet, skapade ett nytt API för integrationer och förbättrade stödet för UPnP avsevärt.

[Läs mer i versionsmeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=14535)

### v9 (2019-09-06)

Du behöver inte längre installera Java!

[Läs mer i versionsmeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=13765)

### v8 (2019-03-29)

Med den nya fliken Delat innehåll blev det enklare att strömma bland annat videopoddar, poddar, internetradio och YouTube-kanaler.

[Läs mer i versionsmeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=13523)

### v7 (2018-03-27)

Den här versionen handlade om nya sätt att bläddra bland medier i mappen Mediebibliotek.

Vi lade till identifiering av filmer och tv-serier samt mappbevakning så att nya filer i delade mappar kunde upptäckas automatiskt.

Vid samma tid fick vi också sällskap av mik_s, som gör en fantastisk insats som moderator i vårt forum!

[Läs mer i versionsmeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=12407)

### v6 (2016-01-30)

Vi införde den efterlängtade möjligheten att välja vad som ska hända när en fil spelats klart, bland annat att märka den med en ikon eller hantera själva filen.

Vi välkomnade också Nadahar till teamet, som förbättrade stabilitet, loggning och språkstöd.

Tack vare hans integration med Crowdin har 523 personer bidragit till översättningar på 40 språk!

[Läs mer i versionsmeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=6037)

### v5 (2015-01-25)

I den här utgåvan lade vi till UPnP-stöd för anslutning och uppspelning. Det gjorde att användarna kunde ansluta till många fler enheter! Det har vi framför allt skeptical att tacka för.

Vi införde också ett första stöd för metadata från IMDb, men hade ännu inget eget API. Det var möjligt tack vare OpenSubtitles. Ursäkta att vi skickade så många förfrågningar på den tiden!

[Läs mer i versionsmeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=2901)

### v4 (2014-07-25)

UMS fick sitt första webbgränssnitt. Äntligen kunde användarna komma åt sitt innehåll i webbläsaren!

Vi lade också till stöd för att casta och för omkodning till AAC.

[Läs mer i versionsmeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=2032)

### v3 (2013-11-01)

Med alla nya funktioner i version 3 började UMS verkligen skilja sig från PS3MS.

Vi lade till mappar för nya och nyligen spelade medier, möjlighet att återuppta uppspelningen, mer lättlästa filnamn och en inställningsguide vid första starten.

valib gick också med i teamet och bidrar än i dag!

[Läs mer i versionsmeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=1295)

### v2 (2012-10-31)

I version 2 lade vi till en flik för att hantera tillägg via vår gemensamma tilläggsdatabas. Vi var också först med funktionen Undertexter online, som låter dig välja och strömma undertexter direkt på uppspelningsenheten.

[Läs mer i versionsmeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=325)

### v1 (2012-05-31)

De tidiga versionerna gjorde skäl för namnet Universal Media Server genom att införa stöd för dussintals nya enheter.

Vi var också den första medieservern med stöd för mjukare rörelser genom bildinterpolering. I dag finns funktionen i alla tv-apparater, men då fanns den bara i nya, påkostade modeller.

Vår andra utvecklare, SharkHunter, gick också med redan under de första dagarna.

[Läs mer i versionsmeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=3)

### PS3 Media Server (2008)

Projektet som startade allt! UMS är en förgrening av PS3 Media Server, som shagrath startade 2008. Strax därefter anslöt SubJunk, som senare grundade Universal Media Server.

PS3 lämpade sig väl för medieuppspelning men hade stöd för få videoformat. PS3 Media Server använde därför många knep för att konsolen skulle kunna spela upp i stort sett vilken video som helst. Vi har tillämpat samma strategi för alla enheter och spelare.

![PS3 Media Server](@site/docs/img/history-pms.png)
