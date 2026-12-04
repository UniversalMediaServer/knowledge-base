# Hur man förbättrar stödet för min enhet

Om din enhet inte kan göra något, som att bläddra i mappar eller spela upp en fil, kan det vara möjligt för dig att åtgärda det genom att ändra inställningarna i renderarens konfigurationsfil. Olika enheter/renderare/klienter kommunicerar med servrar som UMS på olika sätt, så konfigurationsfilen talar om för UMS hur man talar samma språk som din enhet.

Varje konfigurationsprofil har två syften:
- Tillåt UMS att känna igen en specifik renderare när den försöker ansluta
- Definiera den renderarens möjligheter

Vi har en standardkonfigurationsfil för renderare som innehåller dokumentation om alla våra renderingsinställningar. Se den senaste versionen på https://github.com/UniversalMediaServer/UniversalMediaServer/blob/master/src/main/external-resources/renderers/DefaultRenderer.conf

## Lägger till stöd för en okänd enhet

När UMS inte känner igen din enhet betyder det att ingen av renderarens konfigurationsprofiler matchar din enhet. Resultatet är att UMS visar en `Unknown Renderer`, och eftersom den inte känner till din renderares möjligheter kan den inte ge optimerad utdata för din enhet.

Lösningen är att prova att skapa din egen renderarkonfigurationsfil.
1. Gör en kopia av .conf-filen som är närmast din enhet. Om din Samsung-TV till exempel inte känns igen kan en av Samsungs TV-konfigurationer vara ett bra ställe att börja ifrån.

1. Gå till fliken `Logs` i UMS och leta efter texten `Media-renderaren kändes inte igen. Möjlig identifiering av HTTP-rubriker:`. Den informationen är vad som behövs för att få UMS att känna igen din enhet.

1. I din nya .conf-fil letar du efter raden som definierar `UserAgentSearch` och/eller `UpnpDetailsSearch` och ersätter värdena med den identifierande informationen.

1. Bläddra och spela upp vissa media på din enhet. Notera vilken media som hade problem med att spela upp. Nu kan du gå vidare till nästa avsnitt för att förbättra stödet för din enhet.

## Förbättra stödet för en enhet

1. Om något av dina media har problem med att spela, bör renderarens konfiguration ändras tills den fungerar. Se [DefaultRenderer.conf](https://raw.github.com/UniversalMediaServer/UniversalMediaServer/master/src/main/external-resources/renderers/DefaultRenderer.conf) för en fullständig lista med alternativ. De vanligaste att ändra är:
    ```
    Video
    Ljud
    Bild
    TranscodeVideo
    TranscodeAudio
    SeekByTime
    Stöds
    ```
    Se till att du inte har `MediaInfo = false` i din nya konfiguration, eftersom det kommer att stoppa `Supported`-linjerna från att fungera.

1. För att säkerställa att omkodning fungerar på din enhet, spela upp en fil från mappen `#--TRANSCODE--#`. Spela en av `FFmpeg`-posterna i den mappen. Om den spelar fungerar omkodningen.

1. Raderna `Supported` måste fyllas i för att tala om för UMS vilka filer din enhet stöder inbyggt. Det kan vara en bra idé att hitta manualen för din enhet online och använda den för att fylla i dessa rader.

1. Förutom det kan du ta en titt på andra renderarkonfigurationer i mappen "renderers" i din installationskatalog för att se vad de gör. Ibland behöver du hjälp, som vi kan ge dig på vårt forum, och kom ihåg att berätta om förbättringen när du gör den, så att andra användare med din enhet kan dra nytta av åtgärden. Vi kommer att kreditera dig i vårt releasemeddelande och ändringslogg.
