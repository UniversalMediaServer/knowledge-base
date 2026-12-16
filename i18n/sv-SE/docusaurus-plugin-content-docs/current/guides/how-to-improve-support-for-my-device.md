# Förbättra stödet för din enhet

Om din enhet till exempel har problem med att visa mappar eller spela upp en fil kan du ibland lösa problemet genom att ändra inställningarna i uppspelningsenhetens konfigurationsfil. Olika uppspelningsenheter och andra klienter kommunicerar på olika sätt med servrar som UMS. Konfigurationsfilen anger hur UMS ska kommunicera med just din enhet.

Varje konfigurationsprofil har två syften:
- Hjälpa UMS att känna igen en viss uppspelningsenhet när den försöker ansluta
- Ange vilka funktioner enheten stöder

I standardkonfigurationen för uppspelningsenheter hittar du dokumentation om alla inställningar för dessa enheter. Se den senaste versionen på https://github.com/UniversalMediaServer/UniversalMediaServer/blob/master/src/main/external-resources/renderers/DefaultRenderer.conf

## Lägg till stöd för en okänd enhet

Om UMS inte känner igen enheten betyder det att ingen av de befintliga konfigurationsprofilerna passar den. UMS visar då `Okänd uppspelningsenhet`. Eftersom UMS inte vet vilka funktioner enheten stöder kan det inte anpassa utdata till den.

Prova då att skapa en egen konfigurationsfil för enheten.
1. Kopiera den .conf-fil som bäst motsvarar din enhet. Om det till exempel är en tv från Samsung som inte känns igen kan du börja med någon av konfigurationerna för Samsungs tv-apparater.

1. Öppna fliken `Loggar` i UMS och sök efter texten `Media renderer was not recognized. Possible identifying HTTP headers:`. Med den informationen kan du få UMS att känna igen din enhet.

1. Leta i den nya .conf-filen efter raden för `UserAgentSearch` eller `UpnpDetailsSearch`, eller båda om de finns. Byt ut värdena mot uppgifterna som identifierar enheten.

1. Bläddra bland mediefilerna på enheten och prova att spela upp några av dem. Anteckna vilka filer som inte gick att spela upp som de skulle. Nu kan du gå vidare till nästa avsnitt för att förbättra stödet för din enhet.

## Förbättra stödet för en enhet

1. Om en fil inte går att spela upp som den ska kan du justera uppspelningsenhetens konfiguration tills det fungerar. Se [DefaultRenderer.conf](https://raw.github.com/UniversalMediaServer/UniversalMediaServer/master/src/main/external-resources/renderers/DefaultRenderer.conf) för en fullständig lista med alternativ. De vanligaste att ändra är:
    ```
    Video
    Audio
    Image
    TranscodeVideo
    TranscodeAudio
    SeekByTime
    Supported
    ```
    Kontrollera att `MediaInfo = false` inte finns i den nya konfigurationen. Den inställningen gör att raderna med `Supported` inte fungerar.

1. Prova att spela upp en fil från mappen `#--OMKODNING--#` för att kontrollera att omkodningen fungerar på enheten. Välj en av `FFmpeg`-posterna i mappen för uppspelning. Om filen spelas upp fungerar omkodningen.

1. Ange på raderna med `Supported` vilka filer enheten kan spela upp utan omkodning. Enhetens handbok finns ofta på nätet och kan hjälpa dig att fylla i raderna.

1. Du kan även titta på konfigurationerna för andra uppspelningsenheter i mappen ”renderers” i installationsmappen för att se hur de är uppbyggda. Behöver du hjälp kan du fråga i vårt forum. Berätta gärna vilka ändringar som fungerade så att andra med samma enhet också kan dra nytta av dem. Vi tackar dig för ditt bidrag i utgåvemeddelandet och ändringsloggen.
