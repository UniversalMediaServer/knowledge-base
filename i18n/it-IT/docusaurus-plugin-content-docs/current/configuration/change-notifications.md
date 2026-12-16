# Notifica di modifica

Quando qualcosa nella tua libreria cambia, le applicazioni collegate dovrebbero notarlo senza che si lanci un aggiornamento —
e senza chiedere a UMS ogni pochi secondi se qualcosa è accaduto. UPnP risolve questo problema con gli abbonamenti
: un'app registra il suo interesse una volta e UMS gli dice quando c'è una notizia.

Questo funziona in entrambe le direzioni, e i due sono controllati separatamente.

## Cosa UMS comunica sulla tua biblioteca

UMS pubblica due informazioni ogni volta che la biblioteca cambia:

- un **contatore** che sale su qualsiasi cambiamento, che dice a un abbonato che qualcosa è successo
- un **elenco dei contenitori che sono cambiati**, che dice cosa

Il secondo è quello che mantiene le cose veloci. Un'app che apprende solo "qualcosa è cambiato" deve ricaricare; una che impara "questa cartella è cambiata" ricarica solo quella cartella.

Entrambi sono annunciati al massimo un paio di volte al secondo. Una scansione che importa un migliaio di file quindi
non produce un migliaio di notifiche — le modifiche sono raccolte e riportate come una manciata di messaggi.

Momenti tipici in cui ciò accade:

- un file appare, o scompare, da una cartella condivisa
- [modifichi una playlist](./playlist-editing) da un punto di controllo
- valuti qualcosa, perché questo cambia ciò che le cartelle di rating contengono
- grafica aggiunta per una stazione o una cartella

Come la tua app reagisce alla notizia è proprietario dell'app stessa. La maggior parte aggiorna la vista che stai guardando; alcuni
usano le informazioni solo quando apri di nuovo una cartella. Se non appare una modifica, vale la pena
aprire nuovamente la cartella prima di presumere che non sia stata consegnata.

## Cosa ascolta UMS sui tuoi player

L'altra direzione è la sottoscrizione UMS ai tuoi **player**, in modo che possa mostrare cosa stanno facendo —
cosa è in riproduzione, se sono in pausa, quanto è alto l'audio  — ed offrire dei controlli.

```
# Segui i player sulla rete. Come impostazione predefinita.
upnp_subscribe_services = TRUE
```

Lascialo acceso se UMS è l'app da cui controlli la riproduzione.

Spegnilo quando la riproduzione è guidata da un punto di controllo separato. In tale caso, UMS non ha necessità di controllare o seguire l'attività del player: l'altro eventuale  controller lo sta facendo, e due sistemi che dirigono lo stesso dispositivo è un buon modo per ottenere risultati confusi. Spegnendo questo,
UMS semplicemente condivide i media.

Vedi [Two-box and three-box setups](./control-point-setups) per come si presenta questa disposizione.
