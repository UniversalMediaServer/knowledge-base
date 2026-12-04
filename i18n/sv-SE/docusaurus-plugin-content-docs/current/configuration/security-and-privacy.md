# Säkerhet och sekretess

## Introduktion

UMS servar media på två huvudsakliga sätt - via DLNA/UPnP som ska konsumeras via mediaspelares appar och via HTTP(S) som ska konsumeras via webbläsare.

Webbläsare har enkel säkerhet och integritetskontroll genom att ha användarkonton med inloggningar.

Mediespelarappar stöder i allmänhet inte konceptet "användare", så vanligtvis får varje enhet samma innehåll. Det här kanske inte är vad du vill. Om du till exempel har två mappar kids_safe och kids_unsafe kanske du vill begränsa renderarna i barnrummet till att bara ha tillgång till mappen kids_safe. En annan vanlig situation är att du är på samma nätverk som personer du inte vill ska ha tillgång till dina media, som lägenhetskompisar, så du vill blockera vissa renderare helt.

UMS tillhandahåller ett antal metoder för att kontrollera åtkomst i dessa situationer.

## Tillåt eller blockera renderare eller nätverksenheter som standard
Du kan välja standardstrategin för renderare och nätverksenheter. Du kan tillåta eller neka som standard, med avslagslistor och godkännandelistor, för fullständig kontroll.

Detta är användbart för delade livssituationer eller lokala nätverk med breda/lågt förtroende. Det är också användbart för dig som använder powerline-adaptrar för ditt nätverk eftersom det kan resultera i oönskad åtkomst från grannar.

![Exempel på hur man ställer in preferenser för nätverkstillstånd](@site/docs/img/whats-new-in-v14-network-allowblock-preference.png)

![Exempel på hur man ställer in preferens för renderare](@site/docs/img/whats-new-in-v14-renderer-allow-preference.png)

## Blockera/tillåt renderare och nätverksenheter

När du har valt om du vill tillåta eller blockera okända renderare som standard, kan du bygga din denylist eller godkännandelista från hemskärmen i inställningsområdet.

![Exempel på hur man blockerar en renderare](@site/docs/img/whats-new-in-v14-block-renderer.png)

## Länka person till renderare

Du kan länka användarkonton till renderare/enheter, så att du kan ha oberoende innehållsåtkomst och uppspelningsspårning.

Om du till exempel har en TV i vardagsrummet och en annan i ditt sovrum, behöver inte vardagsrums-TV:n påverkas av vad du tittar på i ditt sovrum.

![Exempel på hur man tilldelar ett konto till en renderare](@site/docs/img/whats-new-in-v14-assign-account-to-renderer.png)

## Begränsa delat innehåll till vissa grupper

Du kan nu välja att dela kataloger eller onlineinnehåll med vissa grupper. Till exempel, om du har en person (eller en enhet som är tilldelad en person) som är ett barn, kan du tilldela dem till gruppen "Barn" och ge den gruppen åtkomst till katalogen "Familj", men inte innehållet "Skräck" eller "Endast vuxna". Eller ge dem tillgång till Kurzgesagt webbflöde, men inte historikpodcasterna.

![Exempel på delat innehållsgrupper](@site/docs/img/whats-new-in-v14-shared-content-group.png)

## Döljer mappar

Kontrollera synligheten för de virtuella mapparna. Dessa inställningar finns i filen UMS.conf. Om du vill dölja vissa mappar medan du surfar ställer du bara in deras värde på sant eller markerar dem på fliken Navigation/Dela-inställningar i det avancerade GUI-läget.

```
hide_recently_played_folder =true
hide_new_media_folder =true
hide_video_settings =true
hide_transcode_folder =true
hide_empty_folders =true
hide_media_library_folder =true
hide_live_subtitles_folder =true
```

För att dölja webbmappen måste du avmarkera Aktivera externt nätverk i fliken Allmän konfiguration i det avancerade GUI-läget eller ändra värdet för `external_network =' till false i din UMS.conf fil. Detta kommer att få bieffekten att den automatiska uppdateringen inte fungerar. Ändringarna som görs från GUI kommer att träda i kraft efter en omstart.

## PIN-kod

Alla ovanstående metoder begränsar åtkomst från olika renderare. Men om du kan få tillgång till en rendering som tillåts se en mapp kommer dessa metoder inte att hjälpa dig (om barnen har tillgång till TV:n i vardagsrummet som har tillgång till alla media så har de tillgång till det mediet). PIN-koden löser detta problem. Det låter dig dölja mappar/media bakom en PIN-kod som du måste ange FRÅN renderingen. Som standard är inmatningen en sekvens av siffror (0-9) precis som en ATM-kod. Jag rekommenderar starkt att du använder sifferbaserade koder eftersom det blir svårt att skriva in från renderaren. Men om du är extra paranoid kan du lägga till bokstäver. Det fungerar enligt följande: Lägg till en fil som heter UMS.code i samma katalog som din UMS.conf och till den filen lägg till regexp,code där regexp är ett reguljärt uttryck precis som i filen "UMS.deny" och kod är koden som ger åtkomst till mappen/mediet. Det finns ingen längdreglering på koden. Till exempel:
```
.*privat.*,1234
```

Tvingar dig att ange en kod om mappen/mediet innehåller ordet "privat" och rätt kod är 1234. Koden är då giltig i 4 timmar (om du inte ändrar den tiden).

## Anpassad enhetskonfiguration

Alla konfigurationsegenskaper kan också ställas in per enhet genom att skapa en anpassad enhetskonfiguration för att åsidosätta standardinställningarna för UMS (för fullständig information se Skapa en anpassad enhetskonfiguration).

Till exempel, för att anpassa barnens TV:
- Klicka på knappen "Anpassa den här enheten" längst upp till höger på renderarens GUI-popup-panel och ange ett namn för konfigurationen.
- I den nya conf-filen som öppnas lägg till eventuella inställningar du vill åsidosätta för TV:n, t.ex. för att ändra servernamnet och ange olika mappar:
```
#----------------------------------------------------------------------------
# Anpassad enhetsprofil
# Se DefaultRenderer.conf för beskrivningar av alla möjliga renderingsalternativ
# och UMS.conf för programalternativ.

# Alternativen i den här filen åsidosätter standardinställningarna för specifika Sony Bravia EX-enheter som anges nedan.
# Ange enheter med uuid (eller adress om ingen uuid), separerade med kommatecken om fler än ett.

enhet = uuid:7744ff6c-541f-48a8-0878-05fdebf240db
server_name = Barngrejer
mappar = c:\kids\stuff, c:\kids\otherstuff
```
