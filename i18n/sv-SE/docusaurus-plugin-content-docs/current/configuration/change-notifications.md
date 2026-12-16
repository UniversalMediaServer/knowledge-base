# Aviseringar om ändringar

När något ändras i biblioteket ska anslutna appar få veta det utan att du behöver uppdatera vyn och utan att apparna behöver fråga UMS med några sekunders mellanrum. UPnP löser detta med prenumerationer. Appen registrerar sig en gång och UMS meddelar den när något ändras.

Aviseringarna går åt båda hållen. Du kan ställa in varje riktning för sig.

## Vad UMS meddelar om biblioteket

När biblioteket ändras skickar UMS två uppgifter:

- en **räknare** som ökar vid varje ändring och visar att något har hänt
- en **lista över ändrade behållare** som visar var ändringarna har skett

Det är listan som gör uppdateringen snabb. En app som bara får veta att något har ändrats måste läsa in allt på nytt. Om appen får veta vilken mapp som har ändrats räcker det att läsa om den mappen.

Båda uppgifterna skickas högst några gånger per sekund. Om en genomsökning importerar tusen filer samlar UMS därför ändringarna i några få meddelanden i stället för att skicka tusen aviseringar.

Du får exempelvis en avisering när

- en fil tillkommer i eller försvinner från en delad mapp
- du [redigerar en spellista](./playlist-editing) från en kontrollpunkt
- du betygsätter något och därmed ändrar innehållet i betygsmapparna
- en station eller mapp får en omslagsbild

Varje app avgör själv vad den gör med aviseringen. De flesta appar uppdaterar vyn du har öppen. Vissa använder uppgifterna först när du öppnar en mapp igen. Om en ändring inte syns kan du prova att öppna mappen igen för att se om aviseringen kom fram.

## Vilka meddelanden UMS tar emot från dina spelare

I den andra riktningen prenumererar UMS på meddelanden från dina **spelare**. Då kan UMS visa vad som spelas, om uppspelningen är pausad och vilken volym som är inställd. Du kan också styra spelarna från UMS.

```
# Följ spelarna på nätverket. På som standard.
upnp_subscribe_services = TRUE
```

Låt inställningen vara på om du styr uppspelningen från UMS.

Stäng av den om du styr uppspelningen från en separat kontrollpunkt. I det fallet är det kontrollpunkten som ska följa och styra spelarna. Om både UMS och kontrollpunkten försöker styra samma spelare kan resultatet bli svårförutsägbart. När inställningen är av levererar UMS bara medierna och överlåter styrningen till kontrollpunkten.

Se [System med två eller tre enheter](./control-point-setups) för exempel.
