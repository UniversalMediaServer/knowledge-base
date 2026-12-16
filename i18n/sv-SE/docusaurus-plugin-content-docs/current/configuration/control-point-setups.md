# System med två eller tre enheter

Ett mediesystem med UPnP kan vara uppbyggt på två sätt. UMS fungerar olika beroende på vilket du använder.

I ett system med **två enheter** bläddrar du i biblioteket och spelar upp innehållet på samma enhet. Det kan vara en tv, en strömningsbox eller en mobilapp som först visar mapparna och sedan spelar upp spåret. Det är alltså samma enhet som begär listan och ljudet.

I ett system med **tre enheter** är de åtskilda. En _kontrollpunkt_, exempelvis en mobilapp eller ett webbgränssnitt, visar biblioteket och talar om för en _uppspelningsenhet_ vad den ska spela upp. Inget ljud passerar genom appen. Den talar bara om för uppspelningsenheten var ljudet finns. Så fungerar ofta nätverksspelare i en stereoanläggning. En särskild enhet spelar upp musiken och du styr den från en annan enhet.

## Varför UMS behöver skilja på fallen

UMS väljer hur ett spår ska skickas utifrån vad mottagaren klarar. En spelare som inte kan avkoda FLAC får en omkodad ström. En spelare med FLAC-stöd får filen i original.

Med två enheter är valet enkelt eftersom det är samma enhet som begär listan och spelar upp spåret.
Med tre enheter kommer begäran om listan från telefonen och begäran om ljudet från nätverksspelaren. Om UMS utgick från telefonen skulle nätverksspelaren få ljud i ett format som valts för telefonen.

## Hur UMS skiljer dem åt

```
# Kräv konton och inloggning. På som standard.
authentication_enabled = TRUE
```

Med autentisering **på** knyter UMS uppspelningen till den användare som bläddrade i biblioteket. Då kan användaren spela upp just det innehåll som kontot har rätt att se. Det passar hushåll där flera konton har olika behörigheter och förutsätter ett system med två enheter.

Med autentisering **av** utgår UMS inte längre från att båda förfrågningarna kommer från samma enhet. När ljudet begärs identifierar UMS uppspelningsenheten utifrån avsändarens adress och de uppgifter enheten själv skickar. UMS avgör sedan om ljudet behöver omkodas för _den_ enheten. Den enhet som begärde listan behandlas då som en kontrollpunkt.

UMS kan skilja på kontrollpunkten och uppspelningsenheten även när de körs på samma dator och delar adress. De identifieras också utifrån de uppgifter de själva skickar.

## Välj inställning

Vilket alternativ som passar beror på hur systemet används. För bredast möjliga kompatibilitet kan du stänga **av** autentiseringen. Då använder UMS inga konton. Du kan inte styra åtkomsten per användare, och allt som delas blir synligt för alla enheter på nätverket som kan nå UMS. Om du behöver begränsa åtkomsten kan du ange vilka enheter som får nå UMS. Se [Säkerhet och integritet](/configuration/security-and-privacy).

Låt autentiseringen vara **på** om spelarna själva bläddrar i biblioteket och spelar upp innehållet, eller om användarna behöver olika behörigheter. Detta är standard.
