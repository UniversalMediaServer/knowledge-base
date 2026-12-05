---
sidebar_position: 2
---

# Cosa c'è di nuovo in v16

## Panoramica

Gli obiettivi principali per il v16 consistevano nel rendere più facile per le persone continuare a guardare le serie televisive e migliorare il supporto per la radio Internet.

Una rapida panoramica dei cambiamenti in questa versione è:
- Aggiunta una cartella **Continua a guardare** alla Media Library.
- Aggiunto il supporto per **[DI.fm (AudioAddict)](https://www.di.fm/) Eventi e Playlist**
- Aggiunto il supporto **[RadioBrowser](https://www.radio-browser.info/)** per trovare e aggiungere stazioni radio alle playlist laterali del server.
- Aggiunto il supporto per la **3-box configuration**
- Aggiunto il supporto per **liking/rating** e **aggiornare la copertina dell'album** per tutti i tipi di media (come video, playlist, cartelle, ecc.) tramite renderer e media player (prima, era disponibile solo per l'audio)
- Aggiunto il supporto per **aggiornare i renderer** su file e contenitori specifici che sono cambiati
- Miglioramento delle prestazioni di avvio del **~95%**, così come la reattività del server durante la scansione dei file
- Migliorata la **reattività del server** durante la scansione dei file
- Modernizzato il codebase aggiornando **8 principali dependency versions**

## Nuove funzioni

### Continua a guardare la cartella

Mostra tutti i video in corso, così come i prossimi episodi per le serie TV in corso, ordinati da più recenti riprodotti.

I contenuti della cartella - e i contenuti delle cartelle della serie TV al suo interno - sono dinamici.

Quindi, se siete aggiornati sulla vostra serie TV, la sua cartella scomparirà, e poi quando un nuovo episodio viene aggiunto riapparirà.

Il primo episodio in ogni cartella di serie TV è quello a cui sei; se sei a metà dell'episodio S01E02 lo vedrai e quando sarà completamente riprodotto, vedrai S01E03 se esiste.

![un video che mostra la cartella Continue Watch](@site/docs/img/whats-new-in-v16-continue-watching.gif)

### DI.fm (AudioAddict)

Aggiunto il supporto per [DI.fm (AudioAddict)](https://www.di.fm/) Eventi e Playlist

Vedi la nostra documentazione per [Audio Addict](./configuration/audio-addict), [Internet Radio](./configuration/internet-radio), e il video che utilizza [NextCP/2](https://sf666.github.io/nextcp2/) qui sotto per ulteriori informazioni:

[![una miniatura video per DI.fm](@site/docs/img/whats-new-in-v16-difm.png)](https://github.com/user-attachments/assets/61d680d0-911b-4cd6-a564-cffc51b05e83)

### RadioBrowser

Aggiunto il supporto [RadioBrowser](https://www.radio-browser.info/) per trovare e aggiungere stazioni radio alle playlist lato server. Supporto per ricerca:
- Nome stazione
- Nazione
- Lingua
- Genere

Vedi la nostra documentazione [RadioBrowser](./configuration/radiobrowser) e il video usando [NextCP/2](https://sf666.github.io/nextcp2/) qui sotto per saperne di più:

[![a video thumbnail for RadioBrowser support](@site/docs/img/whats-new-in-v16-radiobrowser.png)](https://github.com/user-attachments/assets/38193429-f478-4284-aa67-de2fd5a3da6e)

### Configurazione 3-box

Aggiunto il supporto per l'esecuzione in modalità 3-box, che è quando ci sono 3 dispositivi (boxes) coinvolti nella riproduzione:
1. Il server (UMS)
2. Un punto di controllo (spesso un telefono o un'interfaccia del browser)
3. Un visualizzatore / lettore multimediale

Vedi [Configurazione a due e tre boxes](./configuration/control-point-setups) per ulteriori informazioni.

### Liking/rating tramite renderer

Aggiunto il supporto per liking/rating per tutti i tipi di media (come video, playlist, cartelle, ecc.) tramite renderer e media player (prima, era disponibile solo per l'audio)

Vedi il video usando [NextCP/2](https://sf666.github.io/nextcp2/) qui sotto per saperne di più:

[![a video thumbnail for liking and rating support](@site/docs/img/whats-new-in-v16-like.png)](https://github.com/user-attachments/assets/f6c6085c-dbf0-491b-afd3-ef7bc490caaa)

### Aggiornamento della copertina dell'album tramite i renderer

Aggiunto il supporto per l'aggiornamento dell'album per tutti i tipi di media (come video, playlist, cartelle, ecc.) tramite renderer e media player (prima, era disponibile solo per l'audio)

Vedi il video usando [NextCP/2](https://sf666.github.io/nextcp2/) qui sotto per saperne di più:

[![a video thumbnail for update album art](@site/docs/img/whats-new-in-v16-album-art.png)](https://github.com/user-attachments/assets/5f5739b2-77da-43d3-b7e8-a53cd938cdb8)

## Breaking Changes

Non supportiamo più architetture x86 o i586 (32-bit). Questo significa che non stiamo facendo le seguenti 4 versioni: Linux ARMel, Linux ARMhf, Linux x86 e Windows x86.

I backup effettuati prima della v16 non funzioneranno dopo la v16, quindi se hai l'abitudine di mantenere i backup, assicurarsi di memorizzare il v15 uno separatamente per il v16 fino a quando non si è sicuri della migrazione automatica lavorata.

## Trasferimento

Non ci sono passi migratori specifici di cui essere consapevoli.

Come con qualsiasi aggiornamento importante, se si desidera avere la possibilità di tornare alla versione corrente prima di aggiornare, è possibile fare un backup della directory del profilo, che contiene la configurazione e il database locale. È possibile trovare la posizione di quella directory vicino alla parte superiore dei log del programma. Cerca `Directory profilo: [alcune pagine]/UMS`.
