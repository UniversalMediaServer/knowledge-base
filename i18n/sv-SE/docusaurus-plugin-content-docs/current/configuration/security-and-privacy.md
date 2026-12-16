# Säkerhet och integritet

## Introduktion

UMS delar mediefiler på två sätt: via DLNA/UPnP till mediespelare och via HTTP(S) till webbläsare.

I webbgränssnittet kan du enkelt styra åtkomsten och skydda integriteten genom att använda konton med inloggning.

Mediespelare har i regel inget stöd för användarkonton, så alla enheter får vanligtvis tillgång till samma innehåll. Ibland vill du kunna begränsa åtkomsten. Om du till exempel har mapparna kids_safe och kids_unsafe kanske du vill att uppspelningsenheterna i barnens rum bara ska ha tillgång till kids_safe. Du kanske också delar nätverk med andra som inte ska ha tillgång till dina mediefiler, till exempel någon du bor med. Då kan du vilja blockera vissa uppspelningsenheter helt.

UMS erbjuder flera sätt att styra åtkomsten i sådana situationer.

## Tillåt eller blockera uppspelningsenheter och nätverksenheter som standard
Du kan välja vad som ska gälla som standard för uppspelningsenheter och nätverksenheter. Välj om åtkomst ska tillåtas eller nekas som standard. Ange sedan eventuella undantag i en lista över blockerade eller tillåtna enheter.

Det är användbart om du delar bostad med andra, har ett stort lokalt nätverk eller inte litar på alla som kan ansluta till det. Det är också användbart om ditt nätverk går via elnätet, eftersom grannarna då kan få oönskad åtkomst.

![Exempel på hur du ställer in åtkomst för nätverksenheter](@site/docs/img/whats-new-in-v14-network-allowblock-preference.png)

![Exempel på hur du ställer in åtkomst för uppspelningsenheter](@site/docs/img/whats-new-in-v14-renderer-allow-preference.png)

## Blockera eller tillåt uppspelningsenheter och nätverksenheter

När du har valt om okända uppspelningsenheter ska tillåtas eller blockeras som standard kan du skapa en lista över blockerade eller tillåtna enheter på startsidan i inställningarna.

![Exempel på hur du blockerar en uppspelningsenhet](@site/docs/img/whats-new-in-v14-block-renderer.png)

## Koppla en användare till en uppspelningsenhet

Du kan koppla användarkonton till uppspelningsenheter för att styra åtkomsten till innehåll och hålla reda på vad som spelats upp separat för varje konto.

Om du till exempel har en tv i vardagsrummet och en i sovrummet behöver det du tittar på i sovrummet inte påverka vad som visas på tv:n i vardagsrummet.

![Exempel på hur du kopplar ett konto till en uppspelningsenhet](@site/docs/img/whats-new-in-v14-assign-account-to-renderer.png)

## Begränsa delat innehåll till vissa grupper

Du kan välja att dela mappar eller webbinnehåll med vissa grupper. Du kan till exempel lägga till ett barn eller barnets enhet i gruppen ”Barn” och ge gruppen tillgång till mappen ”Familj”, men hålla innehållet i ”Skräck” och ”Endast för vuxna” utanför gruppen. Du kan också ge gruppen tillgång till webbflödet från Kurzgesagt och hålla historiepoddarna utanför.

![Exempel på hur innehåll delas med grupper](@site/docs/img/whats-new-in-v14-shared-content-group.png)

## Dölj mappar

Välj vilka virtuella mappar som ska visas. Dessa inställningar finns i filen UMS.conf. För att dölja vissa mappar när du bläddrar bland innehållet kan du ange värdet true för dem eller kryssa för dem på fliken Navigeringsinställningar i det avancerade gränssnittet.

```
hide_recently_played_folder =true
hide_new_media_folder =true
hide_video_settings =true
hide_transcode_folder =true
hide_empty_folders =true
hide_media_library_folder =true
hide_live_subtitles_folder =true
```

För att dölja webbmappen avmarkerar du Aktivera externt nätverk på fliken Allmänna inställningar i gränssnittets avancerade läge. Du kan också ange external_network = false i filen UMS.conf. Då slutar även den automatiska uppdateringen att fungera. Ändringar som görs i gränssnittet börjar gälla efter omstart.

## PIN-kod

Metoderna ovan begränsar åtkomsten för olika uppspelningsenheter. Den som kan använda en enhet som har tillgång till en mapp kan ändå öppna mappen. Om barnen kan använda vardagsrums-tv:n och den har tillgång till alla mediefiler kan även barnen komma åt dem. PIN-koden löser detta problem. Du kan skydda mappar och mediefiler med en PIN-kod som måste anges på själva uppspelningsenheten. Som standard anger du en följd av siffror (0–9), precis som med koden till ett bankkort. Vi rekommenderar en kod som bara innehåller siffror, eftersom andra tecken kan vara svåra att skriva på uppspelningsenheten. Om du vill ha en starkare kod kan du även använda bokstäver. Gör så här: Skapa filen UMS.code i samma mapp som UMS.conf. Lägg till regexp,code i filen. Här är regexp ett reguljärt uttryck, precis som i filen UMS.deny, och code är koden som ger tillgång till mappen eller mediefilen. Koden kan vara hur lång som helst. Till exempel:
```
.*private.*,1234
```

Med det här exemplet måste du ange koden 1234 om mappens eller mediefilens namn innehåller ordet ”private”. Koden gäller sedan i fyra timmar, om du inte ändrar giltighetstiden.

## Anpassad enhetskonfiguration

Du kan även ändra varje inställning för en viss enhet genom att skapa en egen enhetskonfiguration som ersätter UMS standardinställningar. Mer information finns i avsnittet om att skapa en anpassad enhetskonfiguration.

Så här kan du till exempel anpassa barnens tv:
- Klicka på knappen ”Anpassa enheten” uppe till höger i uppspelningsenhetens panel och ge konfigurationen ett namn.
- I den nya konfigurationsfilen som öppnas anger du de inställningar som ska gälla för tv:n. Så här kan du till exempel ändra servernamnet och välja andra mappar:
```
#----------------------------------------------------------------------------
# Anpassad enhetsprofil
# Se DefaultRenderer.conf för beskrivningar av alla möjliga renderingsalternativ
# och UMS.conf för programalternativ.

# Inställningarna i den här filen ersätter standardinställningarna för de Sony Bravia EX-enheter som anges nedan.
# Ange enheternas UUID (eller adress om UUID saknas). Skilj flera enheter åt med kommatecken.

device = uuid:7744ff6c-541f-48a8-0878-05fdebf240db
server_name = Kid Stuff
folders = c:\kids\stuff, c:\kids\otherstuff
```
