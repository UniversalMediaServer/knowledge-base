# Hur man spelar media

Den här artikeln kommer att förklara de fyra huvudsakliga sätten att spela upp video, ljud och bilder via UMS.

## 1: Spela från ett renderargränssnitt

När din renderare är ansluten till UMS via DLNA/UPnP visas den ofta i en meny som heter "Mediaservrar" eller något liknande, beroende på renderaren. Därifrån kan du gå in i UMS och bläddra till media du vill komma åt.

Implementeringen av detta varierar mycket per renderare, men kärnfunktionaliteten är densamma; navigera till ditt valda media och välj det att spela upp.

## 2: Tryck från UMS-gränssnittet till en renderare

Själva UMS-gränssnittet har förmågan att "pusha" media till renderare om de stöder UPnP-funktionen. Det är ett liknande koncept som gjutning.

1. Öppna UMS-gränssnittet och identifiera renderaren du vill skicka media till. I det här fallet är det Panasonic VIERA VT60 Series TV.  
   ![Öppna GUI](@site/docs/guides/img/how-to-play-media-1.png)
2. Klicka på renderingsbilden för att öppna kontrollpanelen  
   ![Renderer kontroll](@site/docs/guides/img/how-to-play-media-2.png)
3. Välj filen du vill trycka på genom att klicka på mappikonen nere till höger, så fylls den i nere till vänster. Om du inte ser spelarkontrollerna i det här fönstret, stöder inte din renderare den här funktionen. Var noga med att leta efter firmware/programvaruuppdateringar till din renderare eftersom de kan ha lagt till stöd för den  
   ![Fil vald](@site/docs/guides/img/how-to-play-media-3.png)
4. Nu kan du antingen skapa en spellista genom att klicka på plusikonen till omedelbart höger om inmatningsrutan, eller så kan du skicka filen till din renderare genom att klicka på uppspelningsikonen precis ovanför mitten av inmatningsrutan, vilket kommer att börja spela upp den på din renderare.

## 3: Spela på webbgränssnittet

Webbgränssnittet kan nås var som helst inom ditt lokala nätverk, inklusive på datorer och renderare. På många sätt erbjuder den vårt mest avancerade användargränssnitt och funktioner.

1. Öppna webbgränssnittet. Om du känner till adressen kan du gå till den, annars är ett enkelt sätt att klicka på webbgränssnittsknappen på vårt användargränssnitt  
   ![Öppna webbgränssnittet](@site/docs/guides/img/how-to-play-media-4.png)
2. Om du klickar på det öppnas webbgränssnittet i din standardwebbläsare. Därifrån kan du navigera till din fil och klicka för att spela upp den  
   ![Video på webbgränssnittet](@site/docs/guides/img/how-to-play-media-5.png)

## 4: Tryck från webbgränssnittet till en renderare

I likhet med ovan i alternativ 2 kan du skicka dina media till en renderare via vårt webbgränssnitt.

1. Klicka på den lilla cast-ikonen för en fil när du bläddrar i en katalog. Det är nere till höger på miniatyrbilden.  
   ![Cast-ikon](@site/docs/guides/img/how-to-play-media-6.png)
2. Det kommer att få en flytande minikontrollpanel att visas, som du kan använda för att styra uppspelningen av filen och hantera dynamiska spellistor om du vill.  
   ![Flytande kontrollpanel](@site/docs/guides/img/how-to-play-media-7.png)
