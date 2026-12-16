---
sidebar_position: 2
---

# Nyheter i version 16

## Översikt

De viktigaste målen för version 16 var att göra det enklare att fortsätta titta på tv-serier och att förbättra stödet för internetradio.

Några nyheter i versionen:
- Mediebiblioteket har fått mappen **Fortsätt titta**.
- Stöd för **evenemang och spellistor från [DI.fm (AudioAddict)](https://www.di.fm/)**.
- Med **[RadioBrowser](https://www.radio-browser.info/)** kan du hitta radiostationer och lägga till dem i spellistor på servern.
- Stöd för **system med tre enheter**.
- Du kan nu **gilla och betygsätta** alla slags medier och **byta omslagsbilder** för exempelvis videor, spellistor och mappar via uppspelningsenheter och mediespelare. Tidigare var det bara möjligt för ljud.
- UMS **meddelar uppspelningsenheterna** vilka filer och behållare som har ändrats.
- Prestandan vid start har förbättrats med **cirka 95 %**, och servern svarar snabbare medan filer genomsöks.
- **Servern svarar snabbare** under genomsökningen av filer.
- Åtta beroenden har uppdaterats till **nya huvudversioner**.

## Nya funktioner

### Mappen Fortsätt titta

Här visas alla videor du börjat titta på samt nästa avsnitt av de serier du följer. Det senast spelade visas först.

Innehållet i både huvudmappen och undermapparna för tv-serier uppdateras automatiskt.

När du har sett alla tillgängliga avsnitt försvinner seriens mapp. Den visas igen när ett nytt avsnitt läggs till.

Det första avsnittet i varje seriemapp är det du ska fortsätta med. Om du har sett halva S01E02 visas det avsnittet. När du har sett klart det visas S01E03, om det finns.

![en video som visar mappen Fortsätt titta](@site/docs/img/whats-new-in-v16-continue-watching.gif)

### DI.fm (AudioAddict)

Stöd för evenemang och spellistor från [DI.fm (AudioAddict)](https://www.di.fm/).

Läs mer om [Audio Addict](./configuration/audio-addict) och [internetradio](./configuration/internet-radio), eller se videon nedan där [NextCP/2](https://sf666.github.io/nextcp2/) används:

[![Miniatyrbild för videon om DI.fm](@site/docs/img/whats-new-in-v16-difm.png)](https://github.com/user-attachments/assets/61d680d0-911b-4cd6-a564-cffc51b05e83)

### RadioBrowser

Med [RadioBrowser](https://www.radio-browser.info/) kan du hitta radiostationer och lägga till dem i spellistor på servern. Du kan söka efter:
- Stationens namn
- Land
- Språk
- Genre

Läs mer i [dokumentationen om RadioBrowser](./configuration/radiobrowser) eller se videon nedan med [NextCP/2](https://sf666.github.io/nextcp2/):

[![Miniatyrbild för videon om RadioBrowser](@site/docs/img/whats-new-in-v16-radiobrowser.png)](https://github.com/user-attachments/assets/38193429-f478-4284-aa67-de2fd5a3da6e)

### System med tre enheter

UMS kan nu användas i ett system där uppspelningen är fördelad på tre enheter:
1. Servern (UMS)
2. En kontrollpunkt (ofta en mobilapp eller ett webbgränssnitt)
3. En uppspelningsenhet eller mediespelare

Läs mer i [System med två eller tre enheter](./configuration/control-point-setups).

### Gilla och betygsätt från uppspelningsenheter

Du kan nu gilla och betygsätta alla slags medier, exempelvis videor, spellistor och mappar, via uppspelningsenheter och mediespelare. Tidigare var det bara möjligt för ljud.

Se hur det fungerar i videon nedan, där [NextCP/2](https://sf666.github.io/nextcp2/) används:

[![Miniatyrbild för videon om gillamarkeringar och betyg](@site/docs/img/whats-new-in-v16-like.png)](https://github.com/user-attachments/assets/f6c6085c-dbf0-491b-afd3-ef7bc490caaa)

### Byt omslagsbilder från uppspelningsenheter

Du kan nu byta omslagsbilder för alla slags medier, exempelvis videor, spellistor och mappar, via uppspelningsenheter och mediespelare. Tidigare var det bara möjligt för ljud.

Se hur det fungerar i videon nedan, där [NextCP/2](https://sf666.github.io/nextcp2/) används:

[![Miniatyrbild för videon om att byta omslagsbild](@site/docs/img/whats-new-in-v16-album-art.png)](https://github.com/user-attachments/assets/5f5739b2-77da-43d3-b7e8-a53cd938cdb8)

## Ändringar som påverkar kompatibiliteten

Vi stöder inte längre 32-bitarsarkitekturerna x86 och i586. Därför ger vi inte längre ut versioner för Linux ARMel, Linux ARMhf, Linux x86 eller Windows x86.

Säkerhetskopior från äldre versioner fungerar inte efter uppgraderingen till version 16. Spara kopian från version 15 separat från kopian för version 16 tills du har kontrollerat att den automatiska migreringen gick bra.

## Migrering

Migreringen kräver inga särskilda åtgärder.

Om du vill kunna återgå till din nuvarande version kan du, som inför alla större uppdateringar, säkerhetskopiera profilkatalogen innan du uppdaterar. Den innehåller dina inställningar och din lokala databas. Sökvägen till katalogen står i början av programmets loggar. Leta efter `Profile directory: [some page]/UMS`.
