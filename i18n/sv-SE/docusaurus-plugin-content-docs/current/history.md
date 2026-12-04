---
sidebar_position: 4
---

# Historia

## Översikt

Vi började 2012 som en gaffel av PS3 Media Server, som var en av de mest populära och högt rankade medieservrarna som finns. Vår grundare, SubJunk, var också en utvecklare av det projektet. På den tiden var det helt enkelt en DLNA-mediaserver, med ett mycket enklare GUI och en uppsättning funktioner.

Det gjorde sitt enkla jobb bra, men vi har tagit UMS i nya riktningar och till nya höjder.

För en översikt över ändringarna i den senaste versionen, se [What's New in V16](./whats-new-in-v16)

## Tidigare versioner

### v15 (2025-08-23)

De två huvudmålen för V15 var att förenkla vårt gränssnitt, baserat på feedback från användare och recensioner, och att göra våra användarkonton enklare att använda.

En snabb översikt över ändringarna i denna version är:

- En **användarväxlare** med stöd för **flera inloggade användare**
- En **lägesväxlare** för att växla mellan de två huvudområdena: **Spelare** och **Inställningar**
- **Pin-kod** inloggningar
- Dynamisk **TV-säsongsmetadata**
- En fil **media info**-knapp
- Även omskrivningar av vår aviserings- och realtidskod, förbättrad minneshantering och många andra förändringar för att förbättra användbarheten och minska antalet åtgärder som behövs för att göra vad du vill.

#### Användarbyte

Du kan nu vara inloggad med flera användare i en webbläsare samtidigt och växla mellan dem.

Du kan också aktivera en inställning för att visa tillgängliga användare på inloggningsskärmen. Den här inställningen är opt-in av säkerhetsskäl, eftersom du kanske inte vill att alla ska se alla användarkonton. Det finns också en mellaninställning där användarkonton sparas i webbläsaren efter att webbläsaren loggat in, per konto.

![Exempel på användarbyte](@site/docs/img/whats-new-in-v15-user-switcher.png)

#### Lägesväxlare

Webbgränssnittet har delats upp i två områden: Spelare och Inställningar.

Detta bör göra webbgränssnittet mer intuitivt och enklare att navigera genom att minska antalet klick som behövs.

![Exempel på lägesomkopplaren](@site/docs/img/whats-new-in-v15-mode-switcher.png)

#### Pin-kod inloggningar

Du kan nu aktivera pinkodsinloggningar i serverinställningarna.

![Exempel på pinkodvyn](@site/docs/img/whats-new-in-v15-pin-code.png)

#### Dynamisk säsongsmetadata

Säsonger av tv-program har ibland sina egna uppgifter som titlar och omslagsbilder, så nu visar vi det på säsongssidorna.

![Exempel på säsongsvy](@site/docs/img/whats-new-in-v15-season-metadata.png)

### v14 (2022-12-13)

De största förändringarna här innebar möjligheten att kontrollera åtkomsten till ditt innehåll. Detta inkluderar förbättringar av användarkonton som avatarer och uppspelningsstatus per användare, samt möjligheten att visa olika innehåll till olika enheter och mediespelare/renderare.

![Exempel på att blockera en renderare](@site/docs/img/whats-new-in-v14-block-renderer.png)

Vi har också lagt till möjligheten att lägga till en TMDB API-nyckel för att manuellt lägga till och redigera metadata för TV-serier och videor, och för att markera TV-serier och filmer som helt uppspelade.

![Exempel på redigering av metadata](@site/docs/img/whats-new-in-v14-tmdb-edit-metadata.png)

[Se mer information på sidan Nyheter](https://support.universalmediaserver.com/14.x/whats-new-in-v14)

### v13 (2022-12-13)

Den här utgåvan handlade om 3D och virtuell verklighet, ledd av bidragsgivaren threedguru.

![Delat innehåll](@site/docs/img/history-v13.png)

[Se mer information i releasemeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=15489)

### v12 (2022-11-29)

Detta var en fullständig omskrivning av vårt GUI med hjälp av moderna verktyg i webbläsaren, med stor ansträngning av SurfaceS och js-kyle.

Detta introducerade också begreppet autentisering, användare och grupper.

![Autentisering](@site/docs/img/history-v12-1.png)

En annan förändring är att området Delat innehåll har förenats, där det innan var uppdelat mellan lokalt innehåll och webbinnehåll, nu finns de i samma lista.

![Delat innehåll](@site/docs/img/history-v12-2.png)

[Se mer information i releasemeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=15459)

### v11 (2022-05-27)

Vi förbättrade webbgränssnittet på många sätt, inklusive mer omfattande data som logotyper och bakgrunder till TV-serier, filmer och avsnitt, förbättrad enhetsdetektering, förbättrad nätverkstillståndsdetektering/återställning, videouppspelning och sökning, förbättrad API-metadatamatchning, HLS-omkodning för alla enheter och mer!

![Webbgränssnittsöversikt](@site/docs/img/history-v11.gif)

Det här var vår första version med vår nya superstar-utvecklare, SurfaceS, som lade mycket på den här utgåvan.

[Se mer information i releasemeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=15141)

### v10 (2021-01-12)

Här fokuserade vi på att göra vår rika metadata mer användbar.

Vi har lagt till nya mappar i mediebiblioteket, inklusive "Filter efter information", som låter dig bläddra bland videorna efter skådespelare, genre, land, regissör, ​​IMDb-betyg och släppdatum.

Webbgränssnittet fick mycket mer funktionalitet genom att låta dig klicka på ett objekt som en skådespelare eller genre av en video för att se andra matchningar för den personen eller genren (eller annan metadata). Vi har lagt till några snabblänkar till framsidan av webbgränssnittet, som Nyligen tillagda, Pågår, Mest spelade, etc.

Miniatyrer för TV-serier har nu ikonen för fullt uppspelad om alla avsnitt har spelats upp:

![Fullspelad TV-serie](@site/docs/img/history-v10.png)

Vi välkomnade även ik666 till utvecklingsteamet, som har lagt till ett nytt API för integrationer och avsevärt förbättrat UPnP-stödet.

[Se mer information i releasemeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=14535)

### v9 (2019-09-06)

Inget behov av att installera Java längre!

[Se mer information i releasemeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=13765)

### v8 (2019-03-29)

Den här versionen fokuserade på att göra det enklare att njuta av strömmande webbinnehåll som vodcasts, podcasts, internetradio, YouTube-kanaler och annat strömmande webbinnehåll genom att lägga till fliken Delat innehåll.

[Se mer information i releasemeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=13523)

### v7 (2018-03-27)

Detta var versionen för att fokusera på våra dynamiska mediabläddringsfunktioner med mappen Media Library.

Vi lade till upptäckt av filmer och TV-serier och lade även till mappvisning så att filer automatiskt kunde upptäckas i delade mappar

Vi hade också turen att ha mik_s, vår forummoderator, med oss ​​vid denna tidpunkt, som gör ett fantastiskt jobb på denna plats!

[Se mer information i releasemeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=12407)

### v6 (2016-01-30)

Här lade vi till "Fullt spelad action" med överläggsikoner och filhantering, vilket var mycket efterlängtat.

Vi välkomnade också Nadahar till teamet, som förbättrade stabilitet, loggning och språkstöd.

Tack vare hans Crowdin-integrering har vi haft 523 bidragsgivare till våra 40 språk!

[Se mer information i releasemeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=6037)

### v5 (2015-01-25)

I den här utgåvan lade vi till stöd för UPnP-anslutningar och uppspelning, vilket innebar att communityn kunde ansluta till många fler enheter! Till stor del tack vare skeptikerna för det.

Vi lade också till vårt första pass på IMDb-metadata, men vi hade ännu inte vårt eget API. Vi har OpenSubtitles att tacka för detta, och ber om ursäkt för all förfrågningar som skräppost under dessa dagar!

[Se mer information i releasemeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=2901)

### v4 (2014-07-25)

Det första webbgränssnittet lades till, äntligen gav vi UMS-gemenskapen möjligheten att komma åt innehåll via sina webbläsare!

Vi har också lagt till stöd för casting och möjligheten att omkoda till AAC.

[Se mer information i releasemeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=2032)

### v3 (2013-11-01)

V3 var en enorm utgåva, och det var då vi verkligen började dra ifrån PS3MS med massor av våra egna funktioner.

Vi har lagt till mapparna Nya medier och Nyligen spelade, återuppta uppspelningen, försköna filnamn och en startkonfigurationsguide.

Vi välkomnade också valib till teamet, som fortfarande bidrar idag!

[Se mer information i releasemeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=1295)

### v2 (2012-10-31)

Med v2 kom tillägget av fliken Plugin Management som kopplade till vår centraliserade plugin-databas, och vi var återigen de första att introducera en funktion; Live undertexter, där du kan strömma undertexter i farten från din renderare.

[Se mer information i releasemeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=325)

### v1 (2012-05-31)

Dessa tidiga versioner fokuserade på den "universella" aspekten av det nya programmet, genom att lägga till stöd för dussintals nya enheter.

Vi var också den första mediaservern som stödde smooth motion, en bildruteinterpolationsfunktion som nu kommer med varje TV, men då var det bara i nya, avancerade TV-apparater.

Vår andra utvecklare, SharkHunter, kom också med oss ​​inom de första dagarna.

[Se mer information i releasemeddelandet](https://www.universalmediaserver.com/forum/viewtopic.php?t=3)

### PS3 Media Server (2008)

Projektet som startade allt! Vi är en del av det projektet som startades 2008 av shagrath, som strax fick sällskap av SubJunk, grundaren av Universal Media Server.

PS3 var en fantastisk maskin för att spela media, men den stödde inte många videoformat, så PS3 Media Server använde många knep för att få den att spela vilken video du kunde kasta på den. Vi har tillämpat samma strategi för alla enheter och spelare.

![PS3 Media Server](@site/docs/img/history-pms.png)
