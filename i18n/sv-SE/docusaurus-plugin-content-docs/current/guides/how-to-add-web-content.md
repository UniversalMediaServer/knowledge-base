# Lägg till webbinnehåll

Här får du lära dig att lägga till webbinnehåll.

## Videoflöden

Du kan prenumerera på videoflöden och kanaler genom att ange länken till RSS-flödet. För YouTube räcker länken till kanalen.

### 1: Gå till avsnittet Delat innehåll

Öppna menyn i UMS-inställningarna i webbläsaren och välj Delat innehåll.  
![Inställningsmenyn](@site/docs/guides/img/how-to-add-web-content-1-shared-content.png)

### 2: Öppna dialogrutan ”Lägg till nytt delat innehåll”

Klicka på ”Lägg till nytt delat innehåll”. I dialogrutan som öppnas kan du lägga till olika typer av medieinnehåll. Välj först typen ”Videoflöde”.  
![Dialogrutan där du väljer typ av delat innehåll](@site/docs/guides/img/how-to-add-web-content-2-add-modal.png)

### 3: Lägg till ditt flöde

Här kan du lägga till ditt flöde

#### Namn

Fältet ”Namn” går inte att ändra för videoflöden eftersom namnet hämtas från själva flödet.

#### Sökväg

Fältet ”Sökväg” anger var i mappstrukturen som UMS ska visa flödet. Om du till exempel anger `Web/YouTube Channels` visas flödet i mappen `YouTube Channels` under `Web`. På så vis kan du ordna innehållet som du vill. Det är särskilt praktiskt om du använder UMS för att samla flöden från olika källor.

#### Källa/URL

Det här är länken till videoflödet. Länken brukar sluta på `.xml`. För YouTube kan du ange kanalens adress direkt, till exempel `https://www.youtube.com/@kurzgesagt`.

#### Auktoriserade grupper

I fältet ”Auktoriserade grupper” kan du begränsa åtkomsten till vissa grupper i UMS. Grupperna är kopplade till användare eller enheter. Se [Säkerhet och integritet](../configuration/security-and-privacy.md#link-person-to-renderer) för mer information.

När du är klar klickar du på ”Lägg till”.

### Flödenas ordning

Om länken är giltig fylls fältet ”Namn” i automatiskt. Dra flödet uppåt eller nedåt för att ändra ordningen.  
![Listan över delat innehåll där du kan ändra ordningen](@site/docs/guides/img/how-to-add-web-content-3-see-name-and-sort.png)

### Spara ändringar

Upprepa stegen för att lägga till eller ändra mer innehåll. Klicka sedan på ”Spara” längst ner på sidan. Nu kan du se innehållet på dina enheter:  
![Exempel på ett videoflöde i webbspelaren](@site/docs/guides/img/how-to-add-web-content-4-feed-player.png)