# Two-Box och Three-Box Setups

UPnP kan två sätt att ordna delarna av ett mediasystem, och UMS beter sig olika i varje.

I en **två-box**-installation är enheten som bläddrar i ditt bibliotek också enheten som spelar: en TV, en
streaming box, en telefonapp som visar mapparna och sedan spelar själva spåret. Enheten frågar
för listan och enheten som frågar efter ljudet är en och samma.

I en **tre-box**-inställning är de separata. En _kontrollpunkt_ — en app på din telefon eller en webb
gränssnitt — visar biblioteket och säger åt en _renderare_ att spela. Appen rör aldrig ljudet; det
pekar bara renderaren på det. Detta är det arrangemang som är typiskt för hi-fi-streamers, där en
en dedikerad enhet spelar och du styr den från någon annanstans.

## Varför UMS måste veta skillnaden

UMS bestämmer hur ett spår ska levereras baserat på vad den mottagande enheten kan hantera: en spelare som
kan inte avkoda FLAC får en konverterad ström, en som kan få filen orörd.

I ett setup med två boxar är beslutet enkelt, eftersom den som frågade efter listan är den som kommer att spela.
I en tre-box-inställning är det inte: begäran om listan kommer från din telefon, begäran om
ljud från streamern. Att bestämma sig utifrån telefonen skulle vara helt fel - det skulle skicka
streamern vad som än passar en telefon.

## Hur UMS skiljer dem åt

```
# Kräv konton och inloggning. På som standard.
authentication_enabled = TRUE
```

Med autentisering **på** kopplar UMS uppspelningen till identiteten som surfade, så att vad en användare är
får se är också vad den användaren får spela. Detta är rätt beteende för ett hushåll med
flera konton och åtkomst per användare, och det förutsätter ett arrangemang med två boxar.

Med autentisering **av** slutar UMS att anta att de två är likadana. Det avgör spelandet
enhet i det ögonblick som ljudet begärs, från själva begäran — dess adress och vad den säger
om sig själv — och fattar konverteringsbeslutet för _den_ enheten. Identiteten i bläddra
begäran förstås då som den kontrollpunkt den faktiskt är.

Två enheter som delar en adress, vilket händer när kontrollpunkten och renderaren körs på
samma maskin, skiljer sig fortfarande åt, eftersom de kännetecknas av vad de rapporterar om
sig själva snarare än bara på adressen.

## Att välja

Ingen av inställningen är mer korrekt än den andra; för maximal kompatibilitet, stäng av autentisering **av**. Priset är att UMS då inte har några konton: det finns ingen åtkomstkontroll per användare, och allt det delar är synligt för allt på nätverket som kan
nå den. Om det är ett problem, begränsa vilka enheter som överhuvudtaget kan nå UMS - se
[Säkerhet och integritet](/configuration/security-and-privacy).

Lämna den **på** om dina spelare surfar och spelar för sig själva, eller om du behöver per-användare
separation. Detta är standard.
