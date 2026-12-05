# Radio Audio Addict Network

**Audio Addict Network** è una collezione di stazioni radio su internet esclusive, che includono:

Radio Classica, Radio Tunes, Radio Rock, Radio Jazz, Radio Zen e DI.fm.

E' richiesto un **account premium** per accedere a queste stazioni radio. Devi solo registrarti in uno dei siti, la stessa username e password ti darà accesso anche a tutti gli altri.

UMS legge automaticamente tutte le stazioni radio AudioAddict, i suoi canali e filtri. Anche il canale **Preferiti** è supportato.

## Configurazione

Per abilitare il supporto AudioAddict, aggiungi le seguenti linee al tuo file `UMS.conf`:

```
# TRUE = prediligi server di streaming europei
audio_addict_europe = TRUE or FALSE

# La tua username
audio_addict_user = USERNAME

# La tua password
audio_addict_pass = PASSWORD
```

## Ubicazione

La cartella di **Radio Audio Addict Network** è posiziona all'interno della tua libreria dei contenuti. Da lì puoi navigare e accedere direttamente a tutte le stazioni disponibili.

## Programmi ed episodi

Oltre alle stazioni live, la rete DI.fm offre una cartella **Eventi**. Elenca i programmi in onda prossimamente e, per quelli già trasmessi, mette a disposizione anche la registrazione, che può essere ascoltata in un secondo momento.

I programmi che dispongono di un archivio delle puntate precedenti hanno una cartella dedicata che le raccoglie. Alcuni programmi ne hanno centinaia, ragion per cui le cartelle sono divise in gruppi più piccoli, ognuno etichettato con il numero di episodi contenuti e le date.

```
# Quanti episodi sono in ogni gruppo prima di essere diviso. Il default è 20, il minimo è 1.
audio_addict_episodes_per_container = 20
```

Costruire questa lista significa chiedere al servizio tutti gli eventi e tutti gli episodi di ogni programma, il che richiede un minimo di tempo. UMS memorizza la risposta, in maniera da non doverla richiedere durante la navigazione e riproduzione:

```
# Quanto a lungo la lista di programmi ed episodi sono riutilizzate, in minuti.
# Default è 60. Impostalo a 0 per far partire sempre nuove richieste.
audio_addict_tree_cache_ttl_minutes = 60
```

Un tempo più lungo rende la navigazione più rapida, uno più corto riesce ad intercettare prima i nuovi episodi pubblicati. Gli indirizzi che UMS riceve è valida più a lungo della selezione di default, quindi non c'è bisogno di mantenere questo valore molto piccolo.

## Titoli in diretta

Le stazioni non espongono il titolo della traccia dentro lo stream audio. UMS chiede invece al servizio e consegna il risultato al tuo player per far si che tu lo possa vedere. Questo comportamento è descritto in [Internet radio and live titles](./internet-radio).

```
# Invia i titoli live per le stazioni Audio Addict. Acceso di default.
audio_addict_icy_metadata = TRUE
```

## Playlist selezionate

Le playlist selezionate riproducono le tracce una dopo l'altra dal tuo account. Quando la playlist arriva alla fine,
UMS può farla ricominciare da capo invece di fermarla:

```
# Ricomincia da capo una playlist selezionata quando la riproduzione arriva alla fine. Di default impostato su OFF.
audio_addict_playlist_loop = FALSE
```

## Tutte le impostazioni

| Parametri                             | Default | Cos'è                                                     |
| ------------------------------------- | ------- | --------------------------------------------------------- |
| `audio_addict_user`                   |         | Il tuo account                                            |
| `audio_addict_pass`                   | —       | La tua password                                           |
| `audio_addict_europe`                 | `TRUE`  | Preferisci il server streaming europeo                    |
| `audio_addict_icy_metadata`           | `TRUE`  | Invia i titoli al player                                  |
| `audio_addict_episodes_per_container` | `20`    | Episodi nel gruppo prima della divisione                  |
| `audio_addict_tree_cache_ttl_minutes` | `60`    | Permanenza della lista episodi e programmi                |
| `audio_addict_playlist_loop`          | `FALSE` | Riproduci da capo una playlist selezionata quando finisce |
