# Ändra aviseringar

När något i ditt bibliotek ändras, bör anslutna appar märka det utan att du trycker på uppdatera —
och utan att med några sekunders mellanrum fråga UMS om något hänt. UPnP löser detta med
prenumerationer: en app anmäler sitt intresse en gång och UMS berättar när det kommer nyheter.

Detta fungerar i båda riktningarna, och de två styrs separat.

## Vad UMS tillkännager om ditt bibliotek

UMS publicerar två delar av information när biblioteket ändras:

- en **räknare** som går upp vid varje förändring, som talar om för en prenumerant att något hänt
- en **lista över behållarna som ändrats**, som berättar vad

Den andra är det som håller saker och ting snabbt. En app som lär sig bara "något förändrats" måste
ladda om; en som lär sig att "den här mappen har ändrats" laddar om den mappen och lämnar resten ifred.

Båda meddelas högst några gånger per sekund. En skanning som importerar tusen filer därför
producerar inte tusen aviseringar — ändringarna samlas in och rapporteras som en handfull
meddelanden.

Typiska ögonblick när detta händer:

- en fil visas i eller försvinner från en delad mapp
- du [redigerar en spellista](./playlist-editing) från en kontrollpunkt
- du betygsätter något, eftersom det ändrar vad betygsmapparna innehåller
- konstverk läggs till för en station eller en mapp

Om din app agerar på nyheterna är upp till appen. De flesta uppdaterar vyn du tittar på; några
använd endast informationen när du öppnar en mapp igen. Om en förändring inte visas, är det värt
öppna mappen på nytt innan du antar att den inte levererades.

## Vad UMS lyssnar på på dina spelare

Den andra riktningen är att UMS prenumererar på dina **spelare**, så att det kan visa vad de gör —
vad som spelas, om de är pausade, hur högljudda de är — och erbjuder kontroller för dem.

```
# Följ spelarna på nätverket. På som standard.
upnp_subscribe_services = TRUE
```

Lämna detta på när UMS är platsen du styr uppspelningen från.

Stäng av den när uppspelningen drivs av en separat kontrollpunkt. I det arrangemanget har UMS nr
företag som följer och hävdar kontroll över spelarna: kontrollpunkten gör det, och två
partier som styr samma enhet är ett bra sätt att få förvirrande resultat. Att stänga av detta gör
UMS håller händerna borta och servar helt enkelt media.

Se [Två-box och tre-box setups](./control-point-setups) för hur det arrangemanget ser ut.
