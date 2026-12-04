# Hur man lägger till webbinnehåll

Den här artikeln kommer att förklara hur du lägger till webbinnehåll.

## Videoflöden

Du kan prenumerera på videoflöden/kanaler genom att lägga till RSS-flödeslänkarna, eller när det gäller YouTube, skriv bara in länken till kanalen.

### 1: Gå till avsnittet Delat innehåll

I UMS-inställningarna i din webbläsare, öppna menyn och välj Delat innehåll  
![Inställningsmeny](@site/docs/guides/img/how-to-add-web-content-1-shared-content.png)

### 2: Öppna modalen "Lägg till nytt delat innehåll".

När du väljer knappen "Lägg till nytt delat innehåll" öppnas en modal som låter dig lägga till vilken typ av media som helst. Det första steget är att välja typen "Videoflöde".  
![Ny alternativ för delat innehåll](@site/docs/guides/img/how-to-add-web-content-2-add-modal.png)

### 3: Lägg till ditt flöde

Här kan du lägga till ditt flöde

#### Namn

Fältet "Namn" är inaktiverat för videoflöden, eftersom flödena definierar sina egna namn.

#### Väg

Fältet "Sökväg" definierar katalogstrukturen som kommer att visas av UMS. Om du till exempel anger "Webb/YouTube Channels", kommer ditt flöde att finnas i katalogen "YouTube Channels", kapslat i "Web"-katalogen. Detta låter dig organisera ditt innehåll hur du vill, och är särskilt användbart när du har olika flödesleverantörer och du använder UMS har alla på samma plats.

#### Källa/URL

Det här är länken till videoflödet. Det kommer vanligtvis att sluta på `.xml`, men vi hanterar YouTube på ett annat sätt för att acceptera en kanal-URL direkt, så att du kan ange t.ex. `https://www.youtube.com/@kurzgesagt`

#### Auktoriserade grupper

Fältet "Auktoriserade grupper" låter dig göra detta flöde endast tillgängligt för vissa grupper definierade i UMS som är associerade med olika användare och/eller enheter. Se [Säkerhet och integritet](../configuration/security-and-privacy.md#link-person-to-renderer) för mer information.

När du är nöjd med alternativen du angett väljer du knappen "Lägg till".

### Foderordning

Om flödeslänken var giltig bör du nu se "Namn"-fältet ifyllt, och nu kan du dra flödet uppåt eller nedåt för att styra ordningen  
![Delad innehållslista och beställningsförmåga](@site/docs/guides/img/how-to-add-web-content-3-see-name-and-sort.png)

### Spara ändringar

Du kan upprepa de föregående stegen för att lägga till/redigera mer innehåll, och när du är nöjd med dina ändringar väljer du knappen "Spara" längst ner på sidan. Nu kan du se ditt innehåll på dina enheter:  
![Exempel på ett videoflöde på webbspelaren](@site/docs/guides/img/how-to-add-web-content-4-feed-player.png)