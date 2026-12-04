---
sidebar_position: 2
---

# Vad är nytt i v16

## Översikt

Huvudmålen för v16 var att göra det enklare för människor att fortsätta titta på tv-serier och att förbättra stödet för internetradio.

En snabb översikt över ändringarna i denna version är:
- Lade till en **Continue Watching**-mapp till mediebiblioteket.
- Lade till stöd för **[DI.fm (AudioAddict)](https://www.di.fm/) Events and Playlists**
- Lade till **[RadioBrowser](https://www.radio-browser.info/)** stöd för att hitta och lägga till radiostationer i spellistor på serversidan.
- Tillagt stöd för **3-box-konfiguration**
- Lade till stöd för **gilla/betyg** och **uppdatering av albumomslag** för alla mediatyper (som videor, spellistor, mappar, etc.) via renderare och mediaspelare (förut var det bara tillgängligt för ljud)
- Lagt till stöd för **uppdatering av renderare** om specifika filer och behållare som har ändrats
- Ökad startprestanda med **~95%**, samt serverns svarsförmåga vid skanning av filer
- Förbättrad **serverrespons** vid skanning av filer
- Moderniserade kodbasen genom att uppdatera **8 stora beroendeversioner**

## Nya funktioner

### Fortsätt titta på mappen

Den visar alla videor som är på gång, samt nästa avsnitt för pågående tv-serier, sorterade efter senast spelade.

Innehållet i mappen - och innehållet i tv-seriemapparna i den - är dynamiskt.

Så om du är uppdaterad om din TV-serie kommer dess mapp att försvinna, och när ett nytt avsnitt läggs till kommer det att dyka upp igen.

Det första avsnittet i varje tv-seriemapp är det du är uppe på; om du är halvvägs genom avsnitt S01E02 kommer du att se det, och när det är helt uppspelat kommer du att se S01E03 om det finns.

![en video som visar mappen Fortsätt titta](@site/docs/img/whats-new-in-v16-continue-watching.gif)

### DI.fm (AudioAddict)

Lade till stöd för [DI.fm (AudioAddict)](https://www.di.fm/) evenemang och spellistor

Se vår dokumentation för [Audio Addict](./configuration/audio-addict), [Internet Radio](./configuration/internet-radio) och videon med [NextCP/2](https://sf666.github.io/nextcp2/) nedan för mer:

[![en videominiatyrbild för DI.fm](@site/docs/img/whats-new-in-v16-difm.png)](https://github.com/user-attachments/assets/61d680d0-911b-4cd6-a564-cffe831b)00

### RadioBrowser

Lade till stöd för [RadioBrowser](https://www.radio-browser.info/) för att hitta och lägga till radiostationer i spellistor på serversidan. Sök stöder:
- Stationens namn
- Land
- Språk
- Genre

Se vår [RadioBrowser](./configuration/radiobrowser) dokumentation och videon med [NextCP/2](https://sf666.github.io/nextcp2/) nedan för mer:

[![en videominiatyr för RadioBrowser-stöd](@site/docs/img/whats-new-in-v16-radiobrowser.png)](https://github.com/user-attachments/assets/38193429-f478-4284-aa67-de2fd53a)

### 3-box konfiguration

Tillagt stöd för att köra i 3-box-läge, vilket är när det finns 3 enheter (boxar) involverade i uppspelning:
1. Servern (UMS)
2. En kontrollpunkt (ofta ett telefon- eller webbläsargränssnitt)
3. En renderare/mediaspelare

Se [Inställningar med två boxar och tre boxar](./configuration/control-point-setups) för mer.

### Gilla/betygsätt via renderare

Tillagt stöd för att gilla/betygsätta alla mediatyper (som videor, spellistor, mappar, etc.) via renderare och mediaspelare (förut var det bara tillgängligt för ljud)

Se videon med [NextCP/2](https://sf666.github.io/nextcp2/) nedan för mer:

[![en videominiatyr för att gilla och betygsätta stöd](@site/docs/img/whats-new-in-v16-like.png)](https://github.com/user-attachments/assets/f6c6085c-dbf0-491b-afd3-ef7bc490caa)

### Uppdaterar albumomslag via renderare

Tillagt stöd för uppdatering av albumomslag för alla mediatyper (som videor, spellistor, mappar, etc.) via renderare och mediaspelare (förut var det bara tillgängligt för ljud)

Se videon med [NextCP/2](https://sf666.github.io/nextcp2/) nedan för mer:

[![en videominiatyr för uppdatering av albumomslag](@site/docs/img/whats-new-in-v16-album-art.png)](https://github.com/user-attachments/assets/5f5739b2-77da-43d3-b7e8-a53cd838)

## Brytande förändringar

Vi stöder inte längre x86 eller i586 (32-bitars) arkitekturer. Det betyder att vi inte gör följande 4 utgåvor: Linux ARMel, Linux ARMhf, Linux x86 och Windows x86.

Säkerhetskopieringar gjorda före v16 kommer inte att fungera efter v16, så om du har för vana att underhålla säkerhetskopior, se till att du lagrar din v15 separat till v16 tills du är säker på att den automatiska migreringen fungerade.

## Migration

Det finns inga specifika migreringssteg att vara medveten om.

Som med alla större uppdateringar, om du vill ha möjligheten att gå tillbaka till din nuvarande version innan du uppdaterar, kan du göra en säkerhetskopia av din profilkatalog, som innehåller din konfiguration och lokala databas. Du kan hitta platsen för den katalogen nära toppen av dina programloggar. Leta efter `Profilkatalog: [någon sida]/UMS`.
